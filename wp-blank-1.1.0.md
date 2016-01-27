# wp-blank 1.1.0

Release notes for wp-blank 1.1.0: Simplifications, streamlining and corrections

- Change theme token for i18n, function prefix, etc. from `blanktheme` to `wpblank`
- Remove archive page template
- Changed ID of the header menu from `header` to `primary`
- Replace widget area in the header with a native menu (also see previous point)
- Use `is_home()` instead of `is_front_page()` on the page title and site name for correct page title and site name linking even without static frontpage
- Encapsulate seperator for tags "," with a `SPAN` with the class `sep`
- Fix JavaScripts placement: now placed at the end of the HTML file for better page performance
- Fix hooks of `add_action()` for menus and widget areas in the `functions.php`