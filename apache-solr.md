Time Series

https://lucene.apache.org/solr/guide/7_5/time-series.html

```
solr create_core -c coinbasepro.trades.btc-usd

solr create_core -c trades
```

Field types

https://lucene.apache.org/solr/guide/8_1/field-types-included-with-solr.html

```
curl -X POST -H 'Content-Type: application/json' 'http://68.169.103.40:8983/solr/coinbasepro.trades.btc-usd/update/json/docs' --data-binary '
{
"id": "321295f4-99d9-11e9-a2a3-2a2ae2dbcce4"
"system_timestamp": "2014-11-06T10:34:47.123456Z",
"venue_timestamp": "2014-11-06T10:34:47.123456Z",
"price": 7834.23,
"volume": 22.32,
"side": "EXA"
}'

curl "http://68.169.103.40:8983/solr/coinbasepro.trades.btc-usd/update?commit=true" -H "Content-Type: text/xml" --data-binary "*:*"


curl -s "http://68.169.103.40:8983/solr/coinbasepro.trades.btc-usd/select?q=price:7834.23&rows=10&start=0&wt=json"


curl -X POST -H 'Content-type:application/json' --data-binary '{"add-copy-field" : {"source":"*","dest":"_text_"}}' http://68.169.103.40:8983/solr/coinbasepro.trades.btc-usd/schema

curl -X POST -H 'Content-type:application/json' --data-binary '{"add-field": {"name":"sabendos", "type":"text_general", "multiValued":false, "stored":true}}' http://68.169.103.40:8983/solr/coinbasepro.trades.btc-usd/schema

curl -X POST -H 'Content-type:application/json' --data-binary '{"add-field": {"name":"sabendos3", "type":"text_general", "multiValued":false, "stored":true},"add-field":{ "name":"sabendos2", "type":"text_general", "multiValued":false, "stored":true }}' http://68.169.103.40:8983/solr/coinbasepro.trades.btc-usd/schema
```