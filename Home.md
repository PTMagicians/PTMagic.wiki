
![PTMagic](https://i.imgur.com/7bmfIZQ.jpg)

**[Latest Release](https://github.com/PTMagicians/PTMagic/releases/latest)** | **[Development Roadmap](https://github.com/HojouFotytu/PTM_2.10_Roadmaps_Handoffs/blob/main/ROADMAP.md)** | **[Discord Community](https://discord.gg/KYmHMfk)**

# What is PTMagic?

**PTMagic (Profit Trailer Magic)** is a free, open-source companion for the cryptocurrency trading bot **[ProfitTrailer](https://profittrailer.com/)**.

PTMagic continuously analyzes cryptocurrency market conditions and individual coin performance, automatically adjusting ProfitTrailer's **buy, sell, DCA, indicator, money management, and other settings** as conditions change.

Rather than relying on static trading configurations, PTMagic enables sophisticated, adaptive strategies that respond to both overall market trends and individual coin behavior — without requiring constant manual intervention.

PTMagic also includes a comprehensive, web-based **Monitor** for tracking market conditions, trading activity, performance, positions, and bot configurations.

---

# Key Features

## Automated Strategy Management

### Global Settings — Adapt to Market Conditions

- Automatically modify individual properties in ProfitTrailer's active **PAIRS, DCA, and INDICATORS** settings.
- Switch between entirely different PAIRS, DCA, and INDICATORS configuration files as market conditions change.
- Define an **unlimited number of market conditions and strategies**, using combinations of trends across multiple configurable timeframes.
- Go beyond simple Bull, Bear, and Normal classifications with conditions such as *Tanking, LongTermBear, IncomingBear, OutgoingBear, SidewaysUp, SidewaysDown, IncomingBull,* and *SuperBull*.

PTMagic can modify **any setting available to ProfitTrailer**, allowing complete trading strategies to adapt automatically to changing market conditions.

### Single Market Settings — Adapt to Individual Coins

- Automatically apply coin-specific settings based on individual price trends, historical performance, trading volume, coin age, and other configurable conditions.
- Manage each coin independently of overall market conditions.
- Make minor adjustments to individual settings or apply substantially different trading strategies to different coins.
- Automatically identify undesirable coins and apply **Sell Only Mode (SOM)** or disable trading, including exclusion from ProfitTrailer's Possible Buy List (PBL).
- Reduce the need for manually maintained coin whitelists and blacklists.

**Global Settings and Single Market Settings work together**, allowing PTMagic to adapt both market-wide strategies and individual coin configurations.

### Dynamic Money and Risk Management

Automatically adjust ProfitTrailer's risk and money management settings according to market conditions or individual coin performance, including:

- Initial purchase costs and position sizing.
- Maximum number of trading pairs.
- Leverage and keep-balance percentages.
- Minimum buy volume.
- Sell-wall settings.
- Allowed spread and slippage.
- Buy, sell, and DCA rules.
- Individual coin trading restrictions.

These controls allow users to design responsive trading strategies that automatically adjust exposure and behavior as conditions change.

See **[Is PTMagic Necessary?](https://github.com/PTMagicians/PTMagic/wiki/Is-PTMagic-Necessary%3F)** for more information.

## PTMagic Monitor

A comprehensive web interface designed for **desktops, tablets, and phones**, providing:

- **Trading Dashboard:** View coins and their strategies in ProfitTrailer's Possible Buy List and current positions, along with bot status and trading activity.
- **Market Analyzer:** Monitor current market conditions and individual coin trends across configurable timeframes.
- **Sales Analyzer:** Review complete sales history, performance statistics, and dynamic projections for upcoming months and the year based on historical results.
- **Bag Analyzer:** Examine detailed buy and sell information for current holdings, including customizable TradingView charts for individual coins.
- **Dynamic DCA Calculator:** Calculate projected DCA levels, purchase costs, and position changes using ProfitTrailer's **currently active DCA settings**.
- **Configuration Management:** View and edit PTMagic settings and configurations, as well as ProfitTrailer's **Active Configuration**, directly through the Monitor GUI.

**[View Screenshots](https://github.com/PTMagicians/PTMagic/wiki/Screenshots)** | **[How PTMagic Works](https://github.com/PTMagicians/PTMagic/wiki/How-it-works)**

---

# Requirements and Compatibility

### Software Requirements

- **ProfitTrailer:** Version 2.5 or later.
- **Operating Systems:** Windows, Linux, or macOS.
- **Runtime:** [.NET 10](https://dotnet.microsoft.com/en-us/download/dotnet/10.0).

### Supported Exchanges

- **Binance** (Spot)
- **Binance.US**
- **Binance Futures**

PTMagic 2.9 also retains legacy integrations for **Bittrex** and **Poloniex**. Bittrex has ceased trading, and current compatibility of the Poloniex integration has not been verified.

When using Binance Futures, quarterly contracts are automatically disabled by the legacy filtering logic. See the [PTMagic 2.5.8 release notes](https://github.com/PTMagicians/PTMagic/releases/tag/2.5.8).

### ProfitTrailer Approved

PTMagic was reviewed and [officially approved](https://wiki.profittrailer.com/doku.php?id=third_party_resources) by the ProfitTrailer team as a third-party add-on.

![Official Add-on](https://i.imgur.com/ftdu5pR.png)

PTMagic does not require access to your exchange account or exchange API keys. It analyzes market data and updates ProfitTrailer settings; **ProfitTrailer remains responsible for executing trades**.

---

# Get Started

### Download

**[Download the Latest PTMagic Release](https://github.com/PTMagicians/PTMagic/releases/latest)**

Existing users should follow the **[Update Instructions](https://github.com/PTMagicians/PTMagic/wiki/Updating-PT-Magic)** before upgrading.

### Installation Guides

- [Windows Setup](https://github.com/PTMagicians/PTMagic/wiki/Setup-PT-Magic-on-Windows)
- [Linux Setup](https://github.com/PTMagicians/PTMagic/wiki/Setup-PT-Magic-on-Linux)
- [macOS Setup](https://github.com/PTMagicians/PTMagic/wiki/Setup-PT-Magic-on-MacOS)

### Documentation and Support

- [How PTMagic Works](https://github.com/PTMagicians/PTMagic/wiki/How-it-works)
- [Post-Install Checklist](https://github.com/PTMagicians/PTMagic/wiki/Post-Install-Checklist)
- [Common Errors](https://github.com/PTMagicians/PTMagic/wiki/Common-Errors)
- [Support](https://github.com/PTMagicians/PTMagic/wiki/Support)
- [Discord Community](https://discord.gg/KYmHMfk)

---

# About PTMagic

PTMagic was originally developed by **Legedric (Christian Kühl)** and **TwixRaider** for their personal use before being released free to the public in February 2018.

Following a period of inactivity by the original creator, community developers continued the project in a new repository in December 2018 to maintain compatibility with ProfitTrailer and continue adding improvements. The original repository remains available for historical reference.

### Contributions and Donations

**PTMagic is completely FREE**, with publicly available source code. Code contributions, bug reports, and feature suggestions are welcome.

Development and maintenance are supported by volunteer contributors. If you appreciate their work, consider making a **[donation](https://github.com/PTMagicians/PTMagic/wiki/Contribute)**.

### License

![Creative Commons Attribution-NonCommercial 4.0 International License](https://i.creativecommons.org/l/by-nc/4.0/88x31.png)

PTMagic is licensed under the **[Creative Commons Attribution-NonCommercial 4.0 International License](https://creativecommons.org/licenses/by-nc/4.0/)**. See the [repository license](https://github.com/PTMagicians/PTMagic/blob/master/LICENSE.md) for details.

---

# Disclaimer

By downloading or using Profit Trailer Magic, you acknowledge and accept the following:

- Profit Trailer Magic is provided **"AS IS"**, without warranty of any kind.
- Profit Trailer Magic may modify, remove, or limit features at any time.
- The developers accept no responsibility for loss of funds, data, or other adverse effects involving ProfitTrailer or the systems on which it operates.
- Profit Trailer Magic does not claim ownership of data it accesses or processes while running.

**Automated cryptocurrency trading involves financial risk.** PTMagic does not guarantee profitability or prevent trading losses.
