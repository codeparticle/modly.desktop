# Changelog

## [0.1.16](https://github.com/codeparticle/modly.web/compare/desktop-v0.1.15...desktop-v0.1.16) (2026-12-14)


### Bug Fixes

* **MD-1446:** local-proxy guardrail conversation-scoped PlaceholderMapping fixes cross-turn drift ([#689](https://github.com/codeparticle/modly.web/issues/689)) ([b10fb31](https://github.com/codeparticle/modly.web/commit/b10fb3152bddc74bcdcab4eb4bfd281746a519ab))


### Tests

* **MD-1446:** real-LLM mode for local-proxy PII suite validates end-to-end anonymizer round-trip ([#689](https://github.com/codeparticle/modly.web/issues/689)) ([b10fb31](https://github.com/codeparticle/modly.web/commit/b10fb3152bddc74bcdcab4eb4bfd281746a519ab))

## [0.1.15](https://github.com/codeparticle/modly.web/compare/desktop-v0.1.14...desktop-v0.1.15) (2026-12-11)


### Features

* **atlas:** By Audit pivot — exposure boundary, secrets, PII class ([#643](https://github.com/codeparticle/modly.web/issues/643)) ([d2b2041](https://github.com/codeparticle/modly.web/commit/d2b20419bc818e058902895b23fca66bfc92ecee))


### Bug Fixes

* **billing:** Nest cross-org drill-down at /orgs/[orgId]/billing/[period] (MD-1401) ([#656](https://github.com/codeparticle/modly.web/issues/656)) ([0e61972](https://github.com/codeparticle/modly.web/commit/0e61972aab525ce1072d6c7e72550a5102a51e61))
* **MD-1395:** Restamp repository files after a partly failed ACL change ([78320fe](https://github.com/codeparticle/modly.web/commit/78320fe694ebcc1792b6875fff510000a1b61fe2))

## [0.1.14](https://github.com/codeparticle/modly.web/compare/desktop-v0.1.13...desktop-v0.1.14) (2026-12-10)


### Features

* **atlas:** Resolve route mount prefixes in graph.json ([#631](https://github.com/codeparticle/modly.web/issues/631)) ([eb242f1](https://github.com/codeparticle/modly.web/commit/eb242f194920ea546016882dc5bc07e098914713))


### Bug Fixes

* **MD-1396:** Persist desktop session token to OS keychain ([#644](https://github.com/codeparticle/modly.web/issues/644)) ([2908bb0](https://github.com/codeparticle/modly.web/commit/2908bb0d2d86dca5a3be5945948d36c7790873a7))

## [0.1.13](https://github.com/codeparticle/modly.web/compare/desktop-v0.1.12...desktop-v0.1.13) (2026-12-09)


### Features

* **catalog:** Introduce catalog-driven system map (MVP) ([#577](https://github.com/codeparticle/modly.web/issues/577)) ([609f496](https://github.com/codeparticle/modly.web/commit/609f4961b6ed7f40bd399e639e23cfed6e086916))

## [0.1.12](https://github.com/codeparticle/modly.web/compare/desktop-v0.1.11...desktop-v0.1.12) (2026-12-02)

### Features

- **Claude Desktop auto-configuration.** The desktop app now wires Claude Desktop through the local proxy automatically. On first run it detects an existing Claude Desktop install, reads the Claude Code OAuth token, and writes a proxy-aware `claude_desktop_config.json` that routes model traffic through Modly. The previous configuration is snapshotted to a sibling backup file so disabling the integration restores it byte-for-byte. See [#572](https://github.com/codeparticle/modly.web/pull/572).
- **PII redaction with response restoration.** The local proxy's privacy guardrail is now exposed as two independent switches in the local-proxy panel: one to redact PII in outbound prompts (entities become stable placeholders), and a second to restore the real values in the model's response. Restoration uses a per-request mapping captured at redaction time and is only enabled when redaction is on, so the model never sees the real values and the user never sees the placeholders. See [#572](https://github.com/codeparticle/modly.web/pull/572).

### Supporting changes

- End-to-end coverage for the new desktop flows (`desktop-privacy-pii-toggle`, `desktop-privacy-redact-pii-toggle`, `desktop-proxy-restore-pii-response`, `proxy-claude-desktop-gateway`).
- Rust unit tests for `claude_desktop`, `local_proxy`, and the updater log now feed Desktop e2e credit, filling the `updater_log` coverage gap (MD-1297, [#538](https://github.com/codeparticle/modly.web/pull/538)).
- CI hardening: the macOS/Linux release workflows no longer race on `latest.json` ([#514](https://github.com/codeparticle/modly.web/pull/514)).

## [0.1.7 – 0.1.11](https://github.com/codeparticle/modly.web/compare/desktop-v0.1.6...desktop-v0.1.11) (2026-11-24 – 2026-12-01)

Auto-updater stabilization cycle. These versions were tagged manually from `main` and are consolidated here because release-please was bypassed during the hotfix loop.

### Bug Fixes

- **desktop:** Show real updater errors + download progress UI ([#495](https://github.com/codeparticle/modly.web/pull/495))
- **desktop:** Grant explicit `updater:allow-download` + `updater:allow-install` capability permissions ([#499](https://github.com/codeparticle/modly.web/pull/499))
- **localproxy:** Bundle `tiktoken_ext` encodings in the frozen PyInstaller sidecar, fixing "Unknown encoding cl100k_base" on the first LiteLLM token count ([#500](https://github.com/codeparticle/modly.web/pull/500))
- **desktop:** Base64-encode the minisign updater pubkey (fixes "Invalid symbol 32, offset 9" during update install) + log updater errors to disk at `~/Library/Logs/one.modly.desktop/updater.log` with 512KB rotation ([#502](https://github.com/codeparticle/modly.web/pull/502))

### Other

- Hourly update polling (down from the Tauri default of once per launch).
- 0.1.11 shipped purely to validate the end-to-end 0.1.10 → 0.1.11 auto-update cycle ([#509](https://github.com/codeparticle/modly.web/pull/509)).

## [0.1.6](https://github.com/codeparticle/modly.web/compare/desktop-v0.1.5...desktop-v0.1.6) (2026-11-24)


### Features

* **desktop:** Poll for updates hourly while app is running ([#489](https://github.com/codeparticle/modly.web/pull/489))


### Bug Fixes

* **localproxy:** Bundle spaCy model binaries + tiktoken in sidecar — fixes proxy startup crash from runtime `pip install en_core_web_sm` ([#489](https://github.com/codeparticle/modly.web/pull/489))

## [0.1.5](https://github.com/codeparticle/modly.web/compare/desktop-v0.1.4...desktop-v0.1.5) (2026-11-24)


### Features

* **desktop:** Wire up auto-updater `check()` on app launch; prompts to download and relaunch when a new release is published ([#485](https://github.com/codeparticle/modly.web/pull/485))

## [0.1.4](https://github.com/codeparticle/modly.web/compare/desktop-v0.1.3...desktop-v0.1.4) (2026-11-23)


### Bug Fixes

* **localproxy:** Bundle `privacy_proxy` submodules in the sidecar binary so LiteLLM's runtime guardrail imports resolve ([#480](https://github.com/codeparticle/modly.web/pull/480))

## [0.1.3](https://github.com/codeparticle/modly.web/compare/desktop-v0.1.2...desktop-v0.1.3) (2026-11-23)


### Bug Fixes

* **desktop:** Bake `VITE_MODLY_API_URL` into the release bundle; fixes post-login crash where the app couldn't reach the API ([#476](https://github.com/codeparticle/modly.web/pull/476))
* **ci:** Sync `CHANGELOG.md` to the release repo and fix the release-body link to point at `CHANGELOG.md` at the modly.desktop root ([#476](https://github.com/codeparticle/modly.web/pull/476))

## [0.1.2](https://github.com/codeparticle/modly.web/compare/desktop-v0.1.1...desktop-v0.1.2) (2026-11-23)


### Bug Fixes

* **desktop:** Bake `VITE_MODLY_APP_URL` into the release bundle ([#473](https://github.com/codeparticle/modly.web/pull/473))

## [0.1.1](https://github.com/codeparticle/modly.web/compare/desktop-v0.1.0...desktop-v0.1.1) (2026-11-19)


### Features

* **auth:** Desktop deep-link PKCE sign-in (MD-1185) ([3b1a55f](https://github.com/codeparticle/modly.web/commit/3b1a55f49c2b00099f135c09e3430fd84cba7b97))
* **MD-1114:** Bake sidecar build into beforeDev/beforeBuild ([0da0aa6](https://github.com/codeparticle/modly.web/commit/0da0aa6a09ae7befa004c79afd823d0f9b7ac1e2))
* **MD-1114:** CI sidecar bundles + workflow_call reuse for release path ([face108](https://github.com/codeparticle/modly.web/commit/face108dfffab4521db4eaa3638a457b825f698f))
* **MD-1186:** Release-please + updater endpoint foundation ([de18855](https://github.com/codeparticle/modly.web/commit/de1885507d03e1319673a2563385307ab6a2913e))
* **MD-1189:** Releases.modly.one updater proxy route ([c25f5ae](https://github.com/codeparticle/modly.web/commit/c25f5ae9ae1857bc44c033bacb71f96093f3e3db))
* **MD-1191:** KMS Ed25519 signing scripts + minisign envelope wrapper ([d1d7d0f](https://github.com/codeparticle/modly.web/commit/d1d7d0f7b1902722215e197d2db7d93e2c25da62))


### Bug Fixes

* **api:** Allow tauri://localhost + https://tauri.localhost CORS origins ([6433299](https://github.com/codeparticle/modly.web/commit/643329900f5d6e2b309be5e16a057e67a70a1851))
* **desktop-auth:** Local api fallback + show loopback errors ([b0b77b5](https://github.com/codeparticle/modly.web/commit/b0b77b50cc8acf4ffcb4e9af9a0e48162a03a3a4))
* **desktop-auth:** Local api fallback + show loopback errors ([e2fead3](https://github.com/codeparticle/modly.web/commit/e2fead3318a54696d69b6530ad8c4c81cf17a779))
* **desktop:** Bake VITE_MODLY_API_URL into Rust at build time ([7bc308d](https://github.com/codeparticle/modly.web/commit/7bc308df3d1556200b596ccf76b429fc516d623f))
* **desktop:** Widen CSP connect-src to allow *.dev.modly.one + *.staging.modly.one ([c1fd061](https://github.com/codeparticle/modly.web/commit/c1fd061d0bcdf58db666a51f5451fc38b2dee7a9))
* **MD-1114:** Use uv for localproxy sidecar build ([67f8d81](https://github.com/codeparticle/modly.web/commit/67f8d815adc6833bb560a5d51f9a75005370ad3e))

## Changelog

All notable changes to Modly Desktop are documented here.

This changelog is maintained automatically by [release-please](https://github.com/googleapis/release-please) based on [Conventional Commits](https://www.conventionalcommits.org/).
