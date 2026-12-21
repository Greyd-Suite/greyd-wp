## 2.18.2 - 2026-12-21
**Improvements**
* Improved security of the editor, which no longer reads the list of installed plugins from the REST API to check whether a plugin is active. The Greyd Plugin can therefore close that list for users who are not allowed to manage plugins.

## 2.18.1 - 2026-05-28
**Bugfixes**
* Removed an unused CSS class that caused display issues in the editor.

## 2.18.0 - 2026-05-20
**Improvements**
* Updated the theme to meet the new accessibility-ready requirements.

## 2.17.0 - 2026-03-31
**Improvements**
* Improved Global Styles initialization sequence for better editor reliability (WP 7.x compatibility).
* Adjusted editor tools icon positioning.

## 2.16.2 - 2025-10-16
**Improvements**
* Pushed required wordpress version to 6.6

## 2.16.1 - 2025-08-21
**Improvements**
* Limited the theme dashboard changelog to the latest three entries to avoid massive loading times.

## 2.16.0 - 2025-04-22
**Bugfixes**
* Fixed a CSS selector
* Fixed a bug in the Greyd Global Styles that didn't allow opening some settings, throwing an error

## 2.15.0 - 2025-03-14
**Improvements**
* Improved definition of outline colors on links, buttons, etc
* Deprecated font sizes in Greyd Global Styles in favour of Core font sizes settings
* Improved an issue with orphaned http:// URLs in the font-family src attribute

**Bugfixes**
* Fixed styles in theme.json for alternate buttons
* Fixed label colors if they are in a group with a text color set
* Fixed an issue with custom breakpoints not being recognized

## 2.13.0 - 2025-01-29
**Improvements**
* Improved the site editor warning if no or too many main classes were found, added link to a help article
* Improved core and Greyd button styles

**Bugfixes**
* Fixed some small CSS issues.

## 2.11.1 - 2024-11-29
**Bugfixes**

* Remove lodash assignment in global scope to avoid issues with other scripts  

## 2.11.0 - 2024-11-21
**Bugfixes**

* Fixed a compatibility issue with the "Simply Schedule Appointments" plugin.  
* Fixed an issue with child themes using the deprecated "hover" key in theme.json

## 2.10.0 - 2024-10-30
**Improvements**

* As for specificity changes in WP 6.7, button styles need separate CSS for the editor preview

**Bugfixes**

* Fixed an issue with CSS selector specificity in theme.css
* Fixed an issue with a wrong selector for a site editor class

## 2.9.0 - 2024-10-01
**Improvements**

* Adjust dashboard changelog for newer format
* Improved rendering of submenues in navigation

**Bugfixes**

* Fixes translation loading issues
* Fixes missing CSS variables on input fields

## 2.8.0 - 2024-09-03
**Features**

* Added theme support for the new section stylings in groups and columns

**Improvements**

* Reworked translations
* New notification directky inside the editor, when a wp-template is not using a main-element

**Bugfixes**

* Fixed an issue not displaying gradients when a preset color was removed in the global styles

## 2.7.0 - 2024-07-30

**Improvements**

* Adjustments for compatibility with wordpress 6.6
* Improved navigation submenu CSS

**Bugfixes**

* Fixed too small iframe in template editing mode
* Fixed a problem with changelog in Greyd Dashboard page

## 2.6.0 - 2024-07-10
**Improvements**

* Theme JSON 3.0: Utilize new Features
* Conditional Content: Time-Based Live Conditions

**Bugfixes**

* Fixed some problems with wordings
* Single Post Content is not rendered as expected with ARMember Plugin
* Fixed some issues with the theme assets import/export
* Fixed an issue with the Dynamic Tag "number of posts"
* Fixed an compatibility issue with Gutenberg 18.3
* Fixed a javascript issue when a wp-template was included inside a dynamic template
 
## 2.5.0 - 2024-06-21
**Improvements**

* Added buttons focus outline
* Added uppercase & letter spacing as global styling option for greyd buttons

**Bugfixes**

* Fixed an issue with missing break points

## 2.4.1 - 2024-06-07
* Re-added index.php to prevent error when using child themes

## 2.4.0 - 2024-05-22
* Make Google and custom fonts deprecation notice always visible in Greyd Global Styles
* Updates to translation strings

## 2.3.3 - 2024-05-17
* Re-add GREYD_THEME_CONFIG variable
* Fix an issue with font declarations in theme.json

## 2.3.2 - 2024-05-13
* Update screenshot

## 2.3.1 - 2024-05-10
* Remove unneeded variable

## 2.3.0 - 2024-05-08
* Pattern updates
* Various fixes and improvements

## 2.2.0 - 2024-04-12
* Adding patterns

## 2.1.0 - 2024-03-12
* Improved theme asset handling when switching to a child theme

## 2.0 - 2024-02-15
* Release of the new Full Site Editing Theme
