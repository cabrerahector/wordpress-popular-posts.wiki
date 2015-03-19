WordPress Popular Posts has been built with efficiency in mind. However there are some circumstances that might affect its performance, such as:

- High traffic sites
- Presence of other database-intensive plugins on your site
- etc.

To help reduce the load on your server, WPP offers the following features:

## Data Sampling

From version 3.2.0, WordPress Popular Posts introduces **Data Sampling** - a feature that allows the plugin to track only subset of your traffic and report on the tendencies detected in that sample set.

#####_Why would I want WPP to store only a subset of my traffic instead of the whole thing?_

As you may know already, WPP stores every single visit you get on the database. For small / medium sites this is OK, but on high-traffic sites this may cause performance issues (and even a database lockdown if you get a lot of visits).

#####_How does Data Sampling work?_

Every time someone visits one of your posts / pages, WPP will generate random number between 1 and _N_, being _N_ the sample rate. If the random number turns out to be 1, then the views count of that post / page will be incremented by _N_.

The general idea is that in theory it should take _N_ tries to hit number 1 (the probability of that is 1/_N_). In the long run, it'll increase the views count value by 1 for each visit without constantly querying the database.

#####_But wouldn't that have an impact on the accuracy of the statistics?_

Yes, the count may be off at first but the more visits that come through the more accurate this will be overall. It's a tradeoff between accuracy and performance.

I made it possible to adjust the sample rate from the admin section (default is _100_). For sites with low / medium traffic, you should lower the sample rate: the lower its value is the more accurate the views count would be, but it'll also mean increasing the frequency of database writes by the plugin so you have to be cautious about it. If your site gets a lot of visitors, please use common sense and keep the sampling rate as high as possible.

Make sure to experiment with the sample rate value (I wouldn't recommend changing it too often though, that might mess up the statistics).

#####_How do I enable / disable Data Sampling?_

Go to _Settings > WordPress Popular Posts > Tools_, under the _Data_ section you'll find the Data Sampling option.

***

## Caching

WPP has its own caching mechanism based on WordPress' [Transients](http://codex.wordpress.org/Transients_API).

Basically, WPP stores the resulting data from each query in the database for a limited amount of time (configurable via _Settings > WordPress Popular Posts > Tools_). During this time WPP will use the cached data, reducing greatly the number of queries needed to build the popular list every time the widget is loaded on your pages. Once the cached data expires, WPP will regenerate the transient.

#####_How do I enable / disable WPP's cache?_

Go to _Settings > WordPress Popular Posts > Tools_, under the _Data_ section you'll find the 
_WPP Cache Expiry Policy_ option.

#####_Are there any disadvantages to having this option enabled?_

There's only one: the popular list won't be updated on the fly. When someone checks any of your posts & pages, WPP will use the cached data while it's still valid which might not reflect the current numbers. Once it expires, WPP will refresh the listing and create a new transient.

It's more like a _trade-off_: WPP will be able to read the database faster, at the expense of not being able to update the popular listing _live_.

#####_Does this affect the Stats dashboard?_

No. The Stats dashboard will always show live statistics. The caching feature only affects the WPP widget / [wpp_get_mostpopular()](https://github.com/cabrerahector/wordpress-popular-posts/wiki/2.-Template-tags#wpp_get_mostpopular) template tag / [[wpp] shortcode](https://github.com/cabrerahector/wordpress-popular-posts/wiki/1.-Using-WPP-on-posts-&-pages) on your site.