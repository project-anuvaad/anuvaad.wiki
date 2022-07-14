# Zuul -Service

Zuul is an edge service that proxies requests to multiple backing services. It provides a unified “front door” to your system, which allows a browser, mobile app, or other user interface to consume services from multiple hosts without managing cross-origin resource sharing (CORS) and authentication for each one.

Zuul in Anuvaad is a config driven implementation where APIs, Roles, Role Actions are read by Zuul through a file stored in a remote repository.

Configs can be found here -> [Zuul configs](https://github.com/project-anuvaad/anuvaad/tree/master/anuvaad-api/anuvaad-zuul-api-gw/dev-configs)

Source code -> [Zuul service -source code](https://github.com/project-anuvaad/anuvaad/tree/master/anuvaad-api/anuvaad-zuul-api-gw)



# User Management -Service

This microservice is served with multiple APIs to manage the User and Admin side functionalities in Anuvaad. 

[Api contract](https://github.com/project-anuvaad/anuvaad/blob/user-management_feature/anuvaad-api/anuvaad-user-management/user-management/docs/ums_contract.yaml)
