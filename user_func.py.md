#User Functions

##Introduction

A module to find user info, parse user sites, and empty the keyword database

##Functions in user_func

```
find_user_by_id(user_id)
```
Returns user info given the user id.
```
find_user_by_email(email)
```
Returns user info given the user email.
```
find_user_by_name(name)
```
Returns a list of users info given a name.
```
parse_user_site(user_id)
```
Parses a user's site given a user id.
```
parse_all_users()
```
Parse the sites of all users in database.
```
delete_user_keywords(user_id)
```
Deletes all the keywords of a user, given an id.
```
delete_all_keywords()
```
Empties the keyword database for all users.
```
re_parse_all()
```
Deletes the keywords database and parses all users sites.




