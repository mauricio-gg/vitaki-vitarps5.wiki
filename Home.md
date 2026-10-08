# VitaRPS5

VitaRPS5 is PS5 Remote Play for the PS Vita, a fork of Vitaki (itself built on Chiaki). It streams your PS5 (or PS4) to the Vita over your home network, or over the internet with a PSN login. This wiki holds the how-to pages: building, configuring, collecting logs and getting the best from your Wi-Fi.

## How-to pages

- [Build and deploy](Build-and-deploy)
- [Configuration](Configuration)
- [Logging](Logging)
- [Crash dumps](Crash-dumps)
- [Wi-Fi tips](Wi-Fi-tips)
- [A-B stability testing](A-B-stability-testing)

## How it works

The design documents live in the repository, next to the code:

- [Design docs index](https://github.com/mauricio-gg/vitaki-vitarps5/blob/main/docs/design/README.md)
- [Architecture](https://github.com/mauricio-gg/vitaki-vitarps5/blob/main/docs/design/architecture.md)
- [Streaming](https://github.com/mauricio-gg/vitaki-vitarps5/blob/main/docs/design/streaming.md)
- [PSN and internet play](https://github.com/mauricio-gg/vitaki-vitarps5/blob/main/docs/design/psn.md)

## Discussions

Questions, findings and ideas: [GitHub Discussions](https://github.com/mauricio-gg/vitaki-vitarps5/discussions)

- [Tried and reverted: lessons from reverted work (dead-stream watchdog, PR #196)](https://github.com/mauricio-gg/vitaki-vitarps5/discussions/285)
- [The ~1s IDR-wait freeze (#251): findings and what fixed it](https://github.com/mauricio-gg/vitaki-vitarps5/discussions/286)
- [Why FPS drops: P-frame reference collapse](https://github.com/mauricio-gg/vitaki-vitarps5/discussions/287)
- [Motion macroblocking: cause and fixes](https://github.com/mauricio-gg/vitaki-vitarps5/discussions/288)
- [Socket buffer tuning and the 9.5 fps deficit](https://github.com/mauricio-gg/vitaki-vitarps5/discussions/289)
- [Remote Play smoothness: ranked userland-only ideas](https://github.com/mauricio-gg/vitaki-vitarps5/discussions/290)

## Issues

Bugs and planned work are tracked only in [GitHub Issues](https://github.com/mauricio-gg/vitaki-vitarps5/issues).
