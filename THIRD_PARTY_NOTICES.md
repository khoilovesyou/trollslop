# Third-party notices

TrollSlop is a private fork of TrollFools (MIT). Kernel access components are
derived from the following projects and keep their original licenses:

- **Terminus** (Revealer-team/Terminus, GPL-3.0), **FilzaJailed27 3.7.3**
  (34306, GPL-3.0) and **Cyanide-terminus** (kolbicz, GPL-3.0): ANE kernel
  R/W, sandbox token escape, bundle write window, ownership helpers, and the
  108-entry exact machine/build profile catalogue + build aliases + S9/S10 HWX
  templates.
- **lara-f2** (Ping-2o/lara-f2, AGPL-3.0): F2 plane-ID kernel R/W backend,
  `libkrw` stable socket carrier, signed offsets profile loader and sealed
  Terminus-style HWX templates. `app-xct/src/lara/` is a vendored copy of
  `lara/kexploit` with symbols prefixed `lara_` to coexist with Terminus.
  Ed25519 verification uses the bundled OpenSSL `libcrypto.3.dylib` via
  `TrollSlopLaraEd25519.m` instead of CryptoKit.
- **TrollStore27** (embabyty/TrollStore27, ios27 branch): fastPathSign ad-hoc
  `SecCodeSigner` + CoreTrust multiple-signer signing sequence.
- **ChOma** (opa334/ChOma, MIT): Mach-O/code-signature helpers and CoreTrust
  bypass.
- **Erosion** (jailbreakdotparty/Erosion): UI layout reference.
