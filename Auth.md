Auth is the microservice used for **registration **and **authentication** of users. Its core functionalities are based on **Spring Security**.
First of all, this microservice is connected to our **MySql** database through a jdbc connection to a private database used to store information about the accounts of users, roles and privileges.
The authentication is based on **JWT Token**.
Every account can have one or more roles, and every role has related a list of privileges.
You obviously don't need to be authenticated to access this microservice, but are allowed only requests in GET and in POST.
The requests in PUT, PATCH and DELETE are protected, so you don't only need to be authenticated, but you also are only allowed to edit or delete your own account.
