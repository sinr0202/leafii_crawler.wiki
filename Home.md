# [Leafii Web Crawler](https://github.com/sinr0202/leafii_crawler)

##Starting Up The Crawler

To use the module, you must have python virtualenv:

```
$ sudo apt-get install python-pip  # for debian/ubuntu
$ sudo pacman -S python-pip # for arch
```

Download & cd to directory:

```
$ git clone git@github.com:sinr0202/leafii_crawler
$ cd leafii_crawler
```

Activate the virtualenv

```
$ source ./bin/activate
```

Install the required modules

```
$ sudo pip install -r requirements.txt
```

## How to use API:

To use the crawler to parse localhost database:

```bash
$ python crawler/createSearchables.py
$ python crawler/testDB.py
```

***Note***: Whenever you are running the parser more than once, make sure to remove the
            collections: keywords_coll, skill_coll, degree_coll, in your terminal before
            running again. Otherwise, you will have duplicate keys in the database


***Note***: If you are running Windows, grab the .tar or .zip files, and extract the folder
			containing the .py files for the library, into wherever you installed Python.
			Find the folder called, "site-packages", and just extract the folder in there

#[Parser Module](https://github.com/sinr0202/leafii_crawler/blob/master/crawler/parser.py)

##Introduction

A module to edit and sort the word_count database with words parsed from the html of user sites'

## Functions in parser:

###[get_all_urls()](https://github.com/sinr0202/leafii_crawler/blob/master/crawler/parser.py#L7)

Returns a list of all the urls users have submitted.


###[insert_word(str word)](https://github.com/sinr0202/leafii_crawler/blob/master/crawler/parser.py#L29)

 Inserts a word into the database with a count of zero, and returns true, unless it already exists, in which case it returns false.


###[increment_word(str word)](https://github.com/sinr0202/leafii_crawler/blob/master/crawler/parser.py#L55)
 
Adds one to the total number of a word unless it doesn't exist in the database, in which case it adds it, with an initial count of 1, returning an integer of it's count.



###[count_total_words()](https://github.com/sinr0202/leafii_crawler/blob/master/crawler/parser.py#L86)

Counts the total number of words in the database and returns an integer value.


###[count_distinct_words()](https://github.com/sinr0202/leafii_crawler/blob/master/crawler/parser.py#L108)

Counts the number of distinct words in the database which have appeared at least once, and returns an integer value.


###[average_count()](https://github.com/sinr0202/leafii_crawler/blob/master/crawler/parser.py#L130)

Calculates the average number of repititions a words has in the database and returns an integer value.


###[std_count()](https://github.com/sinr0202/leafii_crawler/blob/master/crawler/parser.py#L145)

Calculates the standard deviation of the number of repititions a words has in the database and returns an integer value.

###[calculate_keywords()](https://github.com/sinr0202/leafii_crawler/blob/master/crawler/parser.py#L167)

Returns a list of all the keywords in the database which are less than 0.8414 standard deviations above the mean (bottom 80%)

#[User Functions Module](https://github.com/sinr0202/leafii_crawler/blob/master/crawler/user_func.py)

##Introduction

A module to find user info, parse user sites, and empty the keyword database

##Functions in user_func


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




