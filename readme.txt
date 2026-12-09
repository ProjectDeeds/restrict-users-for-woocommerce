=== Restrict Users for WooCommerce ===
Plugin Name: Restrict Users for WooCommerce
Contributors: Ben Dishler, CBT Hospitality Supplies
Author URI: https://bendishler.com
Tags: woocommerce, checkout, customer restrictions
Requires at least: 6.5
Tested up to: 7.2.0
Requires PHP: 7.4
Stable tag: 1.0.3
Text Domain: restrict-users-for-woocommerce
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Restrict selected signed-in WooCommerce customers from checkout while preserving browsing and cart access.

== Description ==

Administrators can enable checkout restrictions, enter one or more WordPress user IDs, and customize the Checkout and My Account notices. The restricted-user list shows each user's ID, company name, username, and email address.

Adding and removing restrictions requires positive whole-number user IDs. Separate IDs in a bulk addition with commas or whitespace. A malformed entry causes the entire batch to be rejected before any restrictions change. The admin screen reports well-formed IDs that do not match a user separately.

Restrictions are saved per user and per site through WordPress user metadata, so administrators can edit different users independently. The admin screen identifies any users whose restrictions could not be saved. Existing restrictions still apply until changed.

== Installation ==

1. Upload the plugin folder to `/wp-content/plugins/`.
2. Activate the plugin through the Plugins screen.
3. Open WooCommerce > Restrict Users to configure it.

== Changelog ==

= 1.0.3 =
* Store restriction changes in site-scoped WordPress user metadata so edits to different customers can save independently without direct SQL in the plugin.
* Preserve restrictions saved by older versions and honor removals from those lists.
* Load restricted users and their metadata in batches on the admin screen. Document Plugin Check exceptions limited to the two metadata filters used to find restricted users.

= 1.0.2 =
* Preserve overlapping additions and removals to the restriction list.
* Validate user IDs before updating restrictions and reject bulk additions containing malformed IDs.
* Update tested WordPress version to 7.2.0.

= 1.0.1 =
* Tested working up to 7.1.2

= 1.0.0 =
* Initial release.
