---
title: Check a Mac Before Buying
date: 2026-12-31
description: >-
  Two scripts that check a new or used Mac right in the shop: configuration,
  battery, serial numbers, Activation Lock, MDM, display, keyboard, and ports.
taxonomies:
  tags:
    - bash
    - macos
  categories:
    - macOS
extra:
  author: Alimektor
---


Two scripts help to check a new or used Mac before you pay for it. They use only the stock macOS tools, install nothing, and change no settings.

Finish the macOS setup, connect to Wi-Fi, open Terminal, and run a command from this page.

> Important: do not sign in to your Apple Account before the check. Otherwise, Activation Lock can be on because of you. If Setup Assistant shows someone else's Activation Lock or the "Remote Management" screen, do not buy this Mac.

## Full Check ##

```bash
curl -fsSL {{ base_url() }}/macbook-check | bash
```

The script checks by itself:

- Model, chip, memory, SSD size, and S.M.A.R.T. status.
- Activation Lock and MDM.
- Battery condition, capacity, and cycles.
- Wi-Fi, internet, and Bluetooth.

Then it asks you about the box, case, display, speakers, keyboard, camera, ports, and receipt. It opens a test page for the display, sound, and keyboard. Answer `y` (fine), `n` (problem), or `s` (skip).

Run only the automatic checks, without questions:

```bash
curl -fsSL {{ base_url() }}/macbook-check | bash -s -- --auto
```

### Compare with the Order ###

Set the expected configuration, and the script reports every difference. All variables are optional:

```bash
curl -fsSL {{ base_url() }}/macbook-check |
  PART=MHFC4 CHIP="A18 Pro" CPU=6 GPU=5 RAM=8 SSD=512 MAX_CYCLES=10 bash
```

- `PART` — the beginning of the part number.
- `CHIP` — the chip name.
- `CPU` and `GPU` — the number of cores.
- `RAM` and `SSD` — the size in GB (`1000` for 1 TB).
- `MAX_CYCLES` — the maximum number of battery cycles.
- `MIN_CAPACITY` — the minimum battery capacity in percent.

## Serial Numbers and MDM ##

```bash
curl -fsSL {{ base_url() }}/macbook-serial | bash
```

The script shows the serial numbers of the Mac, logic board, SSD, battery, display, camera, and charger. It also looks for traces of MDM: enrollment, profiles, management agents, and Apple servers blocked in `/etc/hosts`.

Compare the Mac with the serial number on the box:

```bash
curl -fsSL {{ base_url() }}/macbook-serial | bash -s -- SERIAL
```

Check the warranty by hand on the [Apple coverage page](https://checkcoverage.apple.com).

> Important: do not publish the output, it contains serial numbers.

## Why Does It Ask for a Password? ##

A Mac can belong to an organization and not be enrolled in MDM yet. Only Apple's servers know that, and macOS allows this request only with `sudo`:

```bash
sudo profiles show -type enrollment
```

Press `Ctrl+D` to skip it.

## Results ##

- `OK` — the check is passed.
- `WARN` — look at it by hand.
- `SKIP` — the check does not run in this mode.
- `FAIL` — do not pay until it is explained.

## Source Code ##

Read a script before you run it with `curl | bash`.

### macbook-check ###

{{ source(path="static/macbook-check") }}

### macbook-serial ###

{{ source(path="static/macbook-serial") }}
