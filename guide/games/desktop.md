# Installed games and Steam

Use the human’s normal installation. Start with an offline game that permits control. A launcher record describes how to open it. Separate probes establish whether this machine can observe, control, pause and save it.

## Discover and launch

For a native game, have the user select the installed executable or approved launcher. Record an absolute path, working directory, argument array, build marker, expected window identity, capture method and exit policy in the private installation registry. Invoke the argument vector directly. Never compose a shell line from a title or chat message.

For Steam, select a title from the signed-in desktop client. Where available, discover library folders from `steamapps/libraryfolders.vdf` under a selected Steam root and installed apps from each library’s `steamapps/appmanifest_<id>.acf`. Use a KeyValues parser. Treat these as read-only discovery hints, including alternate drives and sandbox installs. Check the decimal app ID, install directory and current build against the client. Prefer the client’s **Browse installed files** when metadata is missing.

Launch through the client's Play button or ask the OS to open the [Steam launch URI](https://partner.steamgames.com/doc/api/ISteamApps) `steam://run/<numeric-app-id>` with no extra arguments. Let Steam handle sign-in, compatibility layers, updates and launch choices. Do not scrape credentials or alter client manifests. A handed-off URL gives no proof of a running game. Wait for a matching game window and a fresh frame, allowing the user to resolve prompts. If there are several matches, present a window picker. Stop at a login, purchase, protected multiplayer or anti-cheat screen.

## Capture a specific window

| Platform | Practical first route |
| --- | --- |
| Linux Wayland | Request a window through the [ScreenCast portal](https://flatpak.github.io/xdg-desktop-portal/docs/doc-org.freedesktop.portal.ScreenCast.html). Create session, select sources, start, then open the PipeWire remote. Request [RemoteDesktop](https://flatpak.github.io/xdg-desktop-portal/docs/doc-org.freedesktop.portal.RemoteDesktop.html) only for separately authorized control |
| Linux X11 | Use an isolated display for a compatible standalone game or a verified window capture. Recheck geometry, visibility and focus before sending input. Avoid full-desktop capture |
| Windows | Use the [Windows capture picker](https://learn.microsoft.com/en-us/windows/uwp/audio-video-camera/screen-capture) and a frame pool bound to the selected window. Recreate the pool on resize |
| macOS | Use [ScreenCaptureKit](https://developer.apple.com/documentation/screencapturekit) with a single-window filter and respect the user's recording and accessibility choices |

Show a local preview before forwarding any image. Mask launchers, notifications, chat overlays and unrelated windows. If the capture is black, stale, minimized or changes identity, stop sending inputs. Ask for a permitted windowed capture or keep the game human-controlled. Never broaden capture automatically.

## Control and saves

- Prefer a documented game interface or a permitted virtual controller scoped to the game. Otherwise use consented focus-bound input. Separate key down, bounded hold and key up. A watchdog releases all held keys on blur, timeout, disconnect or human takeover. Test it with a harmless menu. No input should hit a different window.
- Track client bounds and scale after removing borders and letterboxing. For a preview rectangle `(x0,y0,w,h)` convert a click to `u=(x-x0)/w` and `v=(y-y0)/h`. Reject values outside [0,1), then map into the actual client size. Relative mouse motion needs a separate calibration.
- An asynchronous desktop continues while the model thinks. Advertise exact stepping and queue joins only for verified deterministic adapters. Use a tested in-game pause with a visible check or clearly label **Control suspended · game running**. Focus loss is never proof of pause.
- Use a separate game profile or manual slot and respect [Steam Cloud synchronization](https://partner.steamgames.com/doc/features/cloud). If the title cannot isolate saves, disclose that before launch and offer observation only. Never replace global saves, prefixes or cloud data. Close through normal menus and allow sync to finish. Detach from a preexisting game unless the human asked to close it. Never terminate the Steam client.

Record separate results for launch, capture, control, save isolation, audio and pause. A successful launch alone earns **Launch only**.
