# Local ARPANET Session Report

**Date:** December 4, 2026  
**Project:** `arpanet-zoo`  
**Result:** The default local network was built, started, tested, opened in the integrated browser, and then gracefully shut down. The web control room remains available.

## Summary

The repository's default `single` profile was brought up locally using the project's `arpa` command. Required emulators and host tools were built, release disk images were downloaded and verified, and the active hosts and IMP routers were started. The browser control room was opened at [http://localhost:18000/](http://localhost:18000/).

The web-interface smoke test passed all 11 applicable checks. The broader network test passed 27 of 28 checks; the only failure was the status check reporting BBN-TENEX and SRI-AI as `net off`. Their tested TELNET paths, along with the other tested network services, worked. The network was subsequently shut down cleanly. The control room is still serving its page and status API.

## Initial state and local setup

- The selected profile was `single`, the default profile, described by `network.json`.
- The runtime path was `/var/tmp/arpanet-zoo` (`ARPA_RUN` in the Dev Container configuration).
- No simulators, guest disks, IMP processes, or network hosts were installed or running initially.
- The workspace already contained an untracked `.devcontainer/` directory. It was left untouched.
- The Dev Container configuration already listed port `18000` for forwarding. The existing configuration is in [.devcontainer/devcontainer.json](../.devcontainer/devcontainer.json), and its package setup is in [.devcontainer/Dockerfile](../.devcontainer/Dockerfile).
- No application source files or network configuration files were changed during setup.

## Build and image installation

Ran:

```sh
./arpa build
```

The build completed successfully. It fetched and built the required simulator and host-tool sources, including the SIMH variants, TENEX sources, Linux NCP tools, ELF tools, and DPS8M for Multics. It also generated the runtime configuration and host tables under `/var/tmp/arpanet-zoo`.

Then ran:

```sh
./arpa images fetch
```

The command fetched the images available for the default profile from the `images-2026-12-04` release and verified their sizes and SHA-256 hashes before installation. It installed the BBN-TENEX, SRI-AI, UTAH-20, ELF, MIT-MULTICS, MIT-DMS, MIT-AI, and MIT-ML images. LINUX uses the local host and built NCP tools rather than a guest disk. MIT-MULTICS completed its first-boot setup.

## Network started

Ran:

```sh
./arpa up all
```

The command started the eight active IMPs, their seven active links, and these nine active hosts:

| Host | Address | System |
|---|---:|---|
| BBN-TENEX | 361 | TENEX |
| SRI-AI | 102 | TENEX |
| UTAH-20 | 304 | TOPS-20 |
| ELF | 161 | ELF |
| LINUX | 261 | Linux NCP host |
| MIT-MULTICS | 6 | Multics |
| MIT-DMS | 106 | ITS |
| MIT-AI | 206 | ITS |
| MIT-ML | 306 | ITS |

Other entries in the profile were configured as planned or offline and were not started.

## Web control room

Started the control room with:

```sh
./arpa web --port 18000
```

It uses the default loopback bind, so it listens locally rather than exposing the unauthenticated console controls on an external interface. The page was opened in the integrated browser at [http://localhost:18000/](http://localhost:18000/). The page title was `ARPANET · arpa web`, and both the main page and `/api/status` returned successfully.

The web smoke test was:

```sh
./arpa test --web --url http://127.0.0.1:18000/ --node elf --no-browser
```

**Result:** 11 passed, 0 failed, 1 skipped. The skip was the browser automation check, explicitly disabled by `--no-browser`. The passing checks exercised the page and API, request-token protections, status, node up/down controls, terminal/session behavior, logs, commands, profiles, and FTP.

## Network test results and finding

Ran the full project network test:

```sh
./arpa test
```

**Result:** 27/28 passed in 769 seconds. The one failure was:

```text
FAIL status (BBN-TENEX net off, SRI-AI net off)
```

The status checker looks for `NETWORK ON, IMP ON` in each TENEX operator log. At the time of the test, it had not observed that line for BBN-TENEX or SRI-AI, so it reported their network state as off. A targeted `./arpa test status` reproduced this same status-only failure.

The other connectivity checks passed, including Linux-to-host and host-to-host TELNET, ITS TELNET, Multics access, ELF echo, FTP, mail, and the dummy-cage check. In particular, tested TELNET and FTP paths succeeded despite the two TENEX status indicators. Thus the remaining finding is a mismatch in the reported TENEX network-state evidence, not a failure of the tested traffic paths.

## Shutdown and final state

Ran:

```sh
./arpa down all
```

The project shut down the hosts gracefully, then stopped the IMPs. A follow-up `./arpa status` confirmed that all active hosts, IMPs, and active links were down. Planned and offline entries remained unchanged.

The web control room was intentionally left running so it can still display status and be used to bring the network back up. After shutdown, its page continued to return HTTP 200 at [http://localhost:18000/](http://localhost:18000/).

To start the default profile again:

```sh
./arpa up all
```

The setup and command reference is in [README.md](../README.md); the control-room behavior and safety notes are in [doc/web.md](../doc/web.md).
