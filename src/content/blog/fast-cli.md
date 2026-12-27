---
title: Running fast.com speed tests from a terminal
date: 2026-12-26
description: I rewrote the fast.com speed test in Go, for machines that don't have a browser. This covers how it decides on the number of connections and when to stop.
tags: [go, networking, cli]
---

[fast.com](https://fast.com) tests a connection by downloading from Netflix's own servers. However, it needs a browser, which most servers don't have, so I wrote [fast-cli](https://github.com/justinswe/fast-cli) to run the same measurement from a terminal:

```sh
curl -fsSL https://speedtest.ju2tin.dev | bash
```

There's nothing else to install, just a single Go binary which supports ~10 Gigabit speeds. The script picks the release for Linux or macOS on amd64 or arm64, verifies it against that release's SHA-256 sums, and runs it. To run it once without leaving anything behind:

```sh
curl -fsSL https://speedtest.ju2tin.dev | bash -s -- --no-install
```

I kept the measurement to the same logic as the fast.com web app, using the same constants.

## Servers and connections

The web app keeps an API token in its JavaScript bundle, so `fast` loads the page, finds the bundle, and pulls the token out of it. If that doesn't work there's a built-in token to fall back on. After that it asks the fast.com API for five servers to test against.

A single connection often can't fill a fast link, but opening eight on a slow one just has them competing with each other. So the test starts with one and adds more as the speed goes up:

| Measured speed | Connections |
| --- | --- |
| At the start | 1 |
| Over 0.5 Mbps | 3 |
| Over 10 Mbps | 5 |
| Over 50 Mbps | 8 |

The number of connections never goes back down during a measurement.

## When it stops

Every 150 ms, the data received on all of the connections gets merged into one sample. If two connections were busy at the same time then that time is only counted once, otherwise the overlap would inflate the elapsed time.

While the speed is still climbing, the number shown is the speed over the last five samples. After the first drop it switches to the average from the peak onward, which settles down as more data comes in.

Each transfer is done once at least 7 seconds have passed, the last six readings are within 2% of the current one, and the speed isn't rising anymore. On a connection that never settles it stops at 30 seconds.

## Latency

Latency on an idle line doesn't say much about how a video call will hold up during a large download, so `fast` measures it idle and under load. Loaded latency comes from pings sent during the transfer, and unloaded latency from pings on the quiet line after the download.

`--upload` measures the upload speed as well, and reports the loaded latency for each direction.

## Using it in scripts

`--json` prints a single object with the raw speeds, latencies, client details, and the servers that the API offered:

```sh
fast --json | jq .download_mbps
```

A failed test exits with code 1 and a usage error exits with code 2.
