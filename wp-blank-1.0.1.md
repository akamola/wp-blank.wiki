# wp-blank 1.0.1 

Release notes for wp-blank 1.0.1: Some small bug fixes and enhancements:

* Correct floating for images in the content by adding the classes `.alignleft` and `.alignright` into the default CSS
* Wrap the date and time elements inside the TIME tag in the article meta with SPAN tags and apply the CSS classes `.date` and `.time` for easier styling
* Show the link to comments in the article meta only when comments are open
* Display the comment link with custom markup to style the number separately (use CSS class `.count`)
* Correct the headline for search and tag pages and prepare them for l10n
* Rename the class for the HTTP error code on the error page `404.php` text from `.error404` to `.error`