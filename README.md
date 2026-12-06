![seehearsay-protocol](figures/banner.png)

[![Licence: MIT](https://img.shields.io/badge/licence-MIT-blue.svg)](LICENSE)
[![Release](https://img.shields.io/github/v/tag/stepan-zhikh/shs-protocol?label=release)](https://github.com/stepan-zhikh/shs-protocol/tags)
[![One HTML file](https://img.shields.io/badge/one%20file-shs.html-blue.svg)](shs.html)
[![Dependencies: none](https://img.shields.io/badge/dependencies-none-brightgreen.svg)](#use)
[![Runs offline](https://img.shields.io/badge/runs-offline-blue.svg)](#use)
[![Rig: 212 KB/s](https://img.shields.io/badge/rig-212%20KB%2Fs-blue.svg)](#how-it-works)

shs sends a file from one device to another with a screen and a camera. There is no network, no pairing and nothing to install. It is one HTML file that runs offline in a web browser, and the receiver talks back by sound or by showing frames on its own screen.

On the test rig (a 27-inch 2560 x 1440 monitor read by a 1080p USB webcam, a random 10 MB file), the design the receiver picked carried 212 KB/s.

## How it works

- **Fountain code.** The file is gzipped and cut into blocks. The sender sends every block once, then an endless stream of repair packets, each the XOR of a few blocks. Slightly more packets than blocks rebuild the file, whichever ones arrive. Repair packets grow as the receiver reports fewer blocks missing.
- **Reed-Solomon and CRC-32.** Each packet is one 255 byte codeword that repairs misread bytes. A CRC-32 catches a wrong repair, and a SHA-256 checks the whole file.
- **Frames that describe themselves.** Every frame carries finders for the geometry, colour references for the light and a header with its settings, so the receiver can start reading at any frame.
- **Stripes.** Codewords run row by row, so a band of rows caught mid-change or a covered part of the screen only costs the codewords there.
- **FIND and VIEW.** The sender shows black and white finder frames until the receiver says which part of the screen its camera sees. Data then fills exactly that part.
- **The ladder.** After VIEW the sender plays a ladder of designs by itself, 4 s each by default (Seconds per rung on the Receive page), from one large black-and-white code across the view up to small colour cells, and every rung carries the file. The receiver measures each rung on the frames it reads and, after one round, asks for the fastest, or for the one that asks least of the camera among those within 10 % of it. The receiver's search level picks the ladder: Fast's has 9 rungs up to 8 colours, Full's 32 rungs up to 32 colours; Manual uses typed values and no ladder at the start. More colours, up to 512, only in Manual or by pinning the colours on the Receive page.
- **No dead ends.** Every wait either has a deadline that leads somewhere new or keeps the file moving: a lost view, or with live tuning on a design that reads nothing, brings the finder frames and then the ladder back (Manual's own design after a lost view), and a file that cannot be read or kept stops with the reason on both screens.
- **Live tuning.** Once the ladder has picked a design, the receiver tries the frame rate one small step faster (x1.125), keeps each step that brings more than 5 % more, and stops at the first that does not. Cells and colours stay as the ladder picked them. A knocked camera brings the finder frames and then the ladder back.
- **Header fallback.** When a frame's header can't be read, the receiver reads the frame with the previous frame's header.
- **Decoder limit.** The receiver reads frames one at a time and keeps none of them, so it needs little memory. It times its own decoding, and live tuning never asks for frames faster than it can read them; the ladder's rungs keep their own rates, at most 30 frames/s. The speed is capped by the slowest of the screen, the camera and the receiving computer.

## Small and large files

Files up to 512 MiB go as one fountain code, held in memory on both sides.

Larger files go in 32 MiB segments, each with its own fountain code and SHA-256. The sender reads one segment at a time from disk, and the receiver writes each finished segment straight to disk, so memory stays at a few segments whatever the file size. Each packet carries a 2 byte segment number, which allows files up to 2 TiB.

## Use

Open shs.html in a web browser on both devices. Choose Send on one and Receive on the other, pick the devices and how replies travel, then press Start on both. Each device then counts down 5 s on a white page with a black border, and one with a camera shows its camera picture there, so both can be aimed until each sees the other's whole border. The receiver offers the file for saving once its SHA-256 matches.

## Licence

MIT, see LICENSE.
