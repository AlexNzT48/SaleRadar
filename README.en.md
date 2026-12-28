<p align="center"><a href="./README.md">Русский</a> · English</p>

<p align="center"><img src="./hero-en.png" width="100%" alt="SaleRadar for Windows 10 and 11 x64. Steam deals and game price tracking."></p>

<p align="center"><a href="https://github.com/AlexNzT48/SaleRadar/releases/latest"><img alt="Release" src="https://img.shields.io/github/v/release/AlexNzT48/SaleRadar?rev=5120&amp;style=flat-square&amp;labelColor=162337&amp;color=56f4c7&amp;label=Release"></a> <a href="https://github.com/AlexNzT48/SaleRadar/releases"><img alt="File downloads" src="https://img.shields.io/github/downloads/AlexNzT48/SaleRadar/total?style=flat-square&amp;labelColor=162337&amp;color=86ccff&amp;label=File%20downloads"></a> <a href="https://github.com/AlexNzT48/SaleRadar"><img alt="Star on GitHub" src="https://img.shields.io/github/stars/AlexNzT48/SaleRadar?style=flat-square&amp;labelColor=162337&amp;color=ffda82&amp;label=%E2%98%85%20Star%20on%20GitHub"></a> </p>

<p align="center"><a href="https://github.com/AlexNzT48/SaleRadar/releases/latest"><img src="./download-en.png" width="265" alt="Download SaleRadar for Windows"></a></p>

<!-- saleradar-donate -->
<p align="center"><a href="https://pay.cloudtips.ru/p/161745b2"><img alt="Support development" src="https://img.shields.io/badge/%E2%99%A5-Support%20development-56f4c7?style=for-the-badge&amp;labelColor=162337"></a></p>
<!-- /saleradar-donate -->

<p align="center"><a href="https://alexnzt48.github.io/SaleRadar/">Website</a> · <a href="#start">Get started</a> · <a href="https://github.com/AlexNzT48/SaleRadar/releases">All releases</a> · <a href="https://github.com/AlexNzT48/SaleRadar/issues/new">Report a bug</a></p>

SaleRadar helps you decide when and where to buy a game. Choose your region, compare Steam prices with other stores and see how often a game goes on sale. Browse without signing in on the web, on your phone or in the Windows app.

[Open in your browser](https://mysaleradar.ru/) · [Download for Windows](https://github.com/AlexNzT48/SaleRadar/releases/download/v5.1.2/SaleRadar-5.1.2.zip)

![SaleRadar home page with daily deals and giveaways](./home-en.png)

*The screenshot shows sample prices in US dollars.*

## What's new in 5.1.2

- **Shared alerts on the web and Windows.** Sign in through Steam, open **Notifications** on a game page and save your conditions. Choose a discount of at least 50%, a new price low or another condition. You can require any or all of them to match.
- **Checks while your PC is off.** The server checks rules saved to your account. Conditions that match during the same check for one game and region appear in a single message.
- **Web gallery.** The overview opens with a large screenshot. The trailer loads when you select it. If playback fails, your selected screenshot stays visible.

[Full release notes for 5.1.2](https://github.com/AlexNzT48/SaleRadar/releases/tag/v5.1.2)

## Estimate the value of your Steam library

Open the [Steam calculator](https://mysaleradar.ru/calculator) and paste a public Steam profile URL to see playtime, achievements and the estimated cost of buying the library again at known prices. Compare regions using games priced in both.

When you return, the last completed estimate and cost per hour remain visible while prices refresh.

*Screenshots use sample data.*

## Find a better price

Select **Compare** on a game card or search with <kbd>Ctrl</kbd> + <kbd>K</kbd>. The overview shows the price in your region, player reviews and Steam Deck compatibility.

![Cyberpunk 2077 game overview](./steam-en.png?rev=5018-us)

### Price history

Discounts are checked against regular and sale prices. Local and imported discount records are shown separately. Opening price history updates the listing with the Steam app price for your region. Compare 30-day, 90-day, 365-day and all-time recorded lows, dates, average sale price and maximum discount. Results use available Steam records for the selected region. Checks may miss price changes. Screenshots use sample prices.

![Hollow Knight price history](./history-en.png?rev=5018-us)

### Other stores

Open **Stores** to compare Steam with other retailers. Currency conversions are estimates. Check the edition and activation region before buying.

![Steam and other store offers](./stores-en.png?rev=5018-us)

### Marketplace search

Plati.Market lists prices in Russian rubles (₽) even when the Steam region is set to the US.

Filter listings by region, edition, activation service and price. Accounts and subscriptions are hidden by default. You can hide US store prices. Select **Search more on Plati.Market** to continue. The strict region filter uses explicit KupiKod region data. Verify activation and fees before purchase.

![Manual price checks and additional results](./market-en.png?rev=5018-us)


_Screenshots use sample data. Prices and discounts are illustrative._

<a id="start"></a>

## Get started

1. Open the [latest release](https://github.com/AlexNzT48/SaleRadar/releases/latest).
2. Under **Assets**, download `SaleRadar-<version>.zip`. The **Source code** archives do not include the application.
3. Extract the ZIP to a separate folder and run `SaleRadar.exe`.

Requires Windows 10 or 11 x64, internet access and [Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/).

<details>
<summary><b>How do I back up my data?</b></summary>

In **Settings → Data**, select **Save backup**. Keep the JSON file private. Use **Restore from file** to import it. Shared price history downloads separately. Covers and expired responses are cleared weekly.

![Backup and cache settings](./data-en.png?rev=5018)

</details>

<details>
<summary><b>How do I get price alerts?</b></summary>

Messages stay in your account. To receive browser alerts, enable push on each device and allow notifications. For Windows pop-ups, keep SaleRadar open or minimize it to the system tray.

To move an existing PC-only rule to your account, sign in through Steam in the app, open the rule, check the region and select **Save**.

</details>

<details>
<summary><b>Where can I find free games?</b></summary>

In **Giveaways**, filter by store and offer type. Check whether the game is yours to keep after the promotion ends.

</details>

<details>
<summary><b>How do updates work?</b></summary>

Starting with 4.9.2, SaleRadar checks for updates at startup and every 24 hours while running. Configure checks, downloads and installation separately in **Settings → Updates**.

</details>

## Feedback

If you find SaleRadar useful, click **Star** at the top of the repository.

[Open an issue](https://github.com/AlexNzT48/SaleRadar/issues/new) with your SaleRadar and Windows versions, store region and steps to reproduce the problem. Hide personal details in screenshots. Never attach tokens, API keys or backups.

SaleRadar is independent of Valve.
