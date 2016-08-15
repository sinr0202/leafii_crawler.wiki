#[Parser Module](https://github.com/sinr0202/leafii_crawler/blob/master/crawler/parser.py)

##Introduction

A module to get information from the html of user sites'

## Functions in parser:

###[_strip_tags(str html)](https://github.com/sinr0202/leafii_crawler/blob/master/crawler/parser.py#L7)

Removes all the XML tags from the html text.

###[_is_number(str value)](https://github.com/sinr0202/leafii_crawler/blob/master/crawler/parser.py#L55)
 
Returns true if value is a number, false otherwise.

###[_number_composition(str word)](https://github.com/sinr0202/leafii_crawler/blob/master/crawler/parser.py#L29)

Checks how many characters are numbers in a word, to later filter out.


###[get_pdf_content()](https://github.com/sinr0202/leafii_crawler/blob/master/crawler/parser.py#L86)

Downloads the .pdf resume and parses it.


###[find_pdf()](https://github.com/sinr0202/leafii_crawler/blob/master/crawler/parser.py#L108)

Searches through the html for a pdf file.


###[find_skills()](https://github.com/sinr0202/leafii_crawler/blob/master/crawler/parser.py#L130)

Searches through the html and pdf for skills in a txt file.

###[get_html()](https://github.com/sinr0202/leafii_crawler/blob/master/crawler/parser.py#L145)

Returns a list of all the words in the html.


###[get_pdf()](https://github.com/sinr0202/leafii_crawler/blob/master/crawler/parser.py#L167)

Returns a list of all the words in the pdf.