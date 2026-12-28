# Change Log

## 2026.12.28.1100

**Fixed**
- WordPress 7.2 admin menu: icon colour in the current, open-submenu and current-submenu states. Core rules out-specified ours, so SVG icons not on our hide list (for example another plugin's menu item) turned white on a light background. Added `li.current`, `li.opensub > a.menu-top` and `li.wp-has-current-submenu.opensub` `div.wp-menu-image` rules with black text. The `:before` glyph colours are unchanged.
- Analytics menu icon (an `<img>`) sat about 8px below its label because core adds 9px top padding. Set it to 1px. This was low on 7.1.5 too, so it is not a 7.2 regression.

References: https://github.com/proudcity/wp-proudcity/issues/3055

## 2026.12.28.1020

**Fixed**
- WordPress 7.2 admin menu: Font Awesome icons sat 7-8px low next to their labels because core now vertically centres `.wp-menu-image.svg-icon`. Pinned those boxes to `align-items: flex-start`.

References: https://github.com/proudcity/wp-proudcity/issues/3055

## 2026.12.28.0910

**Fixed**
- WordPress 7.2 admin menu: also hide the core SVG on the Questions, Appearance and Job Listings items, which have a glyph from our CSS or the WP Job Manager font. It was only hidden by overflow clipping.

References: https://github.com/proudcity/wp-proudcity/issues/3055

## 2026.12.28.0845

**Fixed**
- WordPress 7.2 admin menu icons: core Dashicons now render as inline SVG. Added `div.wp-menu-image` to the menu icon colour rules so the SVG takes the sidebar colours, and hid the SVG on every item that gets a Font Awesome glyph so each item shows one icon.

References: https://github.com/proudcity/wp-proudcity/issues/3055

## 2026.11.30.1336

**Fixed**
- Users who can't see the Contacts (staff-member) menu, such as subscribers, no longer get a stack of "Undefined array key 2" warnings in wp-admin (`menu.php`, `plugin.php`, `menu-header.php`). The "All Contacts" rename always wrote `$submenu['edit.php?post_type=staff-member'][5][0]`, which created a stub entry with no slug when the user had no Contacts submenu. It now only renames an existing entry. This happened on PHP 8.3 as well as 8.4.

References: https://github.com/proudcity/wp-proudcity/issues/3039
