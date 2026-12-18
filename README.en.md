<p align="center"><a href="./README.md">Русский</a> · English</p>

<p align="center"><img src="./hero-en.png" width="100%" alt="SaleRadar for Windows 10 and 11 x64. Steam deals and game price tracking."></p>

<p align="center"><a href="https://github.com/AlexNzT48/SaleRadar/releases/latest"><img alt="Release" src="https://img.shields.io/github/v/release/AlexNzT48/SaleRadar?style=flat-square&amp;labelColor=162337&amp;color=56f4c7&amp;label=Release"></a> <a href="https://github.com/AlexNzT48/SaleRadar/releases"><img alt="File downloads" src="https://img.shields.io/github/downloads/AlexNzT48/SaleRadar/total?style=flat-square&amp;labelColor=162337&amp;color=86ccff&amp;label=File%20downloads"></a> <a href="https://github.com/AlexNzT48/SaleRadar"><img alt="Star on GitHub" src="https://img.shields.io/github/stars/AlexNzT48/SaleRadar?style=flat-square&amp;labelColor=162337&amp;color=ffda82&amp;label=%E2%98%85%20Star%20on%20GitHub"></a> </p>

<p align="center"><a href="https://github.com/AlexNzT48/SaleRadar/releases/latest"><img src="./download-en.png" width="265" alt="Download SaleRadar for Windows"></a></p>

<!-- saleradar-donate -->
<p align="center"><a href="https://pay.cloudtips.ru/p/161745b2"><img alt="Support development" src="https://img.shields.io/badge/%E2%99%A5-Support%20development-56f4c7?style=for-the-badge&amp;labelColor=162337"></a></p>
<!-- /saleradar-donate -->

<p align="center"><a href="https://alexnzt48.github.io/SaleRadar/">Website</a> · <a href="#start">Get started</a> · <a href="https://github.com/AlexNzT48/SaleRadar/releases">All releases</a> · <a href="https://github.com/AlexNzT48/SaleRadar/issues/new">Report a bug</a></p>

SaleRadar helps you decide when to buy a game. Choose your Steam region, set a price limit and see how much time is left on each deal. Set a price alert if you’d prefer to wait. **The Windows app is in Russian.**

## What’s new in 4.9.7

Discount filters include newly checked offers during background updates. Recognized alternate titles and trademark symbols are hidden in the catalog. Hover to see the original. Long titles open in a separate dialog, with reviews aligned across each row and prices aligned at the bottom. Review scores are color-coded and missing sale deadlines are clearly marked. Search results load game details independently with a retry for missing items. Partial searches check Steam from three characters. Old expiry dates no longer hide freshly verified discounts. SaleRadar fetches the next page while loading game details for the previous one. The redesigned progress bar shows the percentage, processed rows and last refresh time. Large catalogs are saved locally, so you can browse the last complete list during the next refresh. SaleRadar slows down when Steam limits requests.

[Release notes and download for 4.9.7](https://github.com/AlexNzT48/SaleRadar/releases/tag/v4.9.7)

![Steam deals with price and discount filters](./catalog.png?rev=497)

In tile view, prices and buttons line up along the bottom of each row.

## Find a better price

Select **Сравнить** (Compare) on a game card or search with <kbd>Ctrl</kbd> + <kbd>K</kbd>. The overview shows the price in your region, player reviews and Steam Deck compatibility.

![Cyberpunk 2077 game overview](./steam.png)

### Price history

Discounts are checked against regular and sale prices. Local and imported discount records are shown separately. Opening price history updates the listing with the Steam app price for your region. Compare 30-day, 90-day, 365-day and all-time recorded lows, dates, average sale price and maximum discount. Results use available Steam records for the selected region. Checks may miss price changes. Screenshots use sample prices.

![Hollow Knight price history](./history.png?rev=497)

### Other stores

Open **Магазины** (Stores) to compare Steam with other retailers. Currency conversions are estimates. Check the edition and activation region before buying.

![Steam and other store offers](./stores.png)

### Marketplace search

Filter listings by region, edition, activation service and price. Accounts and subscriptions are hidden by default. You can hide US store prices. Select **Искать дальше** to continue. The strict region filter uses explicit KupiKod region data. Verify activation and fees before purchase.

![Manual price checks and additional results](./market.png?rev=497)


_Screenshots use sample data. Prices and discounts are illustrative._

<a id="start"></a>

## Get started

1. Open the [latest release](https://github.com/AlexNzT48/SaleRadar/releases/latest).
2. Under **Assets**, download `SaleRadar-<version>.zip`. The **Source code** archives do not include the application.
3. Extract the ZIP to a separate folder and run `SaleRadar.exe`.

Requires Windows 10 or 11 x64, internet access and [Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/).

<details>
<summary><b>How do I manage automatic cache cleanup?</b></summary>

Open «Настройки → Данные» (Settings → Data). SaleRadar clears cached covers and expired responses weekly by default. Choose a daily or 30-day schedule, or turn it off. Your last catalog, price history and lists stay intact.

![Cache settings](./cache.png?rev=2)

</details>

<details>
<summary><b>How do I get price alerts?</b></summary>

Open a game and select «Уведомления» (Notifications). Leave SaleRadar running or minimize it to the system tray for background checks.

</details>

<details>
<summary><b>Where can I find free games?</b></summary>

In «Раздачи» (Giveaways), filter by store and offer type. Check whether the game is yours to keep after the promotion ends.

</details>

<details>
<summary><b>How do updates work?</b></summary>

Starting with 4.9.2, SaleRadar checks for updates at startup and every 24 hours while running. Configure checks, downloads and installation separately in «Настройки → Обновления» (Settings → Updates).

</details>

## Feedback

If you find SaleRadar useful, click **Star** at the top of the repository.

[Open an issue](https://github.com/AlexNzT48/SaleRadar/issues/new) with your SaleRadar and Windows versions, store region and steps to reproduce the problem. Hide personal details in screenshots. Never attach tokens, API keys or backups.

SaleRadar is independent of Valve.
