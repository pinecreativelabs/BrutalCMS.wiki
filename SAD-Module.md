**SAD (System Admin Dashboard) Module**

This module allows for the configuration of system data. 

## General Settings
Configure general options to be used throughout the application.

### System Defaults
- **Sitename**: name of application
- **Mailer Address**: email address where system notificaitons will be sent to
- **Date Format**: format of all date variables
- **Timestamp Format**: format of all time variables
- **Default Theme**: theme to be applied on front-end
- **FAM Copy URL Mode**: specify whether a copied path is relative or absolute (full URL)

### Enabled Modules
Specify which modules will be loaded in BOS.

### Developer Resources
- **Developer Mode**: if enabled, uncompressed CSS and javascript resources will be loaded
- **Load jQuery**: enable to load jquery on front-end
- **Jquery Version**: specify version of jquery to load
- **Icon Library**: specify what icon library to load

### Access Restrictions
- **Account Registration**: enable BOS account registration 
- **Default Access Group**: specify which group new registrants will be placed into
- **Require Sitewide Login**: require login for entire front-end application
- **Age Restricted**: enabled age verification before viewing content
- **Minimum Age**: specify age a user must be before they can view content
- **Enable PageLock**: enable to prevent users from right-clicking on pages

### Cookie Consent
- **Mode**: Enable cookie consent. Set to *global* to apply it to all pages
- **Cookie Duration**: specify how long a cookie should be tracked
- **Colors**: specify colors of cookie consent bar


## System Pages
Configure settings for your application's system pages. 

### Error Pages
- **Mode**: set to *dynamic* for PHP-based error pages; set to *custom* for HTML error pages
- **403 Forbidden**
- **404 Not Found**
- **405 Method Not Allowed**
- **408 Request Timeout**
- **500 Internal Server Error**
- **502 Bad Gateway**
- **504 Gateway Timeout**

### Coming Soon
- **Redirect User Group**: specify who should be redirected to the Coming Soon page
- **Template**: select a template to be applied to Coming Soon page
- **Header Text**: Coming Soon header text
- **Body Text**: Coming Soon body text

### Maintenance Mode
- **Mode**: enable to redirect all users to Maintenance Mode page
- **Message**: text displayed on Maintenance Mode page

## SEO Settings
Configure default SEO tags and tracking codes.

### Default META Data
- **Meta Title**: Default title of application
- **Meta Description**: Default description of application
- **Enable Twitter Card**: Add Twitter meta data to page headers
- **Twiter Handle**: Twitter username
- **Twitter Image URL**: full URL path to image used for sharing a link on Twitter
- **Enable Open Graph Data**: add Facebook open graph data to page headers
- **Open Graph Image URL**: full URL path to image used for sharing a link on Facebook

### Tracking Codes
- **Mode**: *off* = disabled; *Google Analytics* = only GA tracking enabled; *third parties* = only third party tracking codes enabled; *all on* = all tracking codes enabled
- **Code Position**: place tracking codes in either header or footer