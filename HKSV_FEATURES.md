# Homebridge Ring Fork with HKSV Support

This repository is a custom fork of [`dgreif/ring`](https://github.com/dgreif/ring) with additional **HomeKit Secure Video (HKSV)** support for Ring cameras and doorbells.

> Base upstream project: `dgreif/ring`

## What this fork adds

The `feat/hksv-ring-doorbells` branch introduces HKSV-focused changes in `packages/homebridge-ring`:

- HKSV recording delegate support in camera handling
- Motion and doorbell events wired to HKSV recording triggers
- HKSV recording stream generation with fragmented MP4 output
- Configurable HKSV behavior (prebuffer, fragment length, motion timeout, audio inclusion)
- Homebridge config schema updates for HKSV options in UI
- Protection against HKSV HomeKit services being pruned

## HKSV configuration options

New Homebridge platform config options:

- `enableHksv` (boolean): Enable HKSV support
- `hksvPrebufferLength` (number, ms): Prebuffer duration before events
- `hksvFragmentLength` (number, ms): Fragmented MP4 segment duration
- `hksvMotionTimeoutSeconds` (number): Continue recording after event
- `hksvIncludeAudio` (boolean): Include audio in HKSV recording

## Installation instructions

### Option A: Build and package from source (recommended)

```bash
git clone https://github.com/Aris8804/ring.git
cd ring
git checkout feat/hksv-ring-doorbells
npm install
./scripts/package-homebridge-ring.sh
```

Then install the generated tarball (from `dist/homebridge-ring-package/`) on your Homebridge host:

```bash
sudo npm install -g /path/to/homebridge-ring-<version>.tgz
sudo systemctl restart homebridge
```

### Option B: Install from git branch

If you prefer git-based installation, use this branch directly in your Homebridge environment (where supported):

```bash
npm install -g github:Aris8804/ring#feat/hksv-ring-doorbells
```

## Example Homebridge configuration

```json
{
  "platform": "Ring",
  "refreshToken": "<your-ring-refresh-token>",
  "enableHksv": true,
  "hksvPrebufferLength": 4000,
  "hksvFragmentLength": 4000,
  "hksvMotionTimeoutSeconds": 12,
  "hksvIncludeAudio": true
}
```

## Differences from original repository

Compared with upstream `dgreif/ring`, this fork branch includes:

- HKSV recording path and stream handling in camera source logic
- Event bridge for motion/doorbell to HKSV recording events
- New HKSV configuration fields in TypeScript config + JSON schema
- HKSV-related HomeKit service lifecycle handling updates
- Supporting docs/scripts for packaging and deployment with HKSV

## Keeping this fork up to date

Use an `upstream` remote pointed at `dgreif/ring`, and keep your fork branch rebased/merged regularly:

```bash
git fetch upstream
git checkout main
git merge upstream/main
git push myfork main
```

For feature branch maintenance:

```bash
git checkout feat/hksv-ring-doorbells
git rebase main
git push myfork feat/hksv-ring-doorbells
```
