# ReliaScrape Feed Mismatch Checker for WooCommerce

A product costs $49 in WooCommerce, but Google Shopping still shows $79. Which price should you fix?

| Feed | WooCommerce | Product page markup | First thing to check |
| --- | --- | --- | --- |
| $79 | $49 | $49 | Regenerate the feed and check the exported price. |
| $49 | $49 | $79 | Clear the page cache and check which plugin writes the product markup. |

[Download the free plugin](https://kadirseckin.github.io/feed-mismatch-checker/feed-mismatch-checker.zip) · [See a sample report](https://kadirseckin.github.io/feed-mismatch-checker/#report)

## Run your first check

1. With WooCommerce active, open **Plugins → Add New Plugin → Upload Plugin** in WordPress. Choose the ZIP, install it and activate it.
2. Open **WooCommerce → Feed Mismatch Checker**. Upload your XML or CSV feed or enter its URL.
3. Check the first ten matches before scanning. If the IDs point to the wrong products, adjust the ID or SKU settings first.
4. Enable product page checks to compare the structured data. Run the check and export the results as CSV.

The plugin reads your feed and store. It does not edit products or sign in to Merchant Center. [Pro](https://kadirseckin.github.io/feed-mismatch-checker/#pro) adds scheduled comparisons and email alerts for one feed URL.

## Upgrading from Free 0.1.3 or earlier

Free 0.1.4 uses a new plugin folder. Back up the store and deactivate the old checker before activating the new one. Check your settings and latest report before removing the old version. Use Pro 0.3.0-beta5 or later with this release. Deactivating Pro clears its schedule and history.

## Report a problem

[Open an issue](https://github.com/kadirseckin/feed-mismatch-checker/issues) with your WordPress, WooCommerce and plugin versions, the result you expected and the result you saw. Use a made-up product as an example. Keep private feed URLs, license keys and customer data out of public issues.
