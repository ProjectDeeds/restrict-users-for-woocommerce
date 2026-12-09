# Restrict Users for WooCommerce
Version: 1.0.3

Tested up to: 7.2.0

A WordPress plugin that restricts selected signed-in WooCommerce customers from completing checkout while allowing browsing and cart use.

Administrators can manage restricted user IDs, enable or pause restrictions, and customize customer notices under **WooCommerce → Restrict Users**.

Restrictions are saved per user and per site through WordPress user metadata. Administrators editing different users can save independently. The admin screen identifies any users whose restrictions could not be saved.

Existing restrictions from older plugin versions still apply. Saving a change for a user takes precedence over their entry in the old list, including when an administrator removes a restriction.

Adding and removing restrictions requires positive whole-number user IDs. For bulk additions, separate IDs with commas or whitespace. A malformed entry causes the entire batch to be rejected before any restrictions change. The admin screen reports well-formed IDs that do not match a user separately.

## Requirements

- WordPress 6.5 or later
- PHP 7.4 or later
- WooCommerce installed and active

## Installation

1. Place this repository's contents in `wp-content/plugins/restrict-users-for-woocommerce/`.
2. Activate **Restrict Users for WooCommerce** in the WordPress Plugins screen.
3. Open **WooCommerce → Restrict Users** to configure restrictions.

## Changelog

### 1.0.3

- Save restriction changes in site-scoped WordPress user metadata so edits to different customers can save independently without direct SQL in the plugin. Preserve restrictions from older versions and honor removals from those lists.
- Load restricted users and their metadata in batches on the admin screen. Document Plugin Check exceptions limited to the two metadata filters used to find restricted users.

### 1.0.2

- Preserve overlapping additions and removals to the restriction list.
- Validate user IDs before changing restrictions and reject bulk additions containing malformed IDs.
- Set the WordPress `Tested up to` header to 7.2.0.

See [readme.txt](readme.txt) for WordPress plugin metadata and earlier releases.

## Repository scope

This repository contains only this plugin. The surrounding WordPress installation, database, configuration, uploads, themes, and other plugins are outside its Git root.

## License

GPL-2.0-or-later. See [LICENSE.txt](LICENSE.txt).
