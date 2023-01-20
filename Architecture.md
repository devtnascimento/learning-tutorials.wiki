## Nodes

- Each node has multiple Pods on it.
- Worker nodes do the actual work.
- 3 process must be installed on every node.

### Process
1. Container runtime (Docker)
2. Kubelet:
    - It's a k8s process that interact with both-the container and node
    - Starts the pod with a container inside
3. Kube proxy
    - Forwards the request
    - Has an intelligent forwarding logic inside that makes sure that the communication also works in a performer way with low overhead.

## Master Nodes

- 4 processes run on every master node

1. Api Server
    - Cluster gateway which get the initial requests of any updates into the cluster or even queries from the cluster
    - Acts as a gatekeeper for authentication to make sure only authorized request get through to the cluster

2. Scheduler
    - Just decides on which node new pod should be scheduled
    - Will find the least busy worker node to put a new feature request, a new pod for example.

3. Controller manager
    - Detects cluster state changes
    - Once some pod crashes, Controller manager makes a request to Scheduler to reschedule those dead pods and recycle 

4. Etcd
    - Cluster changes get stored in a key values store
    - It is used for must process to communicate with work process and vice-versa

