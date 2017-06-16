Neo4j install problem
1) must in root mode (sudo su)

not work 1)without search 2)with -H "Accept:application/json"

JSON object for single movie with cast

$ curl -H "Accept:application/json" \
  http://localhost:4000/movies/findByTitle?title=The%20Matrix

list of JSON objects for movie search results

$ curl -H "Accept:application/json" \
  http://localhost:4000/movies/findByTitleContaining?title=matrix

JSON object for the whole graph viz (nodes, links - arrays)

$ curl -H "Accept:application/json" \
  http://localhost:4000/movies/graph?limit=100

work with /search

// JSON object for single movie with cast
curl http://localhost:8080/movies/search/findByTitle?title=The%20Matrix

// list of JSON objects for movie search results
curl http://localhost:8080/movies/search/findByTitleLike?title=matrix

// JSON object for whole graph viz (nodes, links - arrays)
curl http://localhost:8080/graph

http://twmw.ddns.net:4000/movies/search/findByTitle?title=The%20Matrix

http://localhost:4000/movies/search/findByTitleContaining?title=matrix

