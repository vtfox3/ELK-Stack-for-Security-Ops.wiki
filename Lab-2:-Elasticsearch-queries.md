1. View current indexes in elasticsearch 
```
curl -XGET 'localhost:9200/_cat/indices?v&pretty'
```
2. create http packets to create HTTP packets to send POSTS and PUTS to elasticsearch
```
curl -XPOST 'localhost:9200/logs/my_app' -H 'Content-Type: application/json' -d'
{
	"timestamp": "2018-01-24 12:34:56",
	"message": "User logged in",
	"user_id": 4,
	"admin": false
}
'
curl -X PUT 'localhost:9200/app/users/4' -H 'Content-Type: application/json' -d '
{
  "id": 4,
  "username": "john",
  "last_login": "2018-01-25 12:34:56"
}
'
```
3. review the list of indices 
```
curl -XGET 'localhost:9200/_cat/indices?v&pretty'
```
4. start searching and analyzing
```
curl -XGET 'localhost:9200/app/users/4?pretty'
```
5. use GET to do searches calling the "_search" endpoint
```
curl -XGET 'localhost:9200/_search?q=logged'
{"took":173,"timed_out":false,"_shards":{"total":16,"successful":16,"skipped":0,"failed":0},"hits":{"total":1,"max_score":0.2876821,"hits":[{"_index":"logs","_type":"my_app","_id":"ZsWdJ2EBir6MIbMWSMyF","_score":0.2876821,"_source":
{
    "timestamp": "2018-01-24 12:34:56",
    "message": "User logged in",
    "user_id": 4,
    "admin": false
}
}]}}
```
Breakdown of the above:

* took: The time in milliseconds the search took
* timed_out: If the search timed out
* _shards: The number of Lucene shards searched, and their success and failure rates
* hits: The actual results, along with meta information for the results











