# HopeWrt 6.18 — JDCloud RE-CP-03

This branch adds a separate ImmortalWrt 6.18 build workflow to StayWrt. The existing workflow and default branch are left untouched.

## Run
1. Open Actions → **Build HopeWrt 6.18 — RE-CP-03**.
2. Choose `master` as source_ref for the first run and 2 build jobs.
3. Start the workflow and inspect the complete build log.
4. Download the artifact and verify its checksum and manifest.

## Important
- This is a source/build workflow, not a prebuilt image.
- It uses ImmortalWrt master and checks the MediaTek kernel version at build time. Upstream master is moving; each run records the exact commit.
- It only uploads the normal RE-CP-03 SquashFS sysupgrade ITB. It does not flash the router.
- Never flash GPT, Preloader, FIP, or U-Boot artifacts as part of a routine upgrade.
- A successful compile is not hardware validation. Confirm boot, LAN/WAN, both Wi-Fi bands, WED, reboot persistence, and Honk operation before daily use.
- Honk is not bundled; it remains independently installed.
- DDNSTO packages are imported from LinkEase repositories. The workflow fails if either package is absent.
