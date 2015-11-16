![Main Options of hiWeb Core plugin](https://github.com/hiweb-moscow/hiweb-core/blob/1.4.x.x/screenshot-1.png)
On the main panel of the plugin settings you will see the following settings, which provide some handy features.

## Site migration

http://www.youtube.com/watch?v=j1mSDPV9MZ4

The function that simplifies the transfer of the site to a new hosting service (change of location on the server). It automatically re-creates the URL in a database MySQL.

Automatically change the base URL of your site, if the path to the base directory has changed.

To migrate a site, move all the files and the site database to a new server. This function automatically replaces and updates the site URL and quick links to posts/pages.

## Admin-menu items
Option | Descriptions
---|---
Appearance → Menus | Adds an item in the admin menu to edit menu in the template. Just display the item directly in the admin panel
Appearance → Widgets | Adds an item in the admin menu to edit widgets in a template. Just display the item directly in the admin panel
Admin menu → Options | Adds an item in the admin menu to edit the basic settings WordPress. Just display the item directly in the admin panel.

## Posts/Pages editor
Option | Descriptions
---|---
Posts → Use custome title | Enable set custom title for post/page. Use in PHP teplate that: `<?php the_title(); ?`
Posts → Исключать перечисленные ниже типы записей | Check this box to the following types of records are not used custom titlos, in turn, all others will use it.
Posts → Типы записей, связанные с кастомным титлом | Select the types of positions in which you need to install or not to install a custom title
Posts → Thumbnails support | Enable support upload thumbnail for post/page
Posts → Support extend post types | Enable support all types of posts [More...](https://codex.wordpress.org/Post_Formats)

## Symbols convert
Option | Descriptions
---|---
Convert file names to latin-symbols | Convert Cyrillic and other invalid characters in the name of the downloadable files in the letters.
URL Conversion | Convert Cyrillic and other illegal characters of URL posts and pages in Latin letters.

## Others WP settings
Option | Descriptions
---|---
Plugins → Displays the path to the PHP file | Adds informative line of the file for each of the plug-ins.
Tag `<BASE>` | Indicate in the header tag `<BASE>`, indicating the root of the site. [More...](http://www.w3schools.com/tags/tag_base.asp)
Script for all pages of site | Script for all pages of site, exclude admin panel. This script will be displayed in the footer. Use this field to enter the JavaScript, which should be placed on all pages of the site except the admin panel, for example: Google Analytics, Yandeks.Metrika


### Do not forget to click "Save Changes"!