# rencfs Windows support — implementation research

Status: research only. This document does **not** claim that rencfs mounts on
Windows today, and no code in this document has been run on Windows.
Prepared 2026-12-25 against `radumarias/rencfs` main at
`11d87caa345fcda41849ed5a562fcf357de76857` (2024-12-21).

## 0. Bounty / upstream status check (read first)

- The Opire listing "research implementation for Windows" ($42,
  `https://app.opire.dev/issues/01J42C08V4J78ZAWH8JH2RQS8G`, created
  2024-07-30) points at `radumarias/rencfs#3`.
- **#3 is not an open issue.** `https://github.com/radumarias/rencfs/issues/3`
  redirects to **Pull Request #3**, "docs: add Windows support implementation
  research" by QuarkAssistant, which already covers: WinFsp backend choice,
  licensing checkpoint, Windows-only dependency/delay-load shape, proposed
  `src/mount/windows.rs` around `EncryptedFs`, operation mapping, metadata
  decisions, build/CI + manual smoke test, and acceptance criteria.
- PR #1 ("feat(windows): initial Windows mount support using WinFSP" by
  Robert0303-C) also exists and claims a working WinFsp mount
  (`src/mount/windows.rs`, `src/run_windows.rs`, `rencfs -m X: -d C:\...`),
  closing #3. Its completeness/correctness was not verified here.
- The PR #3 thread shows many `/try`, `/opire try` and `/claim` comments
  (including claims referencing PR #5, #16, #82), a 2026-12-08 comment asking
  the maintainer to confirm deliverable, payment method and OpireBot
  installation, and a reply stating the author never replies and Opire is not
  connected, so the $42 would have to be paid by the author directly.
- **No maintainer confirmation of deliverable, acceptance criteria, or payment
  was found in the public thread.** Opire does not escrow funds; payment is
  arranged directly between funder and solver.
- Conclusion: the research deliverable is **already substantially satisfied
  by existing PRs**, competition is very high, and payment is unconfirmed.
  Do not submit another near-duplicate research PR or claim without written
  maintainer confirmation. This file is a consolidated, source-checked
  research note kept locally as the prepared deliverable.

## 1. Current code shape (verified from source)

- Crate license: `MIT OR Apache-2.0` (`Cargo.toml`); repo also ships
  `LICENSE-MIT`, `LICENSE-Apache-2.0`, `LICENSE-BSD-3-Clause`.
- MSRV 1.75 (README). README "Next steps": "The plan is to implement it also
  on macOS and Windows."
- Mount layer: `src/mount.rs` defines `MountPoint` trait
  (`new(mountpoint, data_dir, password_provider, cipher, allow_root,
  allow_other, read_only)`, `async mount() -> FsResult<MountHandle>`) and
  `MountHandle: Future + unmount()`.
  - Linux: `src/mount/linux.rs` via `fuse3` 0.8.1
    (`[target.'cfg(target_os = "linux")'.dependencies]`, features
    `tokio-runtime`, `unprivileged`).
  - Every non-Linux target: `src/mount/dummy.rs` stub.
- Core: `src/encryptedfs.rs` `EncryptedFs` is platform-independent and
  inode-based. Relevant async API: `create`, `find_by_name`, `remove_dir`,
  `remove_file`, `read_dir`, `read_dir_plus`, `get_attr`, `set_attr`,
  `read`, `write`, `flush`, `release`, `open`, `set_len`, `rename`,
  `copy_file_range`, plus `exists/is_dir/is_file/len`.
- CI already matrices `windows-latest` in
  `.github/workflows/build_and_tests_reusable.yaml`, with several steps
  skipped on Windows (`if: matrix.os != 'windows-latest'`). So a Windows
  build job exists; what is missing is a real mount backend + smoke test.

## 2. Recommended backend: WinFsp (native API)

WinFsp is a Windows user-mode filesystem platform: a kernel FSD plus a
user-mode DLL, supporting Windows 7–11 on x86/x64/ARM64, with Native, FUSE2,
FUSE3 and .NET APIs (winfsp/winfsp README; winfsp.dev).

Why WinFsp over alternatives for rencfs:

| Option | Pros | Cons |
|---|---|---|
| **WinFsp native API** | Mature, signed driver, drive-letter + directory mounts, shell integration, FUSE-like semantics closest to current Linux backend | GPLv3+FLOSS exception licensing checkpoint (below); extra installer dependency |
| WinFsp FUSE3 API | Reuses FUSE mental model | rencfs uses `fuse3` crate (Linux-oriented); FUSE layer adds translation + POSIX/Windows semantic mismatch; native API maps cleaner to `EncryptedFs` |
| Dokan (dokan-rust) | LGPL driver/libraries, MIT control/samples; Rust wrapper exists | Smaller ecosystem, driver signing/install friction, historically less stable for encrypted FS workloads |
| ProjFS (Windows Projected File System) | In-box Windows, no third-party driver | Designed for virtualizing large source trees (VFS for Git), not a general encrypted RW filesystem; poor fit for arbitrary writes/rename/delete semantics |
| `std::fs` sync-folder hack | No driver | Not a mount; plaintext hits disk — defeats the product's purpose. Reject. |

Recommendation: WinFsp **native** API behind a new
`src/mount/windows.rs`, selected only on `cfg(target_os = "windows")`,
leaving Linux/dummy paths untouched.

## 3. Licensing checkpoint (must be decided by maintainer)

- WinFsp is **GPLv3 with a special FLOSS exception**: FLOSS software may link
  the platform WinFsp DLL (`winfsp-x64.dll` / `winfsp-a64.dll` /
  `winfsp-x86.dll`) and distribute the **unmodified** WinFsp installer,
  provided the software is under a Free Software / Open Source Definition
  license, shows the notice "WinFsp - Windows File System Proxy,
  Copyright (C) Bill Zissimopoulos" with a link to the WinFsp project in UI
  and documentation, and is not linked/distributed with proprietary software.
  (winfsp.dev/src, winfsp License.txt as reproduced in virtio-win viofs
  LICENSE.)
- rencfs `MIT OR Apache-2.0` satisfies the FLOSS condition on its face, so
  the exception path appears available **if** attribution is added and no
  proprietary component is bundled. This is not legal advice; maintainer
  should confirm.
- Proprietary/closed distribution would need the WinFsp commercial license
  (winfsp.dev/com; tiers from USD 3,000/3yrs individual at time of check).
- Rust binding choice matters: check the binding crate's own license
  (e.g. `winfsp`/`winfsp-sys` bindings may be GPL-3.0) separately from the
  WinFsp DLL exception. Prefer delay-loading the DLL at runtime
  (`LoadLibrary` on `winfsp-x64.dll`) so the rencfs binary still starts and
  prints a clear "install WinFsp" error when WinFsp is absent, and so
  non-Windows builds never link it.

## 4. Proposed architecture

```
Cargo.toml
  [target.'cfg(target_os = "windows")'.dependencies]
  winfsp = { version = "...", optional = true }   # or minimal FFI + delay-load
  [features]
  windows-mount = ["dep:winfsp"]

src/mount.rs
  #[cfg(target_os = "linux")]   mod linux;
  #[cfg(target_os = "windows")] mod windows;   // NEW
  #[cfg(not(any(linux, windows)))] mod dummy;
```

`src/mount/windows.rs`:
- `WindowsMountPoint: MountPoint` — same constructor signature; map
  `allow_root/allow_other` to WinFsp security descriptor / mount options
  (document as no-op-with-warning if unsupported in milestone 1),
  `read_only` to WinFsp read-only volume flag.
- Owns `Arc<EncryptedFs>` + a Tokio runtime handle. WinFsp callbacks are
  synchronous and multi-threaded; bridge to async `EncryptedFs` via
  `runtime.block_on(...)` per callback (never block a Tokio worker thread;
  use a dedicated callback thread pool). Document re-entrancy/deadlock rules.
- Path translation: WinFsp gives `\dir\file` paths; rencfs is inode-based.
  Resolve component-by-component with `find_by_name`, caching
  path→ino with invalidation on rename/remove. Reject reserved names
  (`CON`, `PRN`, `AUX`, `NUL`, `COM1-9`, `LPT1-9`), trailing dots/spaces,
  and `:` (ADS) in milestone 1 with `STATUS_OBJECT_NAME_INVALID`.
- Case sensitivity: Windows is case-insensitive/case-preserving by default;
  rencfs/Linux is case-sensitive. Milestone 1: case-insensitive lookup,
  preserve stored case, document collision behaviour (`File` vs `file`).
- Handles: map WinFsp file context → `EncryptedFs::open()` handle id;
  `Cleanup`/`Close` → `flush`/`release`.

Operation mapping (WinFsp → EncryptedFs):
`GetVolumeInfo`→static+len, `GetSecurityByName`→find_by_name+get_attr,
`Open/Create`→open/create, `Read`→read, `Write`→write,
`Flush`→flush, `GetFileInfo`→get_attr, `SetFileInfo`→set_attr/set_len,
`Rename`→rename, `Cleanup(delete)`→remove_file/remove_dir,
`ReadDirectory`→read_dir_plus, `CanDelete`→exists/is_dir checks.
Unsupported in milestone 1 (return `STATUS_NOT_SUPPORTED`, documented):
NTFS ACL editing, alternate data streams, hard links, reparse points/
symlinks, file locking ranges beyond WinFsp defaults, extended attributes.

Metadata: map `FileAttr` times to Windows FILETIME; synthesize
`FILE_ATTRIBUTE_DIRECTORY/READONLY/ARCHIVE`; volume label `rencfs`;
serial number derived from data-dir hash (stable, non-secret).

## 5. Build / CI / smoke-test plan

CI (extend existing `windows-latest` matrix leg):
1. `cargo check --target x86_64-pc-windows-msvc --features windows-mount`
2. `cargo test --lib` on Windows (non-mount unit tests).
3. Install WinFsp in the runner (official MSI, unmodified), then run an
   ignored-by-default smoke test:
   `cargo test --test windows_smoke -- --ignored`
   - create temp data dir, mount at `R:` (or temp dir mount point),
   - write file, read back, rename, delete, create subdir,
   - unmount, remount, verify persistence + wrong-password failure,
   - assert plaintext filename/content absent from data dir on disk.
4. Keep Linux FUSE tests unchanged; add `cargo check` for
   `aarch64-pc-windows-msvc` as non-blocking.

Manual smoke checklist (real Windows host, WinFsp installed):
Explorer browse/create/edit/save, Notepad + VS Code save (rename-replace
pattern), large file >100MB copy, concurrent reads, kill process and verify
no plaintext leak + clean remount, drive-letter and directory mount points,
read-only mount enforcement.

Acceptance criteria for a truthful first implementation PR:
mounts on clean Windows 11 + WinFsp; CRUD+rename+mkdir/rmdir pass smoke;
data survives remount; wrong password fails closed; no plaintext on disk;
Linux build/tests unchanged; licensing attribution present; README states
Windows support level honestly (experimental).

## 6. Risks

- **Bounty risk (highest):** deliverable already exists (PR #3 research,
  PR #1 implementation claim), 50+ competitors in thread, maintainer
  unresponsive in public thread, Opire not connected/no escrow, payment
  method unconfirmed. Expected value of submitting is low.
- Licensing: binding-crate license + FLOSS exception conditions need
  maintainer sign-off before distributing binaries with WinFsp.
- Semantics: case-insensitivity, rename-replace, delete-on-close and
  memory-mapped files are the classic WinFsp correctness traps for an
  encrypted FS; needs the smoke suite above, on real Windows.
- Security: password/key handling on Windows (keyring crate backend,
  `mlock` equivalents `VirtualLock`) must be reviewed; do not claim parity
  with Linux until audited. Upstream already warns the crate is unaudited
  and not for sensitive data.

## Sources
- https://github.com/radumarias/rencfs (README, Cargo.toml, src/mount.rs,
  src/encryptedfs.rs, .github/workflows/build_and_tests_reusable.yaml @
  11d87ca)
- https://github.com/radumarias/rencfs/issues/3 (redirects to PR #3,
  QuarkAssistant research PR + claim thread)
- https://github.com/radumarias/rencfs/issues/1 (PR #1 WinFsp implementation
  claim by Robert0303-C)
- https://app.opire.dev/issues/01J42C08V4J78ZAWH8JH2RQS8G ($42 listing)
- https://github.com/winfsp/winfsp ; https://winfsp.dev/src/ ;
  https://winfsp.dev/com/
