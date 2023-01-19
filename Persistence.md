## Database

   Well, let's say that we have a app and it generate some data. This data will be stored into database in some container. If we have to reset or rebuild that container for some reason, we'll lose all data. So, in order to solve this problem K8s has another component called volumes.

1. Volumes: 
    - It basically attaches a physical storage on a hard drive to a Pod. It could be a local machine storage or a remote, outside the k8s cluster.

2. StatefulSet:
    - It take care of replicate the pods and scale them up or down.
    - Make sure that databases reads and writes synchronized in order to avoid inconsistencies.

## Application

   So, for application, if the container dies the final user will be unable to access and we don't want that. Therefore, to solve this problem we need to replicate the node and link to same Service. But, in order to create this replica of my application pod, we would't create a second pod. Instead, we would define a blueprint for application pod and specify how many replicas we would like to run. So, for that purpose K8's has one more component.

1. Deployment: 
   - Blueprints for applications pods.
   - In practice we will be working with deployments instead of pods.
   - It's an abstraction of pods.
   - It not can be used to replicate a DB, this need to be done with StatefulSet component.


