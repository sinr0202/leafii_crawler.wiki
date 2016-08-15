#[Administer Module](https://github.com/sinr0202/leafii_crawler/blob/master/crawler/user_func.py)

##Introduction

A module to find user info, parse user sites, and empty the keyword database

##Functions in administer

###[get_all_urls()](https://github.com/sinr0202/leafii_crawler/blob/master/crawler/parser.py#L7)

Returns a list of all the urls users have submitted.

###[find_user_by_id(user_id)](https://github.com/sinr0202/leafii_crawler/blob/master/crawler/user_func.py#L13)

Returns user info given the user id.

###[find_user_by_email(email)](https://github.com/sinr0202/leafii_crawler/blob/master/crawler/user_func.py#L40)

Returns user info given the user email.

###[find_user_by_name(name)](https://github.com/sinr0202/leafii_crawler/blob/master/crawler/user_func.py#L67)

Returns a list of users info given a name.

###[parse_user_site(user_id)](https://github.com/sinr0202/leafii_crawler/blob/master/crawler/user_func.py#L126)

Parses a user's site given a user id.

###[parse_all_users()](https://github.com/sinr0202/leafii_crawler/blob/master/crawler/user_func.py#L238)

Parse the sites of all users in database.

###[delete_user_keywords(user_id)](https://github.com/sinr0202/leafii_crawler/blob/master/crawler/user_func.py#L264)

Deletes all the keywords of a user, given an id.

###[delete_all_keywords()](https://github.com/sinr0202/leafii_crawler/blob/master/crawler/user_func.py#L305)

Empties the keyword database for all users.

###[re_parse_all()](https://github.com/sinr0202/leafii_crawler/blob/master/crawler/user_func.py#L326)

Deletes the keywords database and parses all users sites.