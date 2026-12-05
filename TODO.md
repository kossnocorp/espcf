# Config-driven `USPCF deploy` to espworkerd

Goal: enter a Worker project and run `USPCF deploy`. The project's `cloudflare.config.ts` identifies the Worker and its board. The command prints the URL serving that Worker. Today a board runs one uploaded Worker: deploying to it replaces that Worker.

## Milestones

1. [ ] **Support project config first** (`espcf`). Start with one self-contained ES module. Reuse the existing Worker entry configuration. The only new settings the demo needs are a required `espworkerd.host` and an optional `espworkerd.port` (admin port, default `8787`). For example, add this property alongside the existing Worker configuration:

   ```ts
   espworkerd: { host: "espworkerd-s3-cf94.local" }
   ```

   Use the full mDNS name as the board identifier; an IP or ordinary DNS name in the same field works for QEMU or networks without multicast. Keep `worker.name` independent so moving the project to another board changes only `host`. Extend the fork's typed config and loader together; exercise the real loader so an unknown field can't silently disappear. **Done:** from a fixture directory, `USPCF deploy --dry-run` reads the Worker and target from `cloudflare.config.ts`, reports the selected entry and host/port, and requires neither a board nor cloud credentials. Missing host or invalid port names the offending field. No sidecar file, target-selection flag, or implicit cloud fallback.

2. [ ] **Deploy the configured module by IP** (`espcf` + `espworkerd`). In `packages/cli/src/commands/deploy/index.ts`, branch before cloud-only setup. Reuse the existing project build and Build Output reader; keep the device transport beside the hand-written deploy command. Baseline the fixture on today's firmware with `mise deploy`, then send the same bytes with `USPCF deploy`: raw JS via `PUT /worker` on the configured admin port. **Done:** with only project config and no token, deployment reports the Worker URL, a request there gets the fixture response, and the CLI makes no cloud requests.

3. [ ] **Verify hostname deployment** (`espworkerd` + `espcf`). A DHCP hostname alone doesn't establish mDNS. Resolve the configured `.local` name from a second machine, adding an ESP-side responder on the station interface if needed. Print hostname and IP after connection. **Done:** the same config still deploys after reconnecting with a different DHCP address, and two boards on the same LAN can be targeted independently.

4. [ ] **Make deployment failures actionable** (both repos). Reject empty output, extra modules, assets, and required bindings outside the supported subset before upload. Cover invalid JS (400), oversized script (413), and reload succeeded but flash save failed (500) from `esp32/main/admin_server.c++`. **Done:** CLI tests distinguish each outcome from an unreachable board; a device test confirms invalid JS leaves the previous Worker serving.

5. [ ] **Package and demonstrate the fork** (both repos). Expose the binary as `USPCF` through the existing CLI entrypoint. If published to npm, use `spcf2` (the lowercase registry spelling of `SPCF2`). Test the packed tarball locally: installing it exposes `USPCF`, and running it inside the example project honors the checked-in config. Document setup and redeployment in both repos. **Done:** a reader can deploy, edit, redeploy, and verify persistence after reboot. Registry publication is optional.

Keep upstream merges manageable by editing the existing config and deploy paths at the points where ESP behavior differs. Keep the wire contract aligned with `espworkerd/mise.toml` and the admin handler rather than duplicating cloud APIs or maintaining a second CLI implementation.
