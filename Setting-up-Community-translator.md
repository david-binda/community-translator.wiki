## For GlotPress as a WordPress plugin

### Installation
- Install WordPress
- Install [GlotPress as a WordPress plugin](https://github.com/GlotPress/GlotPress-WP)
- Install [Extended Api Plugins for GlotPress as a WordPress plugin](https://github.com/david-binda/gp-extended-api-plugins)

### Configure GlotPress
- Create a new project in GlotPress with `wp` as a slug for WordPress core (GlotPress lives on yourdomain.com/glotpress/)
- Import the official WordPress' .po file ( https://make.wordpress.org/polyglots/handbook/tools/poedit/#download-the-official-wordpress-pot-file ) to your project
- Create new language with appropriate ISO code ( must match `$locale` mentioned in next steps )

### Configure Community Translator

There is no GUI yet, let's make our hands dirty:

- Modify approriate settings: https://github.com/zaantar/community-translator/blob/plugin/community-translator.php#L77,L83

 - Set `$url` to url of our site and append `/glotpress` to it.
 - Set `$locale` to match your language locale project in GlotPress

