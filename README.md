# chat_netzwerk_maxmsp

A small and practical Max/MSP chat module for laptop-ensemble performances.

The patch was developed around 2023–2024 by Dmitrii Shchukin, Lukas Döhler and Sascha Etezazi for the NetSound Collective LaptopEnsemble. It grew out of a very simple need: several performers are on the same stage, each with a laptop, and everyone needs a direct local text channel that does not depend on the internet behaving itself.

The current version is prepared for four computers, but the same structure can be extended to more participants. The laptops connect through Ethernet adapters on the same local network and exchange messages over UDP. Incoming and outgoing messages are collected in a shared chat-style log with timestamps, while a row of quick-reaction buttons makes it possible to send simple signals without typing during a performance.

## Getting started

1. Connect all computers to the same Ethernet network.
2. Give every computer its own local IP address.
3. Update the four `udpsend` IP addresses inside the `Network_Engine` subpatch for your setup.
4. Keep the computers on the same UDP port. The included version uses port `6000`.
5. Open the patch on every computer.
6. On macOS, Command-click the black input field to type and press Option + Return to send.
7. Test the complete network before the performance, preferably before an audience has arrived to witness the troubleshooting ritual.

The IP addresses included in the patch come from the original ensemble setup and will usually need to be changed.

## How it works

Each computer listens for incoming messages with `udpreceive 6000` and sends its local messages to the configured peers through four `udpsend` objects. The patch adds the sender name and a local timestamp, stores the conversation in a `coll`, and displays it in a `jit.cellblock`.

The sender name is currently configured as `Dmitrii` inside the network engine. Change the relevant `prepend` object on each computer so that every performer has a distinct name.

## Network notes

The patch uses UDP because it is simple and lightweight for a closed local network. UDP does not guarantee delivery or ordering, so an unstable adapter, cable or network configuration can still lose a message. For performance use, a wired Ethernet connection is strongly recommended.

The module is intended for local coordination and artistic interaction. It does not require internet access and is not designed as a secure general-purpose messenger, because apparently even a Max patch deserves sensible boundaries.

## Companion network patch

A related Max/MSP module exchanges audio and Max/Jitter message data between the same group of computers:

[netzwerk-patch_maxmsp](https://github.com/dschkn/netzwerk-patch_maxmsp)

## Credits and use

Initial idea: Dmitrii Shchukin.

Developed together with Lukas Döhler, Sascha Etezazi and the NetSound Collective LaptopEnsemble.

The patch is shared freely for artistic and educational use. Feel free to use it, adapt it and perform with it. Attribution is appreciated, and comments, fixes and practical improvements are very welcome.
