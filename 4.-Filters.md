[Filters hooks](http://code.tutsplus.com/articles/the-beginners-guide-to-wordpress-actions-and-filters--wp-27373) are one of the most versatile and useful features that Wordpress has to offer. It allows maximum flexibility when it comes to modifying stuff, be it a theme, a plugin and even Wordpress itself.

_Wordpress Popular Posts_ takes advantage of this feature to let you modify the default HTML output so it matches your specific needs.

At the moment, WPP offers the following filter hooks:

### wpp_custom_html

With *wpp_custom_html* you get full control of the HTML output. This filter receives two parameters:

- $mostpopular, an array of popular posts objects.
- $instance, an array of options from the widget/shortcode/template tag.

Keep in mind that the data you'll receive depends on what options you have enabled/disabled in the widget/shortcode/template tag.

Here's an example:

```php
/*
 * Gets the excerpt using the post ID outside the loop.
 *
 * @author		Withers David
 * @link		http://uplifted.net/programming/wordpress-get-the-excerpt-automatically-using-the-post-id-outside-of-the-loop/
 * @param		int	$post_id
 * @return		string
 */
function get_excerpt_by_id($post_id){
	$the_post = get_post($post_id); //Gets post ID
	$the_excerpt = $the_post->post_content; //Gets post_content to be used as a basis for the excerpt
	$excerpt_length = 35; //Sets excerpt length by word count
	$the_excerpt = strip_tags(strip_shortcodes($the_excerpt)); //Strips tags and images
	$words = explode(' ', $the_excerpt, $excerpt_length + 1);
	
	if (count($words) > $excerpt_length) :
		array_pop($words);
		array_push($words, '...');
		$the_excerpt = implode(' ', $words);
	endif;
	
	$the_excerpt = '<p>' . $the_excerpt . '</p>';
	return $the_excerpt;
}

/*
 * Display a bigger thumbnail and the excerpt for the first post only, then do the regular output
 *
 * @param	array	$mostpopular
 * @param	array	$instance
 * @return	string
 */
function my_custom_popular_posts_html_list( $mostpopular, $instance ){
	$counter = 0;
	
	$output = '<ul class="wpp-list">';	
	
	foreach( $mostpopular as $popular ) {
		// Different output for the first post: show different thumbnail and post excerpt (summary)
		if ( 0 == $counter ) {
			$excerpt = get_excerpt_by_id( $popular->id );
			$custom_thumbnail = get_the_post_thumbnail( $popular->id, array(300, 200), array('alt' => esc_attr($popular->title), 'title' => esc_attr($popular->title)) );
			$output .= "<li>{$custom_thumbnail} <a href=\"" . get_the_permalink( $popular->id ) . "\" title=\"" . esc_attr($popular->title) . "\">{$popular->title}</a> <span class=\"wpp-stats\">{$popular->pageviews} reads</span> {$excerpt}</li>" . "\n";
		} else { // Regular output
			$output .= "<li><a href=\"" . get_the_permalink( $popular->id ) . "\" title=\"" . esc_attr($popular->title) . "\">{$popular->title}</a> <span class=\"wpp-stats\">{$popular->pageviews} reads</span></li>" . "\n";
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

Keep in mind that the data you'll receive depends on what options you have enabled/disabled in the widget/shortcode/template tag.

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