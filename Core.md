Here we are at the CORE of the project.
As I've already said in the home of the Wiki, I didn't create a specific microservice for each Entity but, for now, all the entities, controllers, services and repositories are in this microservice.
First of all, we have a custom OncePerRequestFilter, used to check if the request is authenticated and if so save the info in the SecurityContextHolder.
In this filter we also check that the request passed through the load balancer and if it's not the case we throw an exception.

## Persistence
All this module talk to a MySql database and all the repositories are Spring Data Jpa Repositories.
The persistence layer is managed with Hibernate.
I've dedicated a lot of time optimizing the database structure and communication through customized and light queries.

### Optimization
My main goal was to allow the user that requests the data decide the verbosity of data, by which attribute filter and order.
In order to get all of this, The JPA repositories extend also from JpaSpecificationExecutor which allows us to create queries with specifications for dynamic filtering and pagable to dynamic limiting the results and sort them.
A very import role in all of this comes from the mappers that map our ValueObject into the relative DTO.
In here we check what level of verbosity the user asked and depending on that, we just map the attribute of our entity or, thanks to hibernate lazy loading, we also map the relations between our entity and others.

### Cache
This microservice uses the power of the hibernate second level cache (L2 cache) that allows us to use cache independently to sessions.
This works perfectly with our necessity of hibernate lazy loading in the mappers because without it, the second requests that finds the result in the cache would fail in the mapper when it's time to lazy retrieve the relations. So, all good here.
As CacheManager we use Redis that runs on its own Docker Container.
I've also implemented a scheduled method that run once a day at midnight that erase all the regions of the cache.
This avoids that the disk space of the cache become too high and also to keep the cache clean.