## Exposed ports: 8000-8100

* J2E test environment- 8080
  Endpoint: 13.232.165.99:8080/CRUDJ2E
* node.js test environment- 8082
  Endpoint: get: 13.232.165.99:8080/hi
            get: 13.232.165.99:8082/tracks
* datacollector- 8001
  Endpoint: post: 13.232.165.99:8001/data/api
            body: {
	            "url" : "http://localhost:<agents_port>/agent007/port/44027"
                  } 
* syscopsignup- 8096
* loginservice- 8090