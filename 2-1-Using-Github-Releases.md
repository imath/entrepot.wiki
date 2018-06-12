# Using GitHub Releases

## GitHub releases to archive your stable tags.

_Entrepôt_ is using the GitHub **releases** feature to perform installs and upgrades. So you'll need to use it and add each stable tag of your plugin as a new GitHub release. If you are not familiar with this, i advise you to read this [help resource](https://help.github.com/articles/creating-releases/).

NB: the description you will add to your release will be used by _Entrepôt_ when users will click on the on the "View version `tag` details" link of the "Plugins" WordPress Administration screen. I strongly advise you to write this description for each release.

## Binding the WordPress ready plugin's archive file to your release

Before publishing your GitHub release, make sure to create an archive of your plugin the way the WordPress plugins API expects it. The name of this archive must have the same name than the folder of your plugin in `/wp-content/plugins`. For instance, each release of the _Entrepôt_ plugin will contain a binded binary named `entrepot.zip`.

This zip file will be the one used by _Entrepôt_ to install and update your plugin. **Make sure to include it for each release**.