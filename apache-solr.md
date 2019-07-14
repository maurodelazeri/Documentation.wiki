https://lucene.apache.org/solr/guide/8_1/configsets-api.html

```
curl http://localhost:8983/solr/admin/configs?action=LIST
```

```
curl -X POST --header "Content-Type:application/octet-stream" --data-binary @_default_orderbooks.zip "http://localhost:8983/solr/admin/configs?action=UPLOAD&name=_zinnionOrderbooks"
curl -X POST --header "Content-Type:application/octet-stream" --data-binary @_default_trades.zip "http://localhost:8983/solr/admin/configs?action=UPLOAD&name=_zinnionTrades"
curl -X POST --header "Content-Type:application/octet-stream" --data-binary @_default_currencies.zip "http://localhost:8983/solr/admin/configs?action=UPLOAD&name=_zinnionCurrencies"
```

```
curl -v "http://localhost:8983/solr/admin/collections?action=CREATE&name=orderbooks&numShards=3&replicationFactor=1&maxShardsPerNode=1&collection.configName=_zinnionOrderbooks"
curl -v "http://localhost:8983/solr/admin/collections?action=CREATE&name=trades&numShards=3&replicationFactor=1&maxShardsPerNode=1&collection.configName=_zinnionTrades"
curl -v "http://localhost:8983/solr/admin/collections?action=CREATE&name=currencies&numShards=3&replicationFactor=1&maxShardsPerNode=1&collection.configName=_zinnionCurrencies"
```

```
curl -X DELETE http://localhost:8983/api/cluster/configs/_zinnionOrderbooks?omitHeader=true
```

https://lucene.apache.org/solr/guide/8_1/schema-api.html#schema-api
  
http://deeplearning.lipingyang.org/2017/05/13/apache-solr-schema-explained/

curl http://localhost:8983/solr/orderbooks/schema/fields

```
curl -X POST -H 'Content-type:application/json' --data-binary '{
  "add-field":{
     "name":"sell_by",
     "type":"pdate",
     "stored":true }
}' http://localhost:8983/solr/orderbooks/schema
```

### REMOVE ALL DATA FROM A COLLECTION

```
curl "http://localhost:8983/solr/currencies/update?commit=true" -H "Content-Type: text/xml" --data-binary '<delete><query>*:*</query></delete>'
```

```
curl -X POST -H 'Content-type:application/json' --data-binary '{
  "add-field":{
     "name":"sell_by",
     "type":"pdate",
     "stored":true }
}' http://localhost:8983/solr/orderbooks/schema
```

https://www.youtube.com/watch?v=kTNe3TaqFvo