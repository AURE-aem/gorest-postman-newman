\# GoRest API tests with Postman and Newman



This repository contains API tests for the GoRest `/public/v2/users` endpoint, created in Postman and executed with Newman.



\## Scope



The collection covers a positive user lifecycle:



1\. create a user;

2\. retrieve the user;

3\. attempt to create a duplicate user;

4\. delete the user.



It also contains negative scenarios:



\* create a user without an email address;

\* create a user without authentication;

\* send an unsupported `PUT` request to the users collection endpoint.



The positive flow uses data-driven testing with three user data sets from `users\_data.json`.



\## Repository contents



\* `GOREST.CO.IN 2.0.postman\_collection.json` - Postman collection with requests and test scripts.

\* `QA.postman\_environment.json` - environment with the GoRest base URL.

\* `users\_data.json` - data sets for Newman iterations.

\* `Newman.md` - successful local Newman run output.

\* `.github/workflows/newman.yml` - GitHub Actions workflow.



\## Run locally



Install Newman:



```powershell

npm install -g newman

```



Run the collection with the environment, data file, and your own GoRest token:



```powershell

newman run "GOREST.CO.IN 2.0.postman\_collection.json" `

&#x20; -e "QA.postman\_environment.json" `

&#x20; -d "users\_data.json" `

&#x20; --env-var "token=YOUR\_GOREST\_TOKEN"

```



Replace `YOUR\_GOREST\_TOKEN` with a valid GoRest token. Do not commit the token to the repository.



\## CI with GitHub Actions



The workflow runs on every push and can also be started manually from the Actions tab.



The GoRest token is stored in the repository secret `GOREST\_TOKEN`. The workflow passes it to Newman as the `token` variable used by the collection, so the token is not stored in the collection or environment files.



