<img src="overspot.png" width="64" alt="OverSpot icon" align="left">

# OverSpot

Compare gold, silver, platinum and palladium prices against spot while you shop at [37 Canadian and US bullion stores](STORES.md).

**Chrome and Firefox · Version 3.4.2**  
[Privacy policy](PRIVACY.md) · [Report a problem](https://github.com/799l7/OverSpot/issues) · [Buy me a coffee](https://buymeacoffee.com/799l7)

## Browser stores

| Browser | Store homepage | OverSpot listing |
| --- | --- | --- |
| Chrome | [Chrome Web Store](https://chromewebstore.google.com/) | Coming soon |
| Firefox | [Firefox Add-ons](https://addons.mozilla.org/) | Coming soon |

<!-- When each listing is published, replace its Coming soon cell with [Install OverSpot](the public listing URL). -->

[Download the local builds](https://github.com/799l7/OverSpot/releases/tag/v3.4.2) and follow the [installation instructions](#install-version-342).

<img src="popup.png" width="310" align="right" alt="OverSpot popup with premium thresholds, page limits and availability controls">

## How it works

OverSpot displays a premium beside eligible prices. For example, if one troy ounce of silver is worth $40 at spot and a one-ounce coin costs $42, its premium is **+5%** or **+$2.00**.

1. Open a [supported store](STORES.md) and allow time for the first quotes to load.
2. Choose **Sort by Premium** to see the lowest premiums first. Choose it again to restore the dealer's order.
3. Open the toolbar popup to adjust color thresholds, hide sold-out items or preorders, and combine listing pages.
4. Choose **Open in tab** for dollar premiums, metal-specific thresholds, automatic refresh, per-store page limits and optional three-state sorting.

<br clear="both">

## Install version 3.4.2

Download the ZIP for your browser from [OverSpot 3.4.2](https://github.com/799l7/OverSpot/releases/tag/v3.4.2). The packages are unsigned local builds. GitHub’s automatic source archives contain this documentation.

- **Chrome 120 or later** — Extract the Chrome ZIP into a permanent folder. Open `chrome://extensions`, enable **Developer mode**, choose **Load unpacked** and select the folder containing `manifest.json`.
- **Firefox 140 or later** — Extract the Firefox ZIP. Open `about:debugging#/runtime/this-firefox`, choose **Load Temporary Add-on** and select `manifest.json`. Firefox removes temporary add-ons when it restarts.

## Understanding the numbers

OverSpot uses [Gold API](https://gold-api.com/) for metal prices and the [Bank of Canada](https://www.bankofcanada.ca/) for USD/CAD conversion. Refresh quotes manually or choose a refresh interval in settings. Colors and sorting use percentage premiums even when you display dollars.

Some listings lack a reliable weight, price or metal type. Others show a bulk price. Confirm the quantity, payment method, shipping, taxes and final price with the dealer. OverSpot is independent and has no affiliation with any dealer.

## Privacy and support

OverSpot uses supported listing URLs and product details to calculate premiums, remember filters and combine pages. Preferences stay in your browser. Read the [privacy policy](PRIVACY.md) for details on storage and network requests.

When [reporting a problem](https://github.com/799l7/OverSpot/issues), include your browser, extension version, a public product or category link, and what you expected to see. Remove account details, order numbers and private URL parameters from screenshots and links.
