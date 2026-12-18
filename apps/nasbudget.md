# NASbudget

**Your household budget, on your own NAS.**

| | |
|---|---|
| Status | Available now |
| Platform | Home NAS running ZimaOS or CasaOS (amd64 and arm64); use it from any phone or computer at home |
| Price | Free and open source (MIT) |
| Get it | [Download nasbudget-1.0.0.zip](https://github.com/dylankellner/Claude/releases/download/nasbudget-v1.0.0/nasbudget-1.0.0.zip) · [Release notes and checksum](https://github.com/dylankellner/Claude/releases/tag/nasbudget-v1.0.0) |

A household budget that lives on your NAS instead of someone else's cloud. Put in your pay, bills, savings goals, home loan and super, and NASbudget shows what's left over each week, fortnight, month or year, and where you're heading. Everyone in the house opens the same budget on their phone, and a change on one phone appears on the others within seconds.

> Take-home pay is worked out with Australian tax rates. Elsewhere, enter take-home pay from your payslip and the rest works the same. It's a planning tool, not financial advice.

## Features

- **Home:** what's left over after spending, the loan and savings, and how a pay rise changes it
- **Pay:** take-home from salary or salary from take-home (Australian 2026–27 rates, Medicare levy, low income tax offset), voluntary super and future pay rises
- **Spending:** bills grouped by the account they come out of, with providers, and the Friday transfer each account needs
- **Savings:** short-term goals, long-term goals and a safety net, with projections
- **Loan:** payoff date, interest still to pay, an extra-repayments slider and offset events
- **Super:** projected to retirement, with the before-tax contribution cap
- Week, fortnight, month and year views of every figure
- Live sync between every phone and computer, and add-to-home-screen like an app
- Daily backups kept for 30 days, plus Download backup
- A made-up example household to try it with
- No account, no subscription, no cloud. Your figures never leave your NAS

## Install

On a computer at home, open Terminal (Mac) or PowerShell (Windows), sign in to your NAS, and run:

```
ssh your-user@your-nas-address
curl -fLO https://github.com/dylankellner/Claude/releases/download/nasbudget-v1.0.0/nasbudget-1.0.0.zip
unzip nasbudget-1.0.0.zip
cd nasbudget-1.0.0
sudo bash install.sh
```

Open the address it prints, enter the setup code it shows, and choose a passcode for the household. The zip includes a step-by-step **TUTORIAL.md**, the README (backups, updating, removing, using it away from home) and SECURITY.md.

## Screenshots

<img src="../screenshots/nasbudget/01-home.jpg" width="240" alt="Home">
<img src="../screenshots/nasbudget/02-pay.jpg" width="240" alt="Pay">
<img src="../screenshots/nasbudget/03-spending.jpg" width="240" alt="Spending">
<img src="../screenshots/nasbudget/04-savings.jpg" width="240" alt="Savings">
<img src="../screenshots/nasbudget/05-loan.jpg" width="240" alt="Home loan">
<img src="../screenshots/nasbudget/06-super.jpg" width="240" alt="Super">
<img src="../screenshots/nasbudget/07-setup.jpg" width="240" alt="First-run setup">

<img src="../screenshots/nasbudget/08-desktop.jpg" width="820" alt="NASbudget on a computer">

Screenshots use a made-up household.

## Advertising kit

**Tagline:** Your household budget, on your own NAS.

**Short description:** A free, self-hosted budget for couples and families. Pay, bills, savings, home loan and super in one place, synced live between your phones, and stored only on your NAS.

**Who it's for:** Couples and families who want one shared budget without handing their finances to a cloud app, especially Australians with a home loan and super.

**Social posts:**

1. Our budget lives on our NAS now. Both phones, live sync, no subscription, no cloud.
2. Slide the extra-repayments bar and watch the loan payoff date move. Free and self-hosted.
3. It works out how much to move into each account every Friday so the bills are always covered.

**Hashtags:** #budget #personalfinance #selfhosted #homelab #zimaos #opensource

[Back to all apps](../README.md)
