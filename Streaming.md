## [DRAFT] Streaming based on FETCH mechanism. 

Function `read` returns some lazy-seq like object. It can be sent to `fetch` which acts like a forward-only cursor.

###  Api example:

`(fetch 5 (read connection "SELECT * FROM large_table"))`

### DB calls diagram:

![Fetch DB-calls diagram](https://github.com/IldarFatikhov/dojo.clj/blob/streaming/docs/fetch.png)