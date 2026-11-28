# TO_DO — tidal-reskin

**Status (2026-11-28): parked.** Spec written, no code yet. Pick up from "Next tasks" below.
Full spec: [docs/SPEC.md](docs/SPEC.md).

## Context notes

### Decisions made
- **Platform:** Windows desktop only for the MVP. No mobile.
- **Features:** playlists and search. Lossless playback is the main reason for the project.
- **Approach:** official TIDAL SDKs only (`@tidal-music/player`, `@tidal-music/auth`).
  Unofficial reverse-engineered APIs (e.g. `tidalapi`) rejected: against TIDAL's terms and break when TIDAL changes things.
- **Scope:** "Minimal" option. "Robust" extras (gapless queue, media keys, installer, auto-update) come later.
- **Stack:** Electron + TypeScript + Vite, plain CSS animations, no UI framework.
- **Git workflow:** first commit went straight to `main` (empty repo). From now on, code goes through branches and pull requests.

### Verified findings (from inspecting `@tidal-music/player` v0.20.1)
- Supported quality values: `LOW`, `HIGH`, `LOSSLESS`, `HI_RES_LOSSLESS`.
- SDK reports the quality actually playing (`actualAudioQuality`), so lossless can be proven, not assumed.
- SDK supports Widevine and PlayReady DRM, and uses Shaka Player in the browser.
- Exclusive-mode / bit-perfect output needs `window.NativePlayerComponent`, which only TIDAL's own desktop app provides. **Our app cannot get it** → output goes through the Windows shared mixer (lossless stream, possibly resampled). Mitigation: match the device sample rate in Windows Sound settings.
- Without sign-in, playback is limited to 30-second previews.

### Still unverified
- Whether apps registered on the TIDAL developer platform get lossless, or a lower cap.
- Whether lossless streams are DRM-protected (if so, stock Electron may fail → use castLabs Electron).
- Exact OAuth scope names for playback, playlists, search.
- TIDAL developer terms for full-track playback in third-party apps (app kept to personal use).

### Environment (owner's Windows machine)
- GitHub CLI installed at `C:\Program Files\GitHub CLI\gh.exe`, signed in as `debighosh` (admin on this repo).
- Git Credential Manager has the GitHub login, so push works.
- Local working copy used so far: `C:\Users\debas\OpenBot\Agents\agent-1f7ce36e-2188-4946-8128-a66f543b3eb9\tidal-reskin`.

## Next tasks

### Owner (blocking)
- [ ] Register an app at developer.tidal.com and get the **client ID** (no client secret needed).
- [ ] Add redirect URI `http://localhost:8765/callback` to that app (or note which format the dashboard accepts).
- [ ] Approve or edit [docs/SPEC.md](docs/SPEC.md).

### Phase 0 — playback spike (branch `spike/playback`, about one day, go/no-go gate)
- [ ] Minimal Electron app: sign in with PKCE via localhost callback.
- [ ] Confirm the scope names against TIDAL docs.
- [ ] Play one known track and confirm it is **full length**, not a preview.
- [ ] Log `actualAudioQuality`; must be `LOSSLESS` or `HI_RES_LOSSLESS`.
- [ ] If DRM playback fails in stock Electron, retry with castLabs Electron.
- [ ] Write results in `docs/SPIKE_RESULTS.md`. If any must-pass item fails, stop and re-plan.

### Phase 1 — MVP build (only after the spike passes)
- [ ] App shell with hardening (context isolation, sandbox, CSP), sign-in / sign-out, tokens in `safeStorage`.
- [ ] TIDAL client module: playlists, playlist tracks, search, mapped to our own types.
- [ ] Player adapter: play / pause / next / previous / seek / volume + state stream.
- [ ] Cassette UI: spinning reels, tape counter, track label, quality badge.
- [ ] Failure handling from SPEC §5 (token refresh, revoked privileges, region, network, device loss, preview fallback).
- [ ] Run the acceptance checks in SPEC §9.

### Later — "Robust" phase
- [ ] Gapless queue with next-track preload.
- [ ] Keyboard media keys.
- [ ] Installer and auto-update.
- [ ] Better recovery from audio device changes.
