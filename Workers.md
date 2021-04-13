"Workers" are the work horses in the Diago cluster. They are responsible for performing the compute-intensive task of actually performing tests on external services and entities. They are dynamically created and destroyed by the leader via the Kubernetes API, and also communicate to the leader through RPCs. 

For more information on the architecture of workers and how they fit in with respect to the other components in Diago, please consult the [architecture](https://github.com/t-bfame/diago/wiki/About-the-project) documentation.

<br />

[[images/leader-worker.svg]]

## The Default Worker

By default, Diago comes with a worker that can be used out-of-the-box. This default worker performs basic load testing of RESTful services (specifically, ones using HTTP). The repository of the default worker can be found [here](https://github.com/t-bfame/diago-worker).

Internally, the default worker leverages the open-source library [Vegeta](https://github.com/tsenart/vegeta), a centralized HTTP load testing tool.

You might have specific use cases that require you to perform custom behaviour in workers. For example, you might want to test RPCs or add functionality to persist state. We offer a way for engineers to extend the existing functionality of Diago by writing custom workers.

## Custom Workers

When deploying Diago, you have the option to include custom worker images. Writing a custom worker is straightforward: you can write the worker in any language you want, and it can perform any action, as long as the worker implements the client stub of Diago's gRPC interface. It should also conform to a few other protocols.

### gRPC Interface

Diago's gRPC definition can be found in the [Diago IDL repository](https://github.com/t-bfame/diago-idl).

At a high-level, a worker communicates with a leader via a bi-directional gRPC stream. For example, upon start up, a worker should send the following register message to the leader:

```
message Register {
    string group = 1;
    string instance = 2;
    uint64 frequency = 3;
}
```

`group` is the worker-group that the worker belongs to. When creating a test template, engineers can specify the worker-group they want to use in order for Diago to schedule the correct custom workers that are fitting for their use case.

`instance` is the unique name assigned to the worker; it's important for the leader to know who it is sending work to

`frequency` is the overall capacity of the worker and describes a cap on the amount of resources it can use. The scheduler in the leader uses the resource limit metadata from workers to dynamically scale the cluster to meet the objectives specified by tests (e.g.: 50 requests / second).

### Protocols

If you wish to create a custom worker, you should also consider creating a WorkerGroup configuration file. This yaml file tells the K8 cluster about basic properties of a worker group. You can refer to the spec at [diago/manifests/crds/worker-group-crd.yaml](https://github.com/t-bfame/diago/blob/dev/manifests/crds/worker-group-crd.yaml). As an example, you may refer to the [WorkerGroup config](https://github.com/t-bfame/diago/blob/dev/test/test.yaml) for the default worker.

Ideally, the values for populating the `Register` message are retrieved via environment variables, not hardcoded into the program. In addition, workers also need to know the address of the leader.

```
// Environment variables

DIAGO_LEADER_HOST // the hostname of the Diago leader
DIAGO_LEADER_PORT // the port of the Diago leader
DIAGO_WORKER_GROUP_INSTANCE_CAPACITY // the maximum resource limits of the worker
DIAGO_WORKER_GROUP // the worker group this worker belongs to
DIAGO_WORKER_GROUP_INSTANCE // the unique name of the worker
ALLOWED_INACTIVITY_PERIOD_SECONDS // the grace period before the worker is shutdown due to inactivity
```

### Note

Currently, the gRPC interface is catered to performing HTTP load tests. However, there are plans in the [future]() to refactor the API to enable greater flexibility for different kinds of testing.



