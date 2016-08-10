#[Parser Module](https://github.com/sinr0202/leafii_crawler/blob/master/crawler/parser.py)

##Introduction

A module to edit and sort the word_count database with words parsed from the html of user sites'

## Functions in parser:

```
get_all_urls()
```
Returns a list of all the urls users have submitted.

```
insert_word(str word)
```
 Inserts a word into the database with a count of zero, and returns true, unless it already exists, in which case it returns false.

```
increment_word(str word)
```
 Adds one to the total number of a word unless it doesn't exist in the database, in which case it adds it, with an initial count of 1, returning an integer of it's count.


```
count_total_words()
```
Counts the total number of words in the database and returns an integer value.

```
count_distinct_words()
```
Counts the number of distinct words in the database which have appeared at least once, and returns an integer value.

```
average_count()
```
Calculates the average number of repititions a words has in the database and returns an integer value.

```
std_count()
```
Calculates the standard deviation of the number of repititions a words has in the database and returns an integer value.

```
calculate_keywords()
```
Returns a list of all the keywords in the database which are less than 0.8414 standard deviations above the mean (bottom 80%)