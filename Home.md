# What is K8s (Kubernetes)?

## Oficial definition

- k8s is a container orchestration framework, originally developed by google. So it basically helps you manage a several containers in different environments like physical machines, virtual machines, cloud, etc..

## What kind of problems it solves?
Well, when breaking a monolithic application into many Microservices it becomes necessary to use containers technologies. But as the system grows, it becomes increasingly difficult to manage all containers, so that's why we use K8s. It helps us to manage a bunch of Microservices running in containers. Therefore, that would be really complex, and sometimes even impossible, to manage and keep control with self-made tools.
## What features do orchestration tools offer?
1. High availability
2. Scalability
3. Disaster recovery
4. Kubernetes Components

## K8s Components

1. Pod:

- Smallest unit of K8s
- It's a abstraction over container, so you only interact with the Kubernetes layer
- Pod usually meant to run one app conatainer inside of it.
- Each Pod gets its own IP address, so my app container can communicate with DB using the IP address.
- New IP address on re-creation, which is inconvenient. However, to solve this problem, we have another component called Service.

2. Service:

- A permanent IP address that can be attached to each Pod, so my app Pod will have it's own service so as the DB Pod.
- The lifecycle of Pod and Service are not connected, so even Pod dies the Service and it's IP address will stay.
- To open your app to be accessible through the browser and for this you will have to create a external service, but you don't want your DB open to external access, so for that purpose, K8s have another component.

3. Ingress:

- 






