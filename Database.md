The database is stored in a cache directory in the Nvimboat plugin installation as *cache.db*.
Deinstallation of the plugin might delete the database.

# Differences to newsboat

The database schema is directly copied from newsboat to ensure easy migration to or from Nvimboat.
But there are differences from how Nvimboat interacts with it:

- There is currently no vacuuming of feeds and articles.
This results in Nvimboat always showing all feeds even if you have deleted it from your plugin configuration.
Implementing this feature is currently a low priority, so if you want to get rid of unwanted entires then you have to either do it manually or use newsboat for that.
Deleting selected articles so they don't show up anymore is however working by setting the *delted* flag.
- Only the tables *rss_feed* and *rss_item* are actually used.
I am not sure even newsboat really uses the other tables like *google_replay* since I have always found them empty.
- The database is not locked to only one Nvimboat instance, so be careful of running multiple times, as there are not many safeguards against concurrent writes.
However the database is always treated as the source of truth for any page actions you perform like selecting a feed or showing the main menu.
- The column *etag* is ignored by the default reloader.

# Important columns

If you want to write your own reloader then you should specify values for the columns under the tables:

- rss_feed
    - rssurl
    - url
    - title
- rss_item
    - guid
	- title
	- author
	- url
	- feedurl
	- pubDate
	- content
	- unread
	- content_mime_type

The column *feedurl* is used to find the corresponding feed.
