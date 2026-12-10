=== Nafeza Coming Soon ===
Contributors: free.php
Tags: coming soon, maintenance mode, landing page
Requires at least: 4.6
Tested up to: 7.2
Requires PHP: 5.6
Stable tag: 1.0.3
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

A simple WordPress plugin to display a Coming Soon or Maintenance Mode page.

== Description ==

Nafeza Coming Soon plugin is a simple and user-friendly solution to let your website visitors know that your site is under construction or undergoing maintenance. You can customize the message displayed or set a specific page to act as your Coming Soon page. 

== Features ==

- Activate or Deactivate Coming Soon mode with one click.
- Customize the Coming Soon message.
- Option to set a specific page as the Coming Soon page.
- Translatable strings for localization.

== Installation ==

1. Upload the `nafeza-coming-soon` folder to the `/wp-content/plugins/` directory.
2. Activate the plugin through the 'Plugins' menu in WordPress.
3. Navigate to 'Settings' -> 'Coming Soon' to configure the plugin.

== Frequently Asked Questions ==

= Can I customize the Coming Soon page? =

Yes, you can either use a custom message or set a specific page as your Coming Soon page through the plugin's settings.

= Will it block access to my WordPress dashboard? =

No, logged-in users with the `edit_pages` capability (typically administrators and editors) will still have access to the dashboard and frontend.

== Screenshots ==

1. Coming Soon settings page in the WordPress dashboard.
2. Default Comming Soon Page

== Changelog ==

= 1.0.3 =
* Tested with WordPress 7.2.
* Fix: editors, and administrators on sites with file editing disabled, are no longer blocked.
* Fix: the maintenance message page now returns HTTP 503 instead of 500.
* Security: sanitize the Coming Soon message and other settings.

= 1.0.2 =
* Tested with WordPress 6.9.

= 1.0.0 =
* Initial release.

== Upgrade Notice ==

= 1.0.3 =
* WordPress 7.2 compatibility, access and security fixes.

= 1.0.2 =
* Compatibility check with latest WordPress versions.

= 1.0.0 =
* Initial release.
