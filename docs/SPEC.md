# Tidal Reskin — MVP Spec (Minimal)

Status: **Draft, awaiting approval**
Scope: Windows desktop only. No mobile, no macOS/Linux for the MVP.

## 1. Goal

A minimalist desktop player with an 80s cassette-deck look that plays music from
the owner's paid TIDAL account in **lossless** quality, using TIDAL's official
SDKs only.

## 2. Non-goals (MVP)

- Mobile, macOS, Linux.
- Offline downloads or any audio caching to disk.
- Bit-perfect / WASAPI exclusive-mode output (not available to third-party apps; see §6).
- Editing playlists, favoriting, recommendations, lyrics, video.
- Multi-user support or distribution to other people.
- Auto-update and installer polish (deferred to "Robust" phase).

## 3. User stories

1. As the owner, I sign in with my TIDAL account once and stay signed in across restarts.
2. I see my playlists and open one to see its tracks.
3. I search TIDAL and get tracks, albums and artists I can play.
4. I play, pause, skip next/previous, seek and change volume.
5. The cassette UI reacts: reels spin while playing and stop on pause; a tape counter shows progress; the "label" shows title and artist.
6. A quality badge shows what is *actually* playing (e.g. `FLAC 16/44.1`, `HI-RES 24/96`), not just what was requested.
7. I can sign out, which removes my stored login.

## 4. Architecture

```
┌──────────────────────── Electron app ────────────────────────┐
│ Main process (Node)                 Renderer (sandboxed UI)  │
│  - OAuth login window / loopback     - Cassette UI (HTML/CSS)│
│    callback on localhost:8765        - @tidal-music/player   │
│  - Token store (safeStorage/DPAPI)   - TIDAL API client      │
│  - IPC: getToken, refresh, signOut     (playlists, search)   │
└──────────────────────────────────────────────────────────────┘
           │ OAuth 2.1 + PKCE                │ HTTPS
           ▼                                 ▼
     login.tidal.com                 TIDAL API + stream CDN
```

**Stack:** Electron, TypeScript, Vite, `@tidal-music/auth`, `@tidal-music/player`
(verified at v0.20.1), plain CSS for animation. No UI framework.

**Boundaries**
- **Main process** owns secrets: tokens never reach disk unencrypted and never reach logs.
- **Renderer** owns UI and playback. It gets access tokens only through a narrow IPC API.
- **TIDAL client module** is the only code that knows TIDAL API URLs and response shapes. UI depends on our own small types (`Track`, `Playlist`, `SearchResult`), not raw API JSON.
- **Player adapter** wraps the SDK so the UI only sees `play/pause/next/prev/seek/volume` and a state stream (`state`, `position`, `duration`, `actualQuality`).

**Electron hardening:** `contextIsolation: true`, `sandbox: true`,
`nodeIntegration: false`, strict Content Security Policy, preload script exposes
only the IPC calls listed above, navigation locked to the app and TIDAL login.

## 5. Contract

**Inputs**
- TIDAL login via TIDAL's own sign-in page (Authorization Code + PKCE, redirect `http://localhost:8765/callback`).
- Search text; playlist / track selection; transport controls.
- Config: `TIDAL_CLIENT_ID` (public client ID, no client secret).

**Outputs**
- Lists of the user's playlists and their tracks.
- Search results: tracks, albums, artists.
- Full-track playback with play / pause / next / previous / seek / volume.
- Cassette UI state and the actual-quality badge.

**Invariants**
- The app never sees or stores the user's password.
- Tokens are stored only via Electron `safeStorage` (Windows DPAPI); sign-out deletes them.
- No audio bytes are written to disk.
- Playback goes only through `@tidal-music/player`.
- Requested quality is `HI_RES_LOSSLESS`, with SDK fallback to `LOSSLESS`; adaptive bitrate is disabled so quality does not silently drop.

**Failure handling**

| Situation | Behavior |
|---|---|
| Access token expired | Refresh silently; if refresh fails, return to sign-in screen |
| Subscription lapsed / streaming privileges revoked (SDK event) | Stop, show "tape jammed" state with the reason |
| Track not available in region | Skip to next, show a short note |
| Network drop | Pause, retry with backoff, resume when back |
| Audio output device lost (e.g. after sleep) | Stop cleanly and show a message instead of looping errors |
| Playback falls back to 30-second preview | Treat as an error and show it; never pretend it is full playback |

## 6. Known limits

- **Not bit-perfect.** Exclusive-mode output in the SDK relies on a native
  component (`window.NativePlayerComponent`) supplied only by TIDAL's own desktop
  app. Our app plays through Chromium and the Windows shared-mode mixer. The
  stream is lossless; Windows may resample it to the output device's rate.
  Mitigation: set the device sample rate in Windows Sound settings to match
  (44.1 kHz for CD-quality, 96 kHz for most hi-res).
- **Terms of use.** TIDAL developer terms for full-length third-party playback
  were not confirmed. This app is for the owner's personal use only.

## 7. Phase 0 — Playback spike (gate)

A throwaway proof, about one day, before any UI work. **If it fails, we stop and re-plan.**

Must prove:
1. Sign-in with PKCE completes and returns a token with the playback permission.
2. One known track plays **full length** (not a 30-second preview).
3. The SDK reports `actualAudioQuality` of `LOSSLESS` or `HI_RES_LOSSLESS`.
4. DRM works in our Electron build. If stock Electron cannot play protected
   streams, switch to castLabs Electron (Widevine-enabled) and retest.
5. Exact OAuth scope names for playback, playlists and search are confirmed against TIDAL's docs.

## 8. Phase 1 — MVP build

1. App shell, hardening, sign-in / sign-out, token storage.
2. TIDAL client: playlists, playlist tracks, search.
3. Player adapter and transport controls.
4. Cassette UI and quality badge.
5. Failure handling from §5.

## 9. Acceptance checks

- [ ] Full track plays and the badge shows `LOSSLESS` or better.
- [ ] A playlist loads and plays in order; next/previous work.
- [ ] Search returns results that play.
- [ ] Restarting the app keeps the user signed in.
- [ ] Sign-out deletes the stored token (verified by restart landing on sign-in).
- [ ] Unplugging the network pauses and recovers without a crash.
- [ ] No token appears in logs or plain files on disk.

## 10. Owner actions needed

1. Register an app at developer.tidal.com and share the **client ID** (no secret).
2. Add redirect URI `http://localhost:8765/callback` to that app (or report the format the dashboard accepts).

## 11. Later ("Robust" phase)

Gapless queue with next-track preload, media keys, auto-update and installer,
better recovery from device changes.
