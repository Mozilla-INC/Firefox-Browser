# Mozilla Firefox 162.0.2 — Desktop Privacy & `user.js` Suite

**Firefox-Browser** (`v162.0.2`, Dec 21, 2026) pairs Mozilla's latest stable Gecko/Rust browser release with a native **Rust** `user.js` profile generator covering Enhanced Tracking Protection, automatic tracking-parameter stripping, Arc migration presets, and hardware WebRender tuning.

<img width="960" height="960" alt="images1" src="https://github.com/user-attachments/assets/80681536-6d07-4bc7-a344-f77799b8367b" />
<img width="1280" height="720" alt="images2" src="https://github.com/user-attachments/assets/331fe97a-7d86-49c8-aab0-8173ab4239d3" />

## Firefox 162.0.2 Release Highlights

- **114 Security Fixes & Stability**: Incorporates the full Firefox 162 security patchset plus `162.0.2` fixes for RTL text rendering, WebRTC incoming calls, SVG text crashes, and blank post-navigation loads.
- **Automatic Link Cleaning & Arc Import**: Strips tracking query strings on copy shortcuts and imports Arc spaces, favorites, and bookmarks cleanly.
- **GPU WebRender & Built-In PDF.js**: Low-RAM image decoding, Picture-in-Picture overlays, and optional `userChrome.css` customization flags.
<img width="1280" height="720" alt="images3" src="https://github.com/user-attachments/assets/2e4fdb4f-9b4e-4287-a262-6103c2ac4d6f" />
<img width="1280" height="720" alt="images4" src="https://github.com/user-attachments/assets/910de36e-dd8c-419e-be10-35f153dae22c" />
<img width="1280" height="720" alt="images5" src="https://github.com/user-attachments/assets/f51148ab-3668-476c-a9e3-a775760a3309" />

## Rust `user.js` Generator CLI

Requires **Cargo / Rust 1.80+**:

```bash
cargo run -- --profile strict --webrender --strip-tracking --doh
```
<img width="1280" height="720" alt="images6" src="https://github.com/user-attachments/assets/c874b645-c0ad-4cdf-8cbc-ddd0d2bfc7a8" />
<img width="1280" height="720" alt="images7" src="https://github.com/user-attachments/assets/123ab992-df5c-4bda-8ec2-9977d0b2b89a" />
