# Wi-Fi tips

Practical steps that tend to make streaming to a Vita smoother. None of the effects below have been measured by this project; they are the usual advice for old 2.4 GHz devices, so try them one at a time and see whether your picture improves.

## What the Vita can do

- It connects over 802.11b/g/n on **2.4 GHz only**. It cannot join a 5 GHz network.
- Because of that, anything that crowds the 2.4 GHz band (neighbours' networks, microwaves, Bluetooth, cordless phones) can hurt the stream.

## On the Vita

1. **Turn off Wi-Fi power saving.** Settings, then Power Save Settings, then switch off "Use Wi-Fi in Power Save Mode". Power saving lets the Wi-Fi chip sleep between packets, which can add delay. Try this first.
2. **Pick a quiet channel.** In Settings, Network, your connection, Advanced Settings, set the channel by hand if auto picks a busy one. Channels 1, 6 and 11 do not overlap on 2.4 GHz. A Wi-Fi analyser app on a phone shows which channel is least crowded.

## On the router

1. **Use WPA2 with AES (CCMP) only.** Turn off TKIP and mixed WPA/WPA2 modes.
2. **Keep other devices off 2.4 GHz.** Move phones, laptops and tablets to 5 GHz so the Vita competes with fewer of them.
3. **Use QoS if your router has it.** Give the Vita's MAC address (Settings, System, System Information) or "gaming/streaming" traffic priority.
4. **Reduce interference.** Sit closer to the router, with fewer walls between, and place the router higher and out of the corner.

## On the console

- **Connect the PS5 to the router with an Ethernet cable if you can.** The stream then crosses only one Wi-Fi link (router to Vita) instead of two. If you do one thing for the console side, make it this one.
- Otherwise use 5 GHz Wi-Fi for the PS5.

## If it still stutters

- Move within a few metres of the router and check whether it improves; if it does, the problem is signal or interference, not the app.
- Restart the router and update its firmware.
- Try a lower setting in the app: `latency_mode` (see [Configuration](Configuration)) picks a lower target bitrate, which asks less of a weak link.
- A Wi-Fi extender or powerline adapter placed near where you play can help.
- Still bad? Record a testing build log (see [Logging](Logging) and [A-B stability testing](A-B-stability-testing)) and ask in Discussions.

## A note on numbers

This page does not promise any millisecond improvement. The in-app latency readout is not a trustworthy measure of your connection (it was built from a one-time handshake round trip and a control-message timing average, not a live round trip), so do not use it to judge these changes. Judge by how the picture and controls feel.
