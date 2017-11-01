## Making your plugin ready for the Entrepôt.

_Entrepôt_ is using a specific process to install and upgrade the plugin you wish to register. The easiest part of this process is to include in your plugin's main file header tags a new tag containing the URL to your plugin's GitHub repository. Below is the main plugin's file header tags of _Entrepôt_.

### A specific plugin header tag

```php
<?php
/**
 * Plugin Name: Entrepôt
 * Plugin URI: https://github.com/imath/entrepot/
 * Description: Une liste d'extensions gratuites hébergées sur GitHub.com.
 * Version: 1.0.0
 * Requires at least: 4.8
 * Tested up to: 4.8
 * License: GNU/GPL 2
 * Author: imath
 * Author URI: https://imathi.eu/
 * Text Domain: entrepot
 * Domain Path: /languages/
 * Network: True
 * GitHub Plugin URI: https://github.com/imath/entrepot/
 */
```

As you can see above the new tag to add is `GitHub Plugin URI:`. This tag is also used by the GitHub updater plugin, so people can always have the choice to use _Entrepôt_ or the [GitHub Updater](https://github.com/afragen/github-updater) plugin.

### GitHub releases to archive your stable tags.

_Entrepôt_ is using the GitHub **releases** feature to perform installs and upgrades. So you'll need to use it and add each stable tag of your plugin as a new GitHub release. If you are not familiar with this, i advise you to read this [help resource](https://help.github.com/articles/creating-releases/).

NB: the description you will add to your release will be used by _Entrepôt_ when users will click on the on the "View version `tag` details" link of the "Plugins" WordPress Administration screen. I strongly advise you to write this description for each release.

### Binding the WordPress ready plugin's archive file to your release

Before publishing your GitHub release, make sure to create an archive of your plugin the way the WordPress plugins API expects it. The name of this archive must have the same name than the folder of your plugin in `/wp-content/plugins`. For instance, each release of the _Entrepôt_ plugin will contain a binded binary named `entrepot.zip`.

This zip file will be the one used by _Entrepôt_ to install and update your plugin. **Make sure to include it for each release**.

## Registering to the Entrepôt

To register your plugin you simply need to submit a Pull Request on this repository to add a JSON file containing all the informations _Entrepôt_ will need to install and keep your plugin updated on users' WordPress sites.

This file will need to be added to the `/repositories` directory. The name of the JSON file needs to be the same as the slug parameter of the JSON object. For instance the _Entrepôt_ plugin is using `/repositories/entrepot.json` as the name for this file.

```js
{
	"name": "Entrepôt",
	"author": "imath",
	"slug": "entrepot",
	"icon": "https://raw.githubusercontent.com/imath/entrepot/master/icon.png",
	"tags": [
	  "plugins",
	  "repositories"
	],
	"country": "fr_FR",
	"releases": "https://github.com/imath/entrepot/releases",
	"issues": "https://github.com/imath/entrepot/issues",
	"description": {
		"en_US" : "Entrepôt, a list of free GitHub.com hosted plugins.",
		"fr_FR" : "Entrepôt, une liste d'extensions gratuites hébergées sur GitHub.com."
	},
	"README": "https://raw.githubusercontent.com/imath/entrepot/master/README.md",
	"urls": {
		"history": "https://raw.githubusercontent.com/imath/entrepot/master/CHANGELOG.md",
		"donate": "https://paypal.me/imath",
		"wiki": "https://github.com/imath/entrepot/wiki"
	}
}
```
### The `name`, `author`, `slug`, `releases` and `issues` properties

These properties are required. They will be used in your plugin's card in the _Entrepôt_ tab of the "Add Plugins" Administration screen.

#### The `author` property

It needs to be your GitHub username e.g. `https://github.com/{username}/{repository}`.

### The `description` property

It will be used in your plugin's card in the _Entrepôt_ tab of the "Add Plugins" Administration screen. This is required. You need to include at least the american (`en_US`) version of the description of your plugin.

### The `icon` property

It will be used in your plugin's card in the _Entrepôt_ tab of the "Add Plugins" Administration screen. This is optional. If not set, a default icon will be used.

### The `tags` property

Unused for now. Depending on the popularity of the _Entrepôt_ and the number of registered plugins, filtering plugins by tags will be implemented.

### The `README` property

Optional (but advised!). Used when a user clicks on the "View details" link of the plugin's row into the "Plugins" Administration screen, or when the user clicks on the "More details" link of the plugin's card into the _Entrepôt_ tab of the "Add Plugins" Administration screen

### The `dependencies` property

Optionnal. Introduced in **version 1.1.0**. This property allows you to display the plugin dependencies of your plugin. It's an array of objects where the object key is the name of the function that needs to be available for your plugin to run. The value is the plugin name of your dependency. You can have more than one dependency. For instance here is the `dependencies` parameter of the BP Idea Stream plugin:

```js
"dependencies": [
	{ "bp_get_displayed_user": "BuddyPress 2.6+" },
	{ "wp_idea_stream_upgrade_to_2_4": "WP Idea Stream 2.4+" }
],
```

### The `urls` property

Optional. Introduced in **version 1.2.0**. This property allows you to display more links into the modal that pops when a user clicks on the "View details" link of the plugin's row into the "Plugins" Administration screen, or when the user clicks on the "More details" link of the plugin's card into the _Entrepôt_ tab of the "Add Plugins" Administration screen. You can now include a link to the CHANGELOG.md, a donate link, and a link to the Wiki of your repository.