## 1. Pod:

- Smallest unit of K8s
- It's a abstraction over container, so you only interact with the Kubernetes layer
- Pod usually meant to run one app conatainer inside of it.
- Each Pod gets its own IP address, so my app container can communicate with DB using the IP address.
- New IP address on re-creation, which is inconvenient. However, to solve this problem, we have another component called Service.

## 2. Service:

- A permanent IP address that can be attached to each Pod, so my app Pod will have it's own service so as the DB Pod.
- The lifecycle of Pod and Service are not connected, so even Pod dies the Service and it's IP address will stay.
- To open your app to be accessible through the browser and for this you will have to create a external service, but you don't want your DB open to external access, so for that purpose, K8s have another component.

## 3. Ingress:

- 