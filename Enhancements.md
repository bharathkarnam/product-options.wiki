Welcome to the product-options wiki!
Enhancements:
1. Use 3 legged oauth2 for PUT, POST and DELETE operation
2. Use distributed "Redis" instead of sqlite.
3. Product eviction, update and insertion should only happen from consumer by listening to various topics and update redis.
4. Use circuit breakers
5. Dynamic configs from github using a config microservice - use spring cloud
6. Externalise app.prop using helm charts deployment.yaml (to host in k8's)
7. Use cors for blocking unwanted traffic
8. If exposing to outside world, we should implement what https://redsky.target.com/redsky_aggregations/v1/web/plp_client_v1?key=ff457966e64d5e877fdbad070f276d18ecec4a01&tcins=54579324&pricing_store_id=3991 , this can run without any auth tokens, hence only GET should be exposed.
9. If the traffic is very high, we can use non blocking arc with the help of vertex or migrate to micronaut or golang.
10. Need to write a proper Dockerfile, this version is not sufficient to run, it requires to update keystore inside container.

**Proposed Arc**
![](https://github.com/bharathkarnam/product-options/blob/master/img/c4.jpg)