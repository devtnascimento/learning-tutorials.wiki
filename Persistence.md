## Database

   Well, let's say that we have a app and it generate some data. This data will be stored into database in some container. If we have to reset or rebuild that container for some reason, we'll lose all data. So, in order to solve this problem K8s has another component called volumes.

1. Volumes:

- It basically attaches a physical storage on a hard drive to a Pod. It could be a local machine storage or a remote, outside the k8s cluster.

## Application

   So, for application, if the container dies the final user will be unable to access and we don't want that. Therefore, to solve this problem we need to replicate the node and link to same Service.

