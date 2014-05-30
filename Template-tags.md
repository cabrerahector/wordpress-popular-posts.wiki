*Template tags* are custom WPP functions that can be integrated anywhere in your theme.

####wpp_get_mostpopular()

With the `wpp_get_mostpopular()` template tag you can embed the most popular posts of your blog on your site's sidebar (or anywhere else) without using a widget. Optionally, you can pass some parameters to this function to customize your popular posts (for a complete list of parameters, please go to *wp-admin > Settings > Wordpress Popular Posts > Parameters*).

**Warning:** other users have reported that using this template tag on PHP widgets such as [Linkable Title HTML and PHP widget](http://wordpress.org/extend/plugins/linkable-title-html-and-php-widget/) and others might not render the PHP code correctly, making the `wpp_get_mostpopular()` template tag fail and return "Sorry, no data so far". I suggest using it directly on your theme's sidebar.php file to avoid issues.


##### Usage:

Without any parameters, it will list the **most viewed posts** (up to 10) in the last 24 hours:

```
<?php
	if (function_exists('wpp_get_mostpopular'))
    	wpp_get_mostpopular();
?>
```

Using parameters:

```
<?php
	if (function_exists('wpp_get_mostpopular'))
    	wpp_get_mostpopular("range=weekly&order_by=comments");
?>
```

#### wpp_get_views()

The `wpp_get_views()` template tag retrieves the views count of a single post/page. It accepts two parameters: the *post ID* (required), and *time range* (optional). If *time range* isn't provided the function will retrieve the total amount of views, otherwise it'll return the number of views received within the selected time range.

##### Usage:

```
<?php
	if (function_exists('wpp_get_views')) 
    	echo wpp_get_views( get_the_ID() );
?>
```

```
<?php
	if (function_exists('wpp_get_views')) 
    	echo wpp_get_views( 15, 'weekly' );
?>
```