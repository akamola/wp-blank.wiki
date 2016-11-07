# How To Bootstrap-ify

Even if wp-blank is not a [Bootstrap](https://getbootstrap.com/) boilerplate theme by default, it is fairly easy to Bootstrap-ify it. Just follow this handy guide.

## Initial setup

1. Get wp-blank by cloning the GitHub repository or download it as ZIP.
2. [Get Bootstrap](https://getbootstrap.com/getting-started/) either by using a CDN like MaxCDN (recommended) or download it as ZIP and unzip it into the wp-blank theme directory.
3. Add the CSS of Bootstrap, `bootstrap.min.css`, into the `HEAD` in the `header.php`, just before the regular theme `style.css` (ca. line 22).
Now you can and should remove the `normalize.min.css` from the `style.css`, because Bootstrap already comes with it's own. Then you can also safely delete the `normalize.css` and `normalize.min.css` files from the theme.