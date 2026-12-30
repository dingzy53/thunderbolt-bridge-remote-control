English | [简体中文](README.zh-CN.md)

# Remote control over a Thunderbolt bridge

Connect two computers with one Thunderbolt cable, then use one from the other with [Sunshine](https://github.com/LizardByte/Sunshine) (host) and [Moonlight](https://github.com/moonlight-stream/moonlight-qt) (client). The cable provides a direct network path. Moonlight can still select Wi-Fi, so check the actual stream in section 4.

**Tested with a macOS host and a Linux client.** I use it to control a MacBook with a broken screen from my Fedora laptop, for desktop work rather than gaming. Other combinations may work, but I have not tried them.

| | Host (controlled) | Client (in front of you) |
| --- | --- | --- |
| Machine | MacBook Pro 13", M1, 8 GB | Lenovo ThinkBook 14 G4 IAP, i5-1240P, Iris Xe |
| OS | macOS Sonoma 14.8 | Fedora 44, KDE Plasma, Wayland |
| Software | Sunshine 2026.914.233613 | Moonlight 6.2.0 (Flatpak) |
| Bridge address | `10.0.0.1` | `10.0.0.2` |

Lenovo lists [Thunderbolt 4 cable 4X91K16968](https://support.lenovo.com/ca/en/accessories/acc500305-lenovo-thunderbolt-4-cable-07m-overview-and-parts) at 0.7 m.

## 1. Set up the bridge

These examples use `10.0.0.0/16`. If your home or office network already uses `10.0.x.x`, choose another private range for both machines.

### macOS

1. Connect the cable.
2. Open **System Settings → Network → Thunderbolt Bridge → Details**. If the service is missing, [add the Thunderbolt Bridge service](https://support.apple.com/guide/mac-help/mchld53dd2f5/mac) first.
3. Under **TCP/IP**, set **Configure IPv4** to **Manually**, IP address `10.0.0.1`, subnet mask `255.255.0.0`. Leave the router empty.
4. Optional: under **Hardware**, configure manually and set a custom MTU of `9000`. Use the same MTU on both machines.

### Linux (NetworkManager)

With the cable connected to the Mac, find the Linux interface. The [Thunderbolt network driver](https://docs.kernel.org/admin-guide/thunderbolt.html#networking-over-thunderbolt-cable) can create a separate interface for each port.

```bash
nmcli device status
```

The examples use `thunderbolt0` for both the interface and the new profile. If your interface has another name, substitute it throughout the Linux commands. Create the profile once. On later connections, use the activation step below.

The IPv4 and IPv6 `never-default` options keep this profile from becoming the default route for either protocol. [Link-local IPv6](https://www.networkmanager.dev/docs/api/latest/nm-settings-nmcli.html) keeps the bridge from learning routes and DNS servers from router advertisements.

```bash
nmcli connection add type ethernet con-name thunderbolt0 ifname thunderbolt0 \
  ipv4.method manual ipv4.addresses 10.0.0.2/16 ipv4.never-default yes \
  ipv6.method link-local ipv6.never-default yes
```

Only if you also selected MTU 9000 on the Mac, set it on this profile.

```bash
nmcli connection modify thunderbolt0 802-3-ethernet.mtu 9000
```

Activate the profile in either case and check the displayed MTU against the Mac.

```bash
nmcli connection up thunderbolt0
ip link show dev thunderbolt0
```

I tested with the Fedora interface in firewalld's `trusted` zone. **Keep your existing firewall policy for the first test.** The [trusted zone](https://firewalld.org/documentation/zone/predefined-zones.html) accepts all incoming connections on the interface. That exposes unrelated services to the peer. A [firewall reload](https://firewalld.org/documentation/man-pages/firewall-cmd.html) can also discard unrelated runtime rules.

If firewalld is running, check the active zone without changing it.

```bash
firewall-cmd --get-zone-of-interface=thunderbolt0
```

I have not tested Moonlight with a more restrictive zone on this hardware. If you also need inbound SSH, allow just that service from the intended peer under your local firewall policy.

### Check the link

```bash
ip route get 10.0.0.1                # should say "dev thunderbolt0"
ping -c 5 10.0.0.1                   # 1 ms or less here
ping -c 3 -M do -s 8972 10.0.0.1     # only if you set MTU 9000 on both sides
```

## 2. Set up Sunshine on the Mac

You need a working way to see and control the Mac for this part. **Do the initial setup on a trusted network.** Until you set `bind_address`, [Sunshine's defaults](https://docs.lizardbyte.dev/projects/sunshine/v2026.914.233613/md_docs_2configuration.html) bind to all interfaces and allow web UI access from the LAN.

1. For the M1 in this guide, select `Sunshine-macOS-arm64.dmg` from the [tested release](https://github.com/SunshineStream/Sunshine/releases/tag/v2026.914.233613). Open the DMG and drag `Sunshine.app` into Applications. [This build's instructions](https://docs.lizardbyte.dev/projects/sunshine/v2026.914.233613/md_docs_2getting__started.html) describe experimental macOS support. Check your macOS version and processor against the requirements if you choose another release.
2. Start it **as an app**, not by running its binary in a shell ([why](#mouse-moves-but-clicks-do-nothing)):

   ```bash
   open -a /Applications/Sunshine.app
   ```

3. In **System Settings → Privacy & Security**, allow Sunshine under **Screen Recording** (picture) and **Accessibility** (mouse and keyboard). This build may request microphone permission. For native system audio on Sonoma, leave **Audio Sink** blank. Restart Sunshine after adjusting permissions.
4. On the Mac itself, open `https://localhost:47990`. The default certificate is self-signed. Check the address before continuing and create a unique login for Sunshine.
5. Quit Sunshine, edit `~/.config/sunshine/sunshine.conf` and restart it. Update existing keys in place. Use your Mac's bridge address below.

   ```ini
   bind_address = 10.0.0.1
   address_family = ipv4
   upnp = disabled
   ```

`bind_address` selects a local listening address. Anyone who can route to that address may still reach the service. The web UI moves to `https://10.0.0.1:47990`. Confirm you can open it there after restarting. The streaming encryption setting for LAN connections is separate and defaults to off in this version.

If the Mac falls asleep on its charger, run [`caffeinate`](https://github.com/apple-oss-distributions/PowerManagement/blob/main/caffeinate/caffeinate.8) in a Mac terminal during the session. The `-s` option prevents system sleep on AC power. Stop it with Ctrl+C when finished.

```bash
caffeinate -s
```

Display sleep is separate. If the stream goes blank when the display sleeps, try `caffeinate -s -d` while plugged in. The display can stay on even on battery with `-d`. Check this on your Mac with the lid open. These commands leave your saved power settings alone.

## 3. Set up Moonlight on Linux

Run `flatpak remotes` and check for an enabled remote named `flathub`. If it is missing, follow the [Fedora Flathub setup guide](https://flathub.org/setup/Fedora) before installing [Moonlight](https://flathub.org/apps/com.moonlight_stream.Moonlight).

```bash
flatpak install flathub com.moonlight_stream.Moonlight
flatpak run com.moonlight_stream.Moonlight
```

1. In the settings, turn off **Automatically find PCs on the local network** ([why](#the-stream-silently-uses-wi-fi)).
2. Add the PC manually as `10.0.0.1`.
3. When Moonlight shows a PIN, open `https://10.0.0.1:47990` on the Mac. Sign in, open **PIN**, enter the code from your client and give the device a name. Confirm that pairing succeeds.
4. Start the desktop stream.

The settings I use:

| Setting | Value |
| --- | --- |
| Resolution | 2560x1600 (the Mac panel's native size) |
| Frame rate | 60 FPS |
| Bitrate | 150 Mbps |
| Codec | Automatic (picks HEVC) |
| V-Sync, frame pacing | Off |
| Optimize mouse for remote desktop instead of games | On |
| Display mode | Borderless windowed |

[Moonlight shortcuts](https://github.com/moonlight-stream/moonlight-docs/wiki/Setup-Guide) include `Ctrl+Alt+Shift+S` for statistics and `Ctrl+Alt+Shift+Z` to release or capture the mouse and keyboard. `Ctrl+Alt+Shift+Q` ends the stream and leaves the host application running.

If Super does not reach the Mac as Command, try **right Alt** (right Option) first. The [macOS notes for this Sunshine build](https://docs.lizardbyte.dev/projects/sunshine/v2026.914.233613/md_docs_2getting__started.html) document a right Option to Command mapping. Moonlight also has **Capture system keyboard shortcuts**. Check the mapping with your keyboard layout and Wayland desktop. I have not tested these shortcuts on this setup.

## 4. Confirm that the stream uses the bridge

A successful `ping` does not prove this. My ping was 1 ms while the video was going over Wi-Fi.

Check Moonlight's destination against the Mac's bridge address. Compare the RX byte count before streaming, during motion and after disconnecting. The [interface counter](https://docs.kernel.org/networking/statistics.html) includes all received traffic, so pause unrelated transfers during this check.

```bash
ip -s link show thunderbolt0
```

Moonlight's log can show the destination and end-of-session statistics. Quit Moonlight, then start a fresh session with the command below. It prints the path to a new private log. Check it for device names and addresses before sharing any excerpts.

```bash
log=$(mktemp "${TMPDIR:-/tmp}/moonlight.log.XXXXXXXX") && {
  printf 'Moonlight log  %s\n' "$log"
  flatpak run com.moonlight_stream.Moonlight > "$log" 2>&1
}
```

## Troubleshooting

### The stream silently uses Wi-Fi

Moonlight's automatic discovery (mDNS) replaced `10.0.0.1` with the Mac's Wi-Fi address two seconds after launch. Turn off discovery and add the host manually. Setting `bind_address` on the Mac also stops Sunshine from listening on Wi-Fi.

### Mouse moves, but clicks do nothing

Sunshine was started from a shell, so macOS applied the Accessibility permission to the shell instead. Quit it and use `open -a /Applications/Sunshine.app`.

### `thunderbolt0` does not exist

This is normal when the cable is unplugged or the other machine is off. Reconnect, then run `nmcli connection up thunderbolt0` if it does not come up by itself.

### The Sunshine web UI does not open

With `bind_address` set, use `https://10.0.0.1:47990`. The address must exist on the Mac when Sunshine starts, so check the bridge and restart Sunshine. The log is `~/.config/sunshine/sunshine.log`.

### Low frame rate on a still screen

In these tests the stream sent fewer frames when nothing moved. Try continuous motion on the host before judging the frame rate, for example by playing a local video.

### Log messages that were harmless here

- `Encoder did not produce IDR frame when requested`, once at the start
- `setpriority() failed`, from the Flatpak sandbox
- gamepad warnings on the Mac

## What to verify on your hardware

The examples need a working Thunderbolt network link, Mac and client. Check the interface name, route and MTU on your machines, then verify pairing, screen and audio capture, keyboard and mouse input, and reconnection after sleep. Only a live stream can confirm the path, codec, frame rate and latency for your setup.

| | Wi-Fi | Thunderbolt bridge |
| --- | --- | --- |
| Average network latency | 7 ms | 1 ms |
| Frames dropped due to network jitter | 1.49% | 0.17% |

These come from one session of about 20 seconds on each link.

In the bridge sample, decoding, queuing and rendering on the client totalled 3.73 ms at 2560x1600. I then tried higher frame rates with a 120 Hz virtual display on the Mac. With constant motion, this M1 delivered about 67 FPS at 2880x1620 and about 90 FPS at two lower resolutions. The tests did not isolate the bottleneck. Lower resolutions felt more responsive, but text was too blurry for me, so I stayed at 2560x1600 and 60 FPS.

I have not measured end-to-end latency. See [the experiments](docs/experiments.md) for all runs and their limits.

## Contributing

Results from other hosts, clients and cables are welcome. Please include the hardware, OS, software versions, resolution, and whether the screen was moving.

## License

© 2026 [dingzy53](https://github.com/dingzy53), [CC BY 4.0](LICENSE)
