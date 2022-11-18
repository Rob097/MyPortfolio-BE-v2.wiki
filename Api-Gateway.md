Api Gateway is a microservice based on spring cloud gateway library, and it's used as _entry point for all the requests and LoadBalancer_.

There is the [GatewayConfig](https://github.com/Rob097/MyPortfolio-BE-v2/blob/master/apigw/src/main/java/com/myprojects/myportfolio/apigw/config/GatewayConfig.java) that routes the requests towards the right microservice, basing the choice on the path of the request.
Right now, there are only two possible routes: **Auth** and **Core**.

Spring cloud gateway allows you to implement a GatewayFilter, and I've used this possibility implementing the [AuthenticationFilter](https://github.com/Rob097/MyPortfolio-BE-v2/blob/master/apigw/src/main/java/com/myprojects/myportfolio/apigw/config/AuthenticationFilter.java).
This filter don't actually check that the request is authenticated because it is possible that some requests for a certain microservice don't need to be authenticated. What this filter really does is check if in the request there is the Authentication header and, if so, it forwards it to the right microservice as an internal header. This means that it takes the token and attaches it to a new Header called "**Internal-Authorization**".
The reason for doing so is to allow every microservice to be sure that the request comes from the loadBalancer and not directly from an external request.