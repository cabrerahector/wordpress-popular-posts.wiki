[Filters hooks](http://code.tutsplus.com/articles/the-beginners-guide-to-wordpress-actions-and-filters--wp-27373) are one of the most versatile and useful features that Wordpress has to offer. It allows maximum flexibility when it comes to modifying stuff, be it a theme, a plugin and even Wordpress itself.

_Wordpress Popular Posts_ takes advantage of this feature to let you modify the default HTML output so it matches your specific needs.

At the moment, WPP offers the following filter hooks:

### wpp_custom_html

With *wpp_custom_html* you get full control of the HTML output. This filter receives two parameters:

- $mostpopular, an array of popular posts objects.
- $instance, an array of options from the widget/shortcode/template tag.

Here's an example:

```php
/*
 * Display a bigger thumbnail and the excerpt for the first post only, then do the regular output
 */
function my_custom_popular_posts_html_list( $mostpopular, $instance ){
	$counter = 0;
	
	$output = '<ul class="wpp-list">';	
	
	foreach( $mostpopular as $popular ) {
		// Different output for the first post: show different thumbnail and post excerpt (summary)
		if ( 0 == $counter ) {
			$custom_thumbnail = get_the_post_thumbnail( $popular->id, array(300, 200), array('alt' => esc_attr($popular->text_title), 'title' => esc_attr($popular->text_title)) );
			$output .= "<li>{$custom_thumbnail} {$popular->title} {$popular->stats} {$popular->summary}</li>" . "\n";
		} else { // Regular output
			$output .= "<li>{$popular->img} {$popular->title} {$popular->stats}</li>" . "\n";
		}
	
		$counter++;
	}
	
	$output .= '</ul>';
	
	return $output;
}
add_filter( 'wpp_custom_html', 'my_custom_popular_posts_html_list', 10, 2 );
```

### wpp_post

Unlike *wpp_custom_html*, this filter only changes the output of each single post (instead of the entire list). It receives three parameters:

- *$content*, the original single post HTML output (just in case you only need to append extra markup to the original one).
- *$p*, the single post object.
- *$instance*, an array of options from the widget/shortcode/template tag.

Here's an example:

```php
/*
 * Display the title and the publish date
 */
function my_custom_single_popular_post( $content, $p, $instance ){	
	$output = '<li><a href="' . get_the_permalink($p->id) . '" class="my-custom-title-class" title="' . esc_attr($p->title) . '">' . $p->title . '</a> <div class="my-custom-date-class">' . date( 'Y-m-d', strtotime($p->date) ) . '</div></li>';	
	return $output;
}
add_filter( 'wpp_post', 'my_custom_single_popular_post', 10, 3 );
```