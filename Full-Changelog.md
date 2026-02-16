# Changelog

All notable changes to this project will be documented in this file.

## [0.6.1] - 2026-02-11  
Second pre-patch for Midnight, fixing some UI issues and introducing a Spanish translation!  

### Added  
- Added a "new feature indicator", a small blue pip/diamond to notify users of new features ([#79](https://github.com/Raenore/Sippy-Cup/pull/79)).  
- Added Spanish translation thanks to [Romanv](https://bsky.app/profile/romanv88.bsky.social) ([#80](https://github.com/Raenore/Sippy-Cup/pull/80)).  
- Added two new handheld consumables: [Overbaked Donut](https://www.wowhead.com/item=268115) and [Simple Cup](https://www.wowhead.com/item=267486).  

### Changed  
- Updated the TOC for Patch 12.0.1.  

## [0.6.0] - 2026-01-20  
Major patch following the release of Midnight, which introduces addon restrictions and tighter limitations that mostly affect combat-related situations.   
Given that Sippy Cup never officially supported combat situations, these restrictions pose almost no true problems for the addon. However, there are some notable changes and additions in this release.  

### Added  
- Reminder popups that are active on your screen will disappear when combat starts and reappear once combat ends. ([#72](https://github.com/Raenore/Sippy-Cup/pull/72))  
- Initial Toys support! A large number of RP toys have been added to Sippy Cup. ([#72](https://github.com/Raenore/Sippy-Cup/pull/72))  
  - Toys tracking is more complex than consumables. If you encounter issues, please create an issue report on [the addon's GitHub page](https://github.com/Raenore/Sippy-Cup/issues).  
  - New "Use Toy Cooldown" option: Addresses the new "Cooldown Mismatch" situation introduced by toys. Some toys/consumables have a longer cooldown than their effect duration, which may trigger reminder popups prematurely. Enabling this option will have Sippy Cup check the item/toy itself and only trigger a reminder popup when it is available again (enabled by default).  
- Added a TRP toolbar button to quickly open the Sippy Cup options window. This button can be enabled or disabled through TRP’s Toolbar settings page. ([#75](https://github.com/Raenore/Sippy-Cup/pull/75))  
- Added a customizable **Pre-Expiration Lead Time** option, allowing users to define how long before the pre-expiration reminder popup should appear (default: 1 minute). ([#76](https://github.com/Raenore/Sippy-Cup/pull/76))  
  - If a consumable does not support the selected lead time, it will fall back to 1 minute, or 15 seconds if 1 minute is not supported.  

### Changed  
- If you add, update, or remove a consumable's count during combat, Sippy Cup will attempt to reconcile these changes after combat. There is a chance some changes may be missed due to combat restrictions, so keep this in mind when managing consumables during combat. ([#72](https://github.com/Raenore/Sippy-Cup/pull/72))  
- Settings page scrollbars (both Blizzard and ElvUI variants) have been updated to more modern and proper ones. ([#72](https://github.com/Raenore/Sippy-Cup/pull/72))  

### Fixed  
- Fixed a rare error related to missing reminder popup data. ([#78](https://github.com/Raenore/Sippy-Cup/pull/78))  

## [0.5.0] - 2025-08-25 
Major patch following the 0.4.0 internal optimizations, targeting further internal reworks and streamlining for performance.  

### Added  
- Added additional internal states to ensure Sippy Cup correctly tracks when certain data is available and ready to be used. No user-facing changes. ([#62](https://github.com/Raenore/Sippy-Cup/pull/62))  

### Changed  
- Improved MSP-related code (addons like TRP, MRP, XRP, etc.) to handle edge cases where, on login, Sippy Cup incorrectly thought the player was IC. ([#63](https://github.com/Raenore/Sippy-Cup/pull/63))  
- Optimized the code that checks for auras and spell cast tracking to improve performance ([#66](https://github.com/Raenore/Sippy-Cup/pull/66)).  
- Rewrote Sippy Cup's events and state system to be more robust, which should improve long-term performance ([#67](https://github.com/Raenore/Sippy-Cup/pull/67)).  

### Fixed  
- Fixed an issue where the refresh button remained disabled after being clicked with zero items left in the bag ([#65](https://github.com/Raenore/Sippy-Cup/pull/65)).  

## [0.4.0] - 2025-08-10  
Major patch following the 0.3.0 rework release, introducing several new requested features, significant internal optimizations, and fixes for reported bugs.

### Added  
- When ignored popups are reset, Sippy Cup will try to fire the popups for consumables you have enabled reminders for. [#48](https://github.com/Raenore/Sippy-Cup/pull/48)  
- Ability to queue reminders that happen during combat and loading screens, and fire them at a time when it is more permissible and sensible for Sippy Cup to do so. [#52](https://github.com/Raenore/Sippy-Cup/pull/52)  
- Enabling "Pre-Expiration Reminders" now also takes into account currently activated consumables, so they also get a reminder popup; disabling it will hide all pre-expiration related popups. [#52](https://github.com/Raenore/Sippy-Cup/pull/52) and [#58](https://github.com/Raenore/Sippy-Cup/pull/58)  
- Added a proper state listener to improve the addon's reliability in knowing when data can be properly used. [#47](https://github.com/Raenore/Sippy-Cup/pull/47) and [#52](https://github.com/Raenore/Sippy-Cup/pull/52)  
- While in flight, Sippy Cup will no longer allow refreshing consumables to prevent dismounting accidents; spam protection on the Refresh button is improved, significantly reducing the chances of overusing an item. [#55](https://github.com/Raenore/Sippy-Cup/pull/55)  

### Changed  
- Adjusted how aura data is received from the game, which should resolve the random "your item is not active" popups that sometimes appeared after loading screens. [#43](https://github.com/Raenore/Sippy-Cup/pull/43)  
- Marked 11.2 as the only compatible version; 11.1.7 is no longer supported, as all live servers have updated. [#45](https://github.com/Raenore/Sippy-Cup/pull/45)  
- MSP-related code (addons like TRP, MRP, XRP, etc.) has been improved and simplified to work better and be less prone to errors. [#52](https://github.com/Raenore/Sippy-Cup/pull/52) and [#53](https://github.com/Raenore/Sippy-Cup/pull/53)  
- On login, reminders for missing popups or popups that will expire soon are now more robust and effective. [#52](https://github.com/Raenore/Sippy-Cup/pull/52)  
- The logic for toggling consumables in the settings has been improved. This may not be noticeable unless you have many consumables enabled at once. [#56](https://github.com/Raenore/Sippy-Cup/pull/56)  
- Updated the French translation with all recent changes (thanks to Solanya). The Russian translation remains outdated for now. [#60](https://github.com/Raenore/Sippy-Cup/pull/60)  

### Fixed  
- Resolved an issue caused by ignoring consumables through their reminder popup before the settings page had ever been opened. [#49](https://github.com/Raenore/Sippy-Cup/pull/49)  
- Fixed an issue where certain checkboxes, such as `Only when "In Character"`, could become stuck in a disabled state even when an MSP-compatible addon was loaded. [#51](https://github.com/Raenore/Sippy-Cup/pull/51)  
- Stack slider tooltip was not displaying the consumable name correctly; instead, it was showing the spell ID. [#52](https://github.com/Raenore/Sippy-Cup/pull/52)  
- Fixed potential skinning issues for ElvUI (if enabled) with the config menu. [#52](https://github.com/Raenore/Sippy-Cup/pull/52)  
- Fixed an issue where the settings window width could be smaller than the tabs it contained. [#54](https://github.com/Raenore/Sippy-Cup/pull/54)  

## [0.3.1] - 2025-08-06  
First bugfix patch targeting the major 0.3.0 rework release.  

### Added
- Added a popup reason enum. This is a technical addition that will aid future documentation. No user-facing changes ([#36](https://github.com/Raenore/Sippy-Cup/pull/36)).  
- Pre-expiration reminders for stackable items now correctly display the stack as one below the maximum (e.g., 9/10) when only one more item is needed to refresh the timer ([#37](https://github.com/Raenore/Sippy-Cup/pull/37)).   

### Changed
- Improved stack calculation logic to reduce incorrect stack size reporting in certain cases ([#37](https://github.com/Raenore/Sippy-Cup/pull/37)).  
- Renamed `auraTrackable` to `noAuraTrackable` for clarity. No user-facing changes ([#38](https://github.com/Raenore/Sippy-Cup/pull/38)).  
- Optimized several functions for minor performance gains. No user-facing changes ([#42](https://github.com/Raenore/Sippy-Cup/pull/42)).  

### Fixed
- The Alert Sound dropdown now correctly enables or disables based on the "Toggle Sound" checkbox ([#35](https://github.com/Raenore/Sippy-Cup/pull/35)).  
- The Alert Sound dropdown is now scrollable when it contains more than 20 items ([#35](https://github.com/Raenore/Sippy-Cup/pull/35)).  
- Fixed an issue where pre-expiration reminder popups would not trigger in some cases ([#39](https://github.com/Raenore/Sippy-Cup/pull/39)).  

## [0.3.0] - 2025-08-05  
This version might as well be a 1.0 release, as everything has been touched and reworked from the ground up.

### Added
- New config/settings page built from scratch, tailored to the addon's needs ([#31](https://github.com/Raenore/Sippy-Cup/pull/31)).  
- Fully rewritten custom popup system replacing StaticPopups, tentatively named *FlexiblePopups* ([#31](https://github.com/Raenore/Sippy-Cup/pull/31)).  
- **Insufficient Reminder**: Shows a popup when the user lacks enough of a tracked consumable to meet the desired stack count for the next refresh ([#31](https://github.com/Raenore/Sippy-Cup/pull/31)).  
- Flyway-style database patching system to safely rename and invalidate outdated SavedVariables ([#31](https://github.com/Raenore/Sippy-Cup/pull/31)).  
- Popups now support a **Bottom** position and will stack upward instead of downward ([#31](https://github.com/Raenore/Sippy-Cup/pull/31)).  
- Initial support for **Prism-type** consumables (e.g., Reflecting Prism, Projection Prism) ([#31](https://github.com/Raenore/Sippy-Cup/pull/31)).  
- Popup icons now show tooltips on hover, with support for count addons to quickly check item quantities ([#31](https://github.com/Raenore/Sippy-Cup/pull/31)).  
- Added multi-build support, allowing the addon to parse multiple client flavors and versions for compatibility ([#34](https://github.com/Raenore/Sippy-Cup/pull/34)).  

### Changed
- Updated TOC for Patch 11.2.0 ([#32](https://github.com/Raenore/Sippy-Cup/pull/32)).  
- Optimized MSP integration with no user-facing changes ([#31](https://github.com/Raenore/Sippy-Cup/pull/31)).  
- Item names are now fetched directly from the game instead of being hard-coded into the addon files, enabling automatic localization in all supported languages ([#31](https://github.com/Raenore/Sippy-Cup/pull/31)).  
- Sound alerts are now throttled to prevent spam when multiple popups trigger at once ([#31](https://github.com/Raenore/Sippy-Cup/pull/31)).  

### Fixed
- Addressed an issue caused by Blizzard renaming `editBox` to `EditBox` ([#32](https://github.com/Raenore/Sippy-Cup/pull/32)).  

### Removed
- Removed the popup icon toggle option, as new custom popups always display the item icon ([#31](https://github.com/Raenore/Sippy-Cup/pull/31)).  
- Removed several workarounds related to StaticPopups, including those for the Main Menu logout button and ElvUI’s AFK screen ([#31](https://github.com/Raenore/Sippy-Cup/pull/31)).  
- Removed Ace3 libraries and implemented lightweight custom alternatives, reducing the addon's size significantly ([#31](https://github.com/Raenore/Sippy-Cup/pull/31)).  

## [0.2.2] - 2025-06-24

### Fixed
- Fixed an issue regarding aura changes during loading screens (fixed in [#29](https://github.com/Raenore/Sippy-Cup/pull/29)).  
- Fixed rebuilding the AuraMap not checking instanceIDs thoroughly enough (fixed in [#29](https://github.com/Raenore/Sippy-Cup/pull/29)).  
- Fixed the MismatchDB check not accounting for changed instanceIDs on some zone changes (fixed in [#29](https://github.com/Raenore/Sippy-Cup/pull/29)).  

## [0.2.1] - 2025-06-23

### Added
- Allow pre-expiration reminders for some stackable consumables when they are at max stack (see [#27](https://github.com/Raenore/Sippy-Cup/pull/27)).  

## [0.2.0] - 2025-06-23

### Added
- Added pre-expiration reminders for consumables to alert users before consumables expire (see [#25](https://github.com/Raenore/Sippy-Cup/pull/25)).  
- Support for non-trackable consumables, allowing reminders to be used for non-aura items (see [#25](https://github.com/Raenore/Sippy-Cup/pull/25)).  
- MSP fix-up regarding toggling OOC/IC and some incorrect edge cases (see [#25](https://github.com/Raenore/Sippy-Cup/pull/25)).  
- Various enhancements to the consumable reminder and tracking system (see [#25](https://github.com/Raenore/Sippy-Cup/pull/25)).  

### Changed
- Update TOC for 11.1.7.  

### Fixed
- Fixed an issue in the Russian translation where the `IGNORE` GlobalString was mistakenly translated as well (fixed in [#23](https://github.com/Raenore/Sippy-Cup/pull/23)).  

## [0.1.2] - 2025-06-06

### Added
- Russian translation added thanks to [Hubbotu](https://github.com/Hubbotu), with proofreading by Lord_Papalus and another anonymous user on Discord (see [#21](https://github.com/Raenore/Sippy-Cup/pull/21) and [#22](https://github.com/Raenore/Sippy-Cup/pull/22)).  

### Fixed
- Fixed some errors in regards to the "In Character" integration not properly firing when it should (fixed in [#19](https://github.com/Raenore/Sippy-Cup/pull/19)).  

## [0.1.1] - 2025-06-05

### Added
- Added an option to display consumable popups only when you are flagged as “In Character” by a RP Profile addon (e.g., TRP, MRP, XRP). (see [#17](https://github.com/Raenore/Sippy-Cup/pull/17))  
- When a user goes "In Character", Sippy Cup will do a full check and show a popup for all enabled consumables that are either missing or the wrong stack count. (see [#18](https://github.com/Raenore/Sippy-Cup/pull/18))  

### Fixed
- Fixed an error where attempting to log out via the Main Menu, `/camp`, `/logout`, etc., would cause an error if a Sippy Cup popup was present (fixed in [#13](https://github.com/Raenore/Sippy-Cup/pull/13)).  
- Fixed the Pause MisMatch timer check so that it is paused during loading screens, preventing false consumable removals when teleporting (fixed in [#14](https://github.com/Raenore/Sippy-Cup/pull/14)).  

## [0.1.0] - 2025-05-31

### Added
- The whole project.  
