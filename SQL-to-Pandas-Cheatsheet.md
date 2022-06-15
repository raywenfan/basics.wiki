| SQL | Example | Pandas | Comments |
| ------- | ------------- | ------------- | --------- |
||<img width=10000/>| <img width=500/> | | 
| | `SELECT * FROM table`  | `table` | |
| LIMIT | `SELECT * FROM table LIMIT 0,10`  | `table[0:10]`  | |
| | `SELECT col1, col2 FROM table` | `table[['col1','col2']]` | |
| DISTINCT | `SELECT DISTINCT col1 FROM table` | `table[['col1']].drop_duplicates()` | |
| summary stats | `SELECT AVG(col1) FROM table` | `table['col1'].mean()` | works for SUM etc.|
| WHERE | `SELECT * FROM table WHERE col1 IS NULL` | `table[table["col1"].isnull()]` | |
|| `SELECT col2 FROM table WHERE col1 = 'hi'` | `table[['col2']][table.col1 == 'hi']` ||
| IN | `SELECT * FROM table WHERE col1 IN ('hi','bye')` | `table[table.col1.isin(['hi','bye'])]` ||
| | `SELECT * FROM table WHERE col1 BETWEEN 1 AND 10` | `table[(table['col1']>=1) & (table['col1']<=10)` ||
| LIKE | `SELECT * FROM table WHERE col1 LIKE 'Ch%'` | `table[table['col1'].str.startswith('Ch')]` | %es' == endswith <br> '%xx%' == contains|"
| JOIN | `SELECT * FROM table 1 A LEFT JOIN table2 B ON A.col1 = B.col2` | `pd.merge(table1,table2,how='left',left_on='col1',right_on='col2')` |pd.merge joins 2 tables only|
| ORDER BY | `SELECT * FROM table ORDER BY col1, col2` | `tables.sort_values(['col1','col2'])` |ascending = True|
|GROUP BY| `SELECT COUNT(*) AS COUNT FROM table GROUP BY col1` | `table.groupby("col1").agg({"Name": "count"}).rename(columns={"Name": "COUNT"})` | change .agg for SUM,MEAN etc|
|RANK| `SELECT *, RANK() OVER (ORDER BY col1 DESC) AS col1rank FROM table` | `table["col1rank"] = table.col1.rank(ascending=False)` |DENSE RANK -> method='dense' <br> PARTITION is groupby in pandas|
|UPDATE| `UPDATE table SET col1 = 0 where col1 = 4` | `table.loc[table.col1 == 4, 'col1'] = 0` ||
