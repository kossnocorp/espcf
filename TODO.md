# `cf deploy` to espworkerd

Goal: enter a Worker project, run `cf deploy`, and get the URL of the Worker running on the configured ESP32. One board currently runs one uploaded Worker. Selecting a board means replacing that Worker; it does not create a named slot on the device.

## What to put in the project

Use the board's full mDNS hostname as the **deployment target**. It can serve as the project ID in a one-project/one-board demo. Keep `worker.name` as the application's name: two developers should be able to deploy the same checkout to different boards. A directory name is convenient as an application name but too ambiguous to select hardware. A separate project ID plus a registry mapping IDs to boards would help with fleets; a single board doesn't need that machinery.

Proposed addition to `cloudflare.config.ts` (shape to validate in milestone 1):

```ts
// Alongside the project's existing Worker configuration:
espworkerd: { host: "espworkerd-s3-cf94.local" }
```

An IP or ordinary DNS name should work in the same field. Default the admin port to `8787`; allow a port override for QEMU forwarding. Prefer an explicit `cf deploy --esp-host <host>` override, then the configured host. With neither, use normal Cloudflare deployment. An invalid or unreachable explicit target is an error, never a reason to deploy to Cloudflare. No automatic “pick the first board” behavior. Named targets can come later if config modes and one-off overrides prove insufficient.

## Milestones

1. [ ] **Pin the project and wire contracts** (`espcf` + `espworkerd`). Create a minimal single-module fixture with a known HTTP response. In `espcf`, trace its ordinary build and `--prebuilt` output to the actual entry module. Check how `@cloudflare/config` handles unknown keys and typed exports: prove the proposed field survives build and `--mode` loading before committing to its syntax. If the external schema can't accept an extension without a fork, use a small project-local `espworkerd.json` target file and leave the Worker config with its existing loader. In `espworkerd`, baseline that same artifact with `mise deploy` by IP: record `GET /status`, raw JS `PUT /worker` on the admin port, and the response from the separate Worker listener. **Done:** a fixture, a chosen config shape and one known-good request/response pair for CLI tests.

2. [ ] **Ship the IP-first vertical slice** (`espcf`). Add a target condition in the hand-written `packages/cli/src/commands/deploy/index.ts`, before static-site preparation or cloud-only setup. Reuse the project build and Build Output reader used by `deploy/shared.ts`; keep device-specific transport next to the command. Send the single self-contained ES module as `text/javascript; charset=utf-8` to `/worker`, as `espworkerd/mise.toml` does. Implement config selection, host/port overrides and help together. **Done:** from the fixture directory, plain `cf deploy` works with a configured IP, no account or token; JSON output identifies the board and Worker URL. A command test verifies no cloud requests, and an unconfigured project passes existing cloud deploy tests.

3. [ ] **Make hostname deployment real** (`espworkerd` + `espcf`). Verify the hostname assigned during network setup actually resolves as `<name>.local` from a second machine; a DHCP hostname alone does not establish mDNS. Add or adjust the ESP-side mDNS responder on the station interface as needed. Print the effective hostname and IP after connection and verify after reboot/reconnect, including two boards on one LAN. In `espcf`, resolve the configured name through the OS and give the IP override in resolution errors. Service browsing is optional: deploying to a known `.local` name doesn't require a board picker. **Done:** the same config deploys after a DHCP address change; explicit IP still works on networks without multicast.

4. [ ] **Make failures useful** (`espcf` + `espworkerd`). Validate the artifact before upload: reject empty output, unresolved extra modules, assets, and required bindings the device cannot supply; name the unsupported item. Make `--dry-run` show the chosen target and upload size without contacting it. Test the JSON errors from `esp32/main/admin_server.c++`: bad JS (400), byte limit (413), and reload succeeded but flash save failed (500). Distinguish these from an unreachable board; don't report a persisted deploy on that 500. **Done:** mocked contract tests cover all outcomes and invalid JS leaves the previous Worker serving in a device test.

5. [ ] **Publish the reproducible demo** (both repos). In `espcf`, include the fixture, build instructions, config, `cf deploy`, and a request with its expected Worker response. In `espworkerd`, extend the existing deploy guide with board setup, where to find its hostname/IP, and a link to the project example. Exercise forwarded localhost in QEMU for the HTTP path and a physical board for mDNS and persistence after power cycling. **Done:** someone with a freshly flashed board can deploy, edit, redeploy, and verify the new response without copying any build paths or running a firmware build between edits.

Keep the fork small by editing the actual deploy and network setup paths where behavior diverges. Avoid a parallel CLI, generated-command edits, or a device implementation of the Cloudflare API. The protocol baseline and the unconfigured-cloud regression test are the checks to rerun when merging upstream.
