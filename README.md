# Restrict Users for WooCommerce
Version: 1.0.2  
Tested up to: 7.2.0

A WordPress plugin that restricts selected WooCommerce customers from completing checkout while allowing browsing and cart use.

Administrators can manage restricted user IDs, enable or pause restrictions, and customize customer notices under **WooCommerce → Restrict Users**.

If two administrators edit the list at the same time, the plugin retries against the latest list so both changes are preserved. If a change cannot be saved, the admin screen displays an error so the administrator can retry.

Adding and removing restrictions requires positive whole-number user IDs. For bulk additions, separate IDs with commas or whitespace. A malformed entry causes the entire batch to be rejected before any restrictions change. The admin screen reports well-formed IDs that do not match a user separately.

## Requirements

- WordPress 6.5 or later
- PHP 7.4 or later
- WooCommerce installed and active

## Installation

1. Place this repository's contents in `wp-content/plugins/restrict-users-for-woocommerce/`.
2. Activate **Restrict Users for WooCommerce** in the WordPress Plugins screen.
3. Open **WooCommerce → Restrict Users** to configure restrictions.

See [readme.txt](readme.txt) for WordPress plugin metadata and the changelog.

## Repository scope

This repository contains only this plugin. The surrounding WordPress installation, database, configuration, uploads, themes, and other plugins are outside its Git root.

## License

GPL-2.0-or-later. See [LICENSE.txt](LICENSE.txt).
