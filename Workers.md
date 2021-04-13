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

