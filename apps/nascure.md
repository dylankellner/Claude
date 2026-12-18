# NAScure

**Home network security that runs on your NAS.**

| | |
|---|---|
| Status | Available now |
| Platform | Home NAS running ZimaOS or CasaOS (amd64 and arm64) |
| Price | Free and open source (MIT) |
| Get it | [Download nascure-1.0.0.zip](https://github.com/dylankellner/Claude/releases/download/nascure-v1.0.0/nascure-1.0.0.zip) · [Release notes and checksum](https://github.com/dylankellner/Claude/releases/tag/nascure-v1.0.0) |

NAScure keeps watch over your home network from your NAS. It finds every device that joins, checks each one for weak spots, watches for leaked family passwords and for attacks on the companies you use, looks for signs of intrusion, and sends alerts to your phone. **Simple** mode says what to do next in plain words, for people without an IT background. **Expert** mode shows every port, software version and known flaw.

> NAScure only looks: scans are read-only, and it never tries passwords or attacks anything. No tool can prove a network is clean. Treat its intrusion estimate as a guide, not a measurement.

## Features

- **Devices:** finds every device every few minutes, works out what it is, and flags newcomers
- **Risks:** checks each device's open services (Telnet, Android debugging, open cameras, unencrypted sign-in pages and more) and matches software against known flaws (NVD), flaws being exploited now (CISA KEV) and exploit likelihood (EPSS)
- **Family:** where each person's email addresses appear in data breaches, what leaked and what to do, plus a password checker that never sends the password anywhere
- **Threats:** watches the banks, telcos, energy companies and others you use for breaches, ransomware, scams using their name and outages
- **Intrusion watch:** decoy tripwire services on the NAS, plus traffic insight from Pi-hole. Using AI apps like ChatGPT, Claude or Gemini is normal and never counts against you; AI agents probing your network do
- **Router:** reads TP-Link Deco and Archer, Netgear and Orbi, ASUS, UniFi, MikroTik, FRITZ!Box, Google/Nest Wifi and OpenWrt
- **Sign-ins:** every SSH, admin and app sign-in to the NAS, and where it came from
- **One-tap fixes** for the NAS itself: update ZimaOS, lock SSH down to keys only, switch a risky service off. Each can be undone
- **Phone alerts** via ntfy, Discord, Slack, Telegram or any webhook, with quiet hours and a weekly check-up
- A score that explains itself, a printable report, exports, and searchable logs where anything can be dismissed with Undo
- No account, no cloud, no tracking. Passwords and the family list are encrypted on the NAS

## Install

On a computer at home, open Terminal (Mac) or PowerShell (Windows), sign in to your NAS, and run:

```
ssh your-user@your-nas-address
curl -fLO https://github.com/dylankellner/Claude/releases/download/nascure-v1.0.0/nascure-1.0.0.zip
unzip nascure-1.0.0.zip
cd nascure-1.0.0
sudo bash install.sh
```

Open the address it prints, enter the setup code it shows, and choose a passcode. The zip includes a step-by-step **TUTORIAL.md**, the README (options, updating, removing, privacy) and SECURITY.md.

## Screenshots

<img src="../screenshots/nascure/01-overview.jpg" width="240" alt="Overview">
<img src="../screenshots/nascure/02-devices.jpg" width="240" alt="Devices">
<img src="../screenshots/nascure/04-device.jpg" width="240" alt="A device and its risks">
<img src="../screenshots/nascure/05-family.jpg" width="240" alt="Family breaches">
<img src="../screenshots/nascure/06-threats.jpg" width="240" alt="Threats to companies you use">
<img src="../screenshots/nascure/07-network.jpg" width="240" alt="Intrusion watch">
<img src="../screenshots/nascure/08-logs.jpg" width="240" alt="Logs">
<img src="../screenshots/nascure/09-score.jpg" width="240" alt="Why the score">
<img src="../screenshots/nascure/10-setup.jpg" width="240" alt="First-run setup">

<img src="../screenshots/nascure/11-desktop-expert.jpg" width="820" alt="Expert mode on a computer">

Screenshots use a made-up household and network.

## Advertising kit

**Tagline:** Home network security that runs on your NAS.

**Short description:** A free, self-hosted security watch for your home network. Finds every device, checks them for weak spots, watches for leaked family passwords and attacks on the companies you use, and alerts your phone.

**Who it's for:** Households with a ZimaOS or CasaOS NAS who worry about cyber security but aren't IT people, and the IT person in the family who wants the full detail.

**Social posts:**

1. My NAS now tells me when a new device joins the Wi-Fi, and whether the back door camera is streaming to anyone who asks. Free and self-hosted.
2. One screen: every device at home, what's risky on it, and exactly how to fix it. Read-only, no cloud, no account.
3. It flags AI agents probing your network, but never counts using ChatGPT or Claude against you.

**Hashtags:** #cybersecurity #homelab #selfhosted #zimaos #casaos #opensource

[Back to all apps](../README.md)
