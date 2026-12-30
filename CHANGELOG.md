# Changelog

Every release's notes on GitHub come from its section here (`## <version> — <date>`), so add one before tagging.

## 0.4.2 — 2026-12-30

- Security updates to the libraries inside the app: `url`, `cookie`, `rustix`, and on Linux `zbus`, `zvariant` and `tao`.
  Nothing else changes.

## 0.4.1 — 2026-11-03

- **Quit means quit.** After you quit the buddy from its menu, it no longer comes back when an agent finishes. It
  stays closed until you open it again, or until it starts with your computer.
- Security updates: zip 9 (fixes RUSTSEC-2026-0429) and 	okio 1.53.3, plus patch updates to Tauri and its plugins.

## 0.4.0 — 2026-10-22

- **It gets impatient.** If nobody answers, the buddy knocks for a while, then stomps out the "We Will Rock You"
  beat (boom, boom, clap!), pauses, knocks again, hammers on the glass - and cracks it. Then it looks a bit
  sheepish and goes back to its spot. Don't like it? Settings → Behavior → "Get impatient if I don't answer".
- **Cursor.** Connect it in Settings → Agents and the buddy knocks when Cursor's agent finishes.
- **What's new.** After an update you see what changed - like right now. Also in the tray: "What's New…".
- Clearer message when the agent's settings folder can't be written (usually a folder created with sudo on
  Linux or macOS), with the exact command that fixes it.

## 0.3.1 — 2026-10-21

- Security: the update download now uses the patched TLS certificate checks (rustls-webpki 0.103.16,
  webpki-root-certs 1.0.10).
- Tauri 2.12.4 and other dependency updates.
- Repository: CodeQL code scanning, a daily dependency audit and Dependabot; CI actions are pinned to exact commits.
  Older releases now say they are outdated and link to the latest one.

## 0.3.0 — 2026-10-21

- **Linux.** The same app on Linux (X11, or XWayland on a Wayland session): an AppImage that updates itself and a
  .deb. The tray icon, Claude Code / Codex hooks, open at login and single instance work like on Windows and macOS.
- If an agent finishes while the buddy isn't running, the hook starts it and the knock is no longer lost while the
  app is still loading.

## 0.2.1 — 2026-10-20

- macOS: a smaller Apple Silicon-only .dmg next to the universal one (both update the same way).

## 0.2.0 — 2026-10-19

- **macOS.** The same app now runs on macOS 14+ (Apple Silicon and Intel): a universal .dmg, the menu bar icon,
  hooks for Claude Code and Codex, "quiet when watching" for the Claude and Codex apps, open at login and
  self-update. It replaces the old Swift ClaudeBuddy, closing the old copy if it is still running.
- Sharper on Retina screens: the pet canvas is no longer drawn in a low-resolution layer.
- Settings: the Updates section could show up twice; fixed.
- Releases stay a draft until every platform is uploaded and the update manifest has been checked.

## 0.1.4 — 2026-10-17

- Bunny: a pink headband with a bow, and a smaller, softer mouth.
- The debug log now records which agent hook fired (event, session, turn, tool, app) - attach it to a bug report
  when the buddy knocks for nothing.

## 0.1.3 — 2026-10-16

- New character: **Byte**, a blocky little coder in Claude's colors. Now and then it pulls out a laptop, holds it
  in one hand and types with the other.
- MIT license.

## 0.1.2 — 2026-10-16

- Drop the buddy on an app and it stays in front of all apps, even when you click them (before, it slipped
  behind as soon as that app was clicked). Drop it on the desktop or the taskbar and it goes back behind your windows.
- The ninjas don't dance anymore; they train instead.
- New app icon: a knock on the glass.

## 0.1.1 — 2026-10-15

- Ninja moves are longer and choreographed like real martial-arts forms: strikes snap out, hold for a beat and
  return smoothly.
  - Kata: a 6 s form.
  - Kick: 2.8 s.
  - Shuriken: two throws, 2.8 s.
  - Sword: 5.2 s.

## 0.1.0 — 2026-10-15

First Windows release. It is a port of [ClaudeBuddy for macOS](https://github.com/pooriaanv/claudBuddy-Mac) 0.0.9.

- **Knocks when your agent needs you.** When Claude Code or Codex finishes a turn or asks for permission, the buddy
  comes up to the glass and knocks. Each character has its own knock sound. The bubble shows the project, and several
  sessions at once are queued.
- **Knock style.** Big in the middle of the screen, or right where it is (same spot, in front of every window).
- **Seven characters:** Buddy, Kitty, Puppy, Bunny, Robo, Ninja, Cyber Ninja.
  - They sit, walk, dance, nap and follow your cursor.
  - Click for hearts.
  - Drag and drop: the buddy falls back to the taskbar, or stays in front of the app you dropped it on until you use
    that app.
- **New moves.** Every character meditates now and then. The ninjas practice kata, kicks, shuriken and the sword.
- **Quiet mode** (optional): when you're already looking at the Claude/Codex desktop app, the buddy shows a small
  `✓ project` tag instead of knocking.
- **One-click agent hooks** for Claude Code and Codex.
  - Only the buddy's entries are added, a backup is kept, and your other hooks are untouched.
  - Any CLI can knock through `~/.claude-buddy/buddy-notify.exe`.
- **Settings:** size, mischief level, sound, open at login, English / فارسی.
- **Install.** Per-user install, no admin needed, and it updates itself.
