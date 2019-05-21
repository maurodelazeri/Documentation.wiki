https://www.cockroachlabs.com/docs/stable/start-a-local-cluster.html

https://www.cockroachlabs.com/docs/stable/constraints.html


```
cockroach start --insecure --listen-addr=68.169.103.42

cockroach start \
--insecure \
--store=node2 \
--listen-addr=68.169.103.43:26258 \
--http-addr=68.169.103.43:8081 \
--join=68.169.103.42:26257


cockroach start \
--insecure \
--store=node3 \
--listen-addr=68.169.103.44:26259 \
--http-addr=68.169.103.44:8082 \
--join=68.169.103.42:26257
```