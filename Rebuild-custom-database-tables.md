The first step in the migration to custom database tables is to make sure the tables are created and empty. The order of running queries is important (some queries depend on other queries already being run).

# Step by Step
## Content Basics
* Run the `generate/inserts/wp_bbp_forums.sql` query.
* Run the `generate/inserts/wp_bbp_topics.sql` query.
* Run the `generate/inserts/wp_bbp_replies.sql` query.

## Engagements
* Run the `generate/inserts/wp_bbp_engaged_topics.sql` query.

## Replies
* Run the `generate/updates/wp_bbp_replies.sql` query.

## Topics
* Run the `generate/updates/wp_bbp_topics.sql` query.

## Forums
* Run the `generate/updates/wp_bbp_forums.sql` query.
* Now we need to run PHP code that will do some recursive updates to fill all the missing data.
* Run the `generate/updates/wp_bbp_forums_part_2.sql` query.

