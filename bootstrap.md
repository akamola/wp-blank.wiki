# How To Bootstrap-ify

Even if wp-blank is not a [Bootstrap](https://getbootstrap.com/) boilerplate theme by default, it is fairly easy to Bootstrap-ify it. Just follow this handy guide.

## Initial setup

1. Get wp-blank by cloning the GitHub repository or download it as ZIP.
2. [Get Bootstrap](https://getbootstrap.com/getting-started/) either by using a CDN like MaxCDN (recommended) or download it as ZIP and unzip it into the wp-blank theme directory.
3. Add the CSS of Bootstrap, `bootstrap.min.css`, into the `HEAD` in the `header.php`, just before the regular theme `style.css` (ca. line 22).  
Now you can and should remove the `normalize.min.css` from the `style.css`, because Bootstrap already comes with it's own. Then you can also safely delete the `normalize.css` and `normalize.min.css` files from the theme.  
4. Add the Bootstrap JavaScript by adding it to the WordPress JavaScript include queue for the best performance: Open the `functions.php` and look for the function `wpblank_js()` (ca. line 74), copy the complete `wp_enqueue_script()` and insert it above the current `wp_enqueue_script()`. Now you only need to add the link to the `bootstrap.min.js` and change the `$handle`.

Your modified `wp_enqueue_script()` might now look something like this:

	wp_enqueue_script(
		$handle = 'bootstrap',
		$src = 'https://maxcdn.bootstrapcdn.com/bootstrap/3.3.7/js/bootstrap.min.js',
		array( 'jquery' ),
		$ver = false,
		$in_footer = true
	);

That's it. wp-blank is now Bootstrap-ified and ready for the [Grid](https://getbootstrap.com/css/#grid).