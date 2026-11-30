# Change Log

## 2026.11.30.1336

**Fixed**
- Users who can't see the Contacts (staff-member) menu, such as subscribers, no longer get a stack of "Undefined array key 2" warnings in wp-admin (`menu.php`, `plugin.php`, `menu-header.php`). The "All Contacts" rename always wrote `$submenu['edit.php?post_type=staff-member'][5][0]`, which created a stub entry with no slug when the user had no Contacts submenu. It now only renames an existing entry. This happened on PHP 8.3 as well as 8.4.

References: https://github.com/proudcity/wp-proudcity/issues/3039
