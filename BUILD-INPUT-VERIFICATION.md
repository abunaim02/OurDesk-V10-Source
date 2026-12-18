# OurDesk V10.0 — build-input verification

## Frozen release identity

- Windows x64 application build: 2026-12-18 11:20.
- Frozen portable executable SHA-256: `8b0a046e58ec35652ef41308071bf337be933bd68f2e24552fa2c9be11eb42a2`.
- Embedded Rust library SHA-256: `15d7e5be75e4480100a9e78e3f1f1066b718d54aee487ebe5a37282ce0871e20`.
- Source asset: `OurDesk-V10.0-Corresponding-Source.zip`, 609396150 bytes, SHA-256 `26353315690b6be4491dd1f6b148db74711e52138bed5d1fdf64b9a2b2f68fbb`.

The public-source preparation normalized five generated metadata files and omitted one compiled dependency example and eight old Android promotional screenshots. All retained source members were checked against their corresponding original member fingerprints. The frozen executable and original private source archive were not modified. These are packaging-only changes, not a new binary build.

## Source and build instructions

The release archive contains application and launcher source, dependency snapshots, native source archives and recipes, build scripts, manifests, collected licence notices and build instructions. Start with `build/BUILD-WINDOWS.md`, `build/native/NATIVE-BUILD.md` and `build/Native-Inputs-Index.json`. Refer to original component licences for applicable terms.

The recorded Windows production/build dependency inventory contains 466 Rust package records (427 registry, 25 Git and 14 local). The 19 distinct public pinned Git revisions below were individually checked for availability and matching commit identity on 2026-12-18. Availability and identity checks do not establish that each component was linked into the executable.

| Upstream repository | Exact revision |
|---|---|
| [rustdesk-org/The-Fat-Controller](https://github.com/rustdesk-org/The-Fat-Controller/commit/78bb80a8e596e4c14ae57c8448f5fca75f91f2b0) | `78bb80a8e596e4c14ae57c8448f5fca75f91f2b0` |
| [rustdesk-org/arboard](https://github.com/rustdesk-org/arboard/commit/c7d5781f563176df9efd8df6287e823fb1b9bed5) | `c7d5781f563176df9efd8df6287e823fb1b9bed5` |
| [rustdesk-org/clipboard-master](https://github.com/rustdesk-org/clipboard-master/commit/522fafb65edfe7939cf63fa797f916569ecab595) | `522fafb65edfe7939cf63fa797f916569ecab595` |
| [rustdesk-org/cpal](https://github.com/rustdesk-org/cpal/commit/96d4da121b7d949677ac5b6887413a9185fd7f39) | `96d4da121b7d949677ac5b6887413a9185fd7f39` |
| [rustdesk-org/kcp-sys](https://github.com/rustdesk-org/kcp-sys/commit/938eda3e5e9757a612385503af7a6cb1189b2cdd) | `938eda3e5e9757a612385503af7a6cb1189b2cdd` |
| [rustdesk-org/machine-uid](https://github.com/rustdesk-org/machine-uid/commit/381ff579c1dc3a6c54db9dfec47c44bcb0246542) | `381ff579c1dc3a6c54db9dfec47c44bcb0246542` |
| [rustdesk-org/nokhwa](https://github.com/rustdesk-org/nokhwa/commit/f149b074d081004920495f04444503a2379ca795) | `f149b074d081004920495f04444503a2379ca795` |
| [rustdesk-org/parity-tokio-ipc](https://github.com/rustdesk-org/parity-tokio-ipc/commit/d0ae39bffe5d5a3e8d82a1b6bcb1ca5a9b2f1c01) | `d0ae39bffe5d5a3e8d82a1b6bcb1ca5a9b2f1c01` |
| [rustdesk-org/rdev](https://github.com/rustdesk-org/rdev/commit/0904f23ce496e255461a98848b85c11fa5a62eab) | `0904f23ce496e255461a98848b85c11fa5a62eab` |
| [rustdesk-org/rust-sciter](https://github.com/rustdesk-org/rust-sciter/commit/5322f3a755a0e6bf999fbc60d1efc35246c0f821) | `5322f3a755a0e6bf999fbc60d1efc35246c0f821` |
| [rustdesk-org/rust-webm](https://github.com/rustdesk-org/rust-webm/commit/d2c4d3ac133c7b0e4c0f656da710b48391981e64) | `d2c4d3ac133c7b0e4c0f656da710b48391981e64` |
| [rustdesk-org/sysinfo](https://github.com/rustdesk-org/sysinfo/commit/90b1705d909a4902dbbbdea37ee64db17841077d) | `90b1705d909a4902dbbbdea37ee64db17841077d` |
| [rustdesk-org/tao](https://github.com/rustdesk-org/tao/commit/288c219cb0527e509590c2b2d8e7072aa9feb2d3) | `288c219cb0527e509590c2b2d8e7072aa9feb2d3` |
| [rustdesk-org/tokio-socks](https://github.com/rustdesk-org/tokio-socks/commit/bdb9aa3de5bac41602d0742b8ef6bbc6bfebd127) | `bdb9aa3de5bac41602d0742b8ef6bbc6bfebd127` |
| [rustdesk-org/tokio-tungstenite](https://github.com/rustdesk-org/tokio-tungstenite/commit/c241b11b03de4881faf1ecd2fe6e867c92f3013b) | `c241b11b03de4881faf1ecd2fe6e867c92f3013b` |
| [rustdesk-org/tungstenite-rs](https://github.com/rustdesk-org/tungstenite-rs/commit/efce47e5364f00a63302cf07ab1fb13ded478914) | `efce47e5364f00a63302cf07ab1fb13ded478914` |
| [rustdesk-org/wallpaper.rs](https://github.com/rustdesk-org/wallpaper.rs/commit/ce4a0cd3f58327c7cc44d15a63706fb0c022bacf) | `ce4a0cd3f58327c7cc44d15a63706fb0c022bacf` |
| [rustdesk-org/wezterm](https://github.com/rustdesk-org/wezterm/commit/80174f8009f41565f0fa8c66dab90d4f9211ae16) | `80174f8009f41565f0fa8c66dab90d4f9211ae16` |
| [tauri-apps/tray-icon](https://github.com/tauri-apps/tray-icon/commit/0a5835b0e6828e37a1f781de9c2d671ae7a939e6) | `0a5835b0e6828e37a1f781de9c2d671ae7a939e6` |

The native build script `scripts/ports.cmake` from [Microsoft vcpkg revision 277978ad2eddc3b05ecf288dcd33071968cd2f79](https://github.com/microsoft/vcpkg/commit/277978ad2eddc3b05ecf288dcd33071968cd2f79) matched the recorded file SHA-256 `ae49e729c370bed1954cdd64875854fe1bb2ae4b9ed0316f6777d32ffeb9bd4a`.

## Verification limitations

These checks establish archive and recorded upstream input integrity within their tested scope. A full independent clean rebuild from this public-source archive has not been demonstrated, and source completeness has not been independently certified. The application was not rebuilt during this source release preparation. See [supplemental licence notices](THIRD-PARTY-NOTICES.md) for outstanding licence review questions. No claim of bit-for-bit reproducibility or complete legal clearance is made.

The source archive is the release-specific source offer; GitHub's automatic repository source snapshots contain only the repository documentation, not the full application source.
