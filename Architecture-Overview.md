## Design Principal
* simple and easy to reason about
* stateless
* secure
* highly available
* horizontal scalable
* easy to operate and update

## High Level Diagram
```
┌─────────────ByteWedge Kubernetes Namespace───────┐                                                   
│                                                  │                  ┌───Customer Data Center────────┐
│  ┌──────cockroachdb───────┐                      │                  │ ┌───────────┐                 │
│  │      BLOB Store        │◀──────────────┐      │                  │ │ Wedge A   .      ┌──────┐   │
│  └───────▲────────────────┘               │      │                  │ │          ( )◀────│json A│   │
│   ┌──────┼───┐                            │   wss://mqtt    ┌───────┤ │     tag A '      └──────┘   │
│   │┌─────┴─┬─┴┐         .───.        ┌────────┐  │          │       │ │     ...   │                 │
│┌─▶││┌──────┼──┴┐       (     )       │I┌──────┴─┐.          │       │ └───────────┘                 │
│├──┴▶│┌─────┴───┴┐      │`───'│◀──────│ │Injector( )◀────────┤       │                               │
│├───▶┤│ Query    │      │DB/HA│       └─┤  ...   │'          │       │ ┌───────────┐                 │
│├────┴▶ Executor │      └──▲──┘         └────────┘│          │       │ │ Wedge B   .      ┌──────┐   │
││     └──────────┘         │                      │          │       │ │          ( )◀────│json B│   │
││                          │                      │          └───────┤ │     tag B '      └──────┘   │
││                          │                      │                  │ │     ...   │                 │
││                          │                      │                  │ └───────────┘                 │
││                        ┌─┴───┐                  │                  │                               │
││                        │ ┌───┴─┐                │                  │                               │
│└────dns load balance────┴─┤ API │                │                  └───────────────────────────────┘
│                           └─────┘                │                                                   
└─────────────────────────────( )──────────────────┘                                                   
                               '                                                                       
                         https://graphql                                                                                                                                                                                                                  
```
## subcomponents
### Injector
Accepts MQTT messages over secure websocket. Injector is stateless, horizontal scalable.
1. authenticates connection [paseto secure token](https://paseto.io/)
2. persists index metadata header
3. persists index BLOB chunk
4. coordinates missing chunks uploads from Wedge
### Query Executor
Accepts in cluster GRPC requests from API pods. Query Executor executes stateless CPU intensive computation. It is horizontal scalable.
1. serving query requests from API nodes
### API
stateless and horizontal scalable.
1. handles client GraphQL query requests.
2. selects qualifying buckets' header
3. scatters buckets among all available query executor pods and consolidates final result set.
4. listen to [Kubernetes Informer](https://godoc.org/k8s.io/client-go/informers) and resolve DNS if query pod changes.
### Wedge
Deployed in customer's environment.
1. parses JSON upload and builds index buckets.
2. upload index header and sync index chunks if injector indicates there are missing chunks.