I'm not sure if we can say that Zipkin is a microservice, but it is a docker container application, and it is extremely useful in a microservices project.

Zipkin uses the docker hub image openzipkin/zipkin.

What Zipkin does is very straight forward. It traces all the routes of a particular request. On the 9411 port we have a simple user interface that shows as all the requests incoming in every microservice. By clicking on a request, we can see to which microservice the request has been made and all the microservices that have been used in order to give a proper response to the user.