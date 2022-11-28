## Fulltext Search in (Postgre)SQL


### to_tsvector
> https://www.postgresql.org/docs/current/textsearch-features.html <br/> 
> still adding additional comments as I learn, comments welcome :)

`SELECT to_tsvector(col_with_strings) FROM table`

Returns the location of each word, including duplicates. If input is a string, the output is a 'dict-like' string. If input is a column:varchar, the output is a column with 'dict-like' string in each element.

Example: `col_with_strings = 'a random sentence with words, and more words'` <br/> 
Returns: `'a':1 'and':6 'more':7 'random':2 'sentence':3 'with':4 'words':5,8`

> (yet to confirm) <br/> 
> to_tsvector(_\_language\__,text) will normalise words into the language selected, with default set in installation <br/>
> _what is this:_ to_tsvector removes common terms like 'the' 'and' 'or' <br/>
> _credits: https://www.compose.com/articles/mastering-postgresql-tools-full-text-search-and-phrase-search/_

### ts_stat

`ts_stat('SELECT to_tsvector(col_with_strings) FROM table')`

Input: ts_vector **_with quotation marks_** <br/>
> you can escape nested quotation marks with **another** quotation mark

Returns: "word" - list of words, "ndoc" - # rows/documents with string containing said word, "nentry" - count of said word in entire column


Example: `ts_stat('SELECT to_tsvector(''a random sentence with words, and more words'')')` <br/>
Returns: 

| word | ndoc | nentry |
| ------- | ------------- | ------------- | 
words | 1 | 2
with | 1 | 1
sentence | 1 | 1
random | 1 | 1
more | 1 | 1
and | 1 | 1
a | 1 | 1

Once we have knowledge of to_tsvector and ts_stat, we can easily count the number of words we want:

`SELECT *  FROM ts_stat('SELECT to_tsvector(col_with_strings) FROM table')` <br/>
`WHERE word ILIKE 'words' OR word ILIKE 'sentence'`

| word | ndoc | nentry |
| ------- | ------------- | ------------- | 
words | 1 | 2
sentence | 1 | 1