> still adding additional comments as I learn, comments welcome :)

## random stuff

COALESCE(val1, val2, ...., val_n) -> returns first non-null value. useful in updating null values eg. COALESCE(value,value_if_null)


## Fulltext Search in (Postgre)SQL

Example 1x1 table: `col_with_strings = 'a random sentence with words, and more words'` <br/>
_Qn: How many times does the word 'words' and 'sentence' appear?_

`SELECT 'words' as word, count(*)  FROM table` <br/>
`WHERE col_with_strings LIKE '% words %'` <br/>
`UNION` <br/>
`SELECT 'sentence' as word, count(*)  FROM table` <br/>
`WHERE col_with_strings LIKE '% sentence %'` <br/>
OR <br/>
`SELECT 'words', SUM(CASE WHEN col_with_strings LIKE '% words %' then 1 else 0 end)  FROM table` <br/>
`UNION` <br/>
`SELECT 'sentence', SUM(CASE WHEN col_with_strings LIKE '% sentence %' then 1 else 0 end)  FROM table` <br/>

| word | count |
| ------- | ------------- | 
words | 1 | 2
sentence | 1 | 1

Not ideal if we want to count many words. Thankfully PostgreSQL has some functions that can help:

`SELECT * FROM ts_stat('SELECT to_tsvector(col_with_strings) FROM table')` <br/>
`WHERE word LIKE 'words' OR word LIKE 'sentence'`

| word | ndoc | nentry |
| ------- | ------------- | ------------- | 
words | 1 | 2
sentence | 1 | 1

Notice how we can remove `%` in our query.

### to_tsvector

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