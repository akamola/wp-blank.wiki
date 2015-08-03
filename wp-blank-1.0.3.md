# wp-blank 1.0.3

Release notes for wp-blank 1.0.3: Refactoring, small enhancements and corrections

- Rename the theme internally to `wp-blank` (former `Blank`)
- Add a new screenshot
- Add `blanktheme_support()` in the `functions.php` to (optionally) enable theme support features
- Enable all HTML5 theme support features
- Optimize the CSS of the Responsive Design setup based on [Bootstrap's grid](http://getbootstrap.com/css/#grid-options)
- Correct CSS for floating images and images with captions
- Replace the single CSS classes of comments from only `comment`to the dynamically generated CSS classes of WordPress
- Correct the comment for the footer sidebar in the `blanktheme_register_sidbars()` function
- Re-sort the functions in the `functions.php` by their name
- Add missing `@see` and `@since` infos in the `functions.php`
- Optimize parentheses in the `functions.php` for better readability