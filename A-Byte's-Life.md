ByteWedge at its best eliminates a lot unnecessary I/O. Upon data arrival, ByteWedge builds a self compressed index that can be **as low as 5%** of the data. On top of that, ByteWedge designs a succinct data structure to make this compressed index "deduplicable" to reduce more I/O. This Wiki goes through ByteWedge data processing pipeline
### 1. Edge Computing - FM-Index built and uploaded
Wedge is a HTTP server maintains a constant connection with Injector through secure WebSocket. Wedge lives in customer's trusted network. Wedge writes JSON byte stream in WAL (Write Ahead Log), maintains a ring buffer for flow control to apply proper back pressure. Wedge process in parallel in single instance. The current throughput is 5M/sec per CPU core. Given 4 cores to one Wedge instance, the throughput is 20M/sec. Wedge is also horizontal scalable.
```
                                          ┌───────────┐           
                                          │ Wedge ID A│           
┌─────────────────────┐                   .           │           
│   json byte stream  ├────http──────────▶ )    tagA  │           
└─────────────────────┘                   '     cusA  │           
                                          └───────────┘           
                                                                  
                                             ┌────┬────┬────┬────┐
   Wedge breaks JSON byte steam into      ┌─▶│ 5M │... │ 5M │ 5M │
    buckets, with each bucket sized       │  └────┴────┴────┴────┘
              around 5M.                  │                    │  
                                          │                    │  
                                          └────ring buffer─────┘                                                                                              
```
Build FM-INDEX and compress JSON along the way. For highly repetitive data (like machine generated data). Wedge builds FM-INDEX can be as low as **5% of original JSON**
```
┌───Original Data───┐                                                       
│                   │                                                       
│                   │          ┌FM-IDX┐                                     
│                   │          │      │                                     
│                   │          │ BODY │                                     
│       5M          │          │ 500K │                                     
│                   │          ├──────┤                                     
│                   │          │header│                                     
│     bucket a      │          └──────┘                                     
│                   │      5%~30% bucket a                                  
│                   │                                                       
└───disposable──────┘   Wedge calculates FM-INDEX of each bucket, compress  
                        the data along the way. After persists FM-INDEX to  
                                    disk, discard original data                                                                                        
```
Wedge prepares de-dup step, to reduce network I/O
```
     ┌FM-IDX┐                                                   
     │      │          ┌───────────┐                            
     │ BODY │          │ FM-INDEX  │                            
     │ 500K │          ├1─┬2─┬──┬N─┤      Wedge breaks FM-INDEX 
     ├──────┤          │5K│5K│..│5K│      into ~5K sized chunks,
     │header│          ├──┴──┴──┴──┤            calculates      
     └──────┘          │  Header   │      hash+checksum of each 
 5%~30% bucket a       └───────────┘      chunk, append the data
                                                to header                                                                
```
Check with Injector for duplications.
```
                                                  ┌────────────┐
     ┌───────────┐           ┌───────────┐        │            │
     │ FM-INDEX  │           │  Header   │────────▶  injector  │
     ├1─┬2─┬──┬N─┤           └───────────┘        │            │
     │5K│5K│..│5K│             ┌───────┐          │            │
     └──┴──┴──┴──┘             │1,4..`N│◀─────────┤            │
                               └absent─┘          └────────────┘
                                                                
 Wedge uploads header to injector. Injector persists header     
 in DB (TimescalesDB), and reply Wedge with a list of hash      
                  codes of absent chunks.                                                                                  
```
Wedge discards duplicates. Wedge employed **patent pending** FM-INDEX building algorithm to increase the possibility of duplications. The more data Wedge collects, the lesser chunks uploaded. Hence, as the entire process running for a while, the network I/O will be just bucket header, which is only ~200 bytes.
```
                                         ┌────────────┐        
                   ┌1─┬4─┬──┬`N┐         │            │        
                   │5K│5K│..│5K│────────▶│  injector  │        
┌disposable─┐      └──┴──┴──┴──┘         │            │        
│ FM-INDEX  │                            └────────────┘        
├1─┬2─┬──┬N─┤                                                  
│5K│5K│..│5K│                                                  
└──┴──┴──┴──┘    Wedge uploads absent chunks to injector and   
                    discards remaining FM-INDEX content.                                                                
```
### 2. Preparation. Persist FM-Index bucket
In this phase, Injector prepares data buckets for query. 
```
                       ┌────────────────┐          .───────────. 
                       │  header        │         (             )
┌────────────┐         ├────────────────┤         ┌`───────────'┐
│            │         │ len  uint32    │         │             │
│  injector  │─────────┤ csz  uint32    ├────────▶│ Timescalesdb│
│            │         │ cnt  uint32    │         │             │
└────────────┘         │ dict    []byte │         └─────────────┘
                       │ chunks []string│                        
                       │                │                        
                       └────────────────┘                        
 Injector receives a bucket header, persists                     
 header into Timescalesdb. Bucket header is ~200                 
 bytes.                                                          
 len -> length of original data                                  
 csz -> compressed index size                                    
 cnt -> number of JSON docs in this bucket                       
 dict -> dictionary of data in this bucket                       
 chunks -> hash code of all chunks                              
```
After header persisted, Injector will check blob store for any absent chunks and send the list back to Wedge
```
                                        .───────────.        
 ┌────────────┐       missing          ( blob store  )       
 │            │        chunks          ┌`───────────'┐       
 │  injector  │      hash codes        │             │       
 │            │◀────────────────────── │ cockroachdb │       
 └────────────┘                        │             │       
                                       └─────────────┘       
                                                             
select c.cid                                                 
from (values ('hash-a'), ('hash-b')) as c (cid)                        
where not exists(select cid from blob.content where cid = t.cid)                                                      
```
If no absent chunks in this bucket or Wedge uploaded the absent as directed. Injector marks the bucket ready for service
```
                                               .───────────. 
                         ┌1─┬4─┬──┬`N┐        ( blob store  )
    ┌────────────┐       │5K│5K│..│5K│        ┌`───────────'┐
    │            │       └──┴──┴──┴──┘        │             │
    │  injector  │───────────────────────────▶│ cockroachdb │
    │            │                            │             │
    └────────────┘                            └─────────────┘
           │                                                 
           │              .───────────.                      
           │             (             )                     
           │             ┌`───────────'┐                     
        bucket is        │             │                     
          ready─────────▶│ Timescalesdb│                     
                         │             │                     
                         └─────────────┘                     
Once all absent chunks are persisted in blob store,          
       Injector will mark this bucket ready.                 
```
### 3. Query phase.
Through API pods, query request arrives in the form of GraphQL.
```
                     .───────────.           
      ┌bucket┐      (             )          
      │header│      ┌`───────────'┐          
      ├──────┤      │             │          
   ┌──┤......├──────│ Timescalesdb│          
   │  ├──────┤      │             │          
   │  │header│      └─────────────┘          
   ▼  └──────┘                               
┌─────┐     API pod first queries           
│ API │     TimescalesDB for all qualifying  
└─────┘     bucket headers with two criteria.
                                             
            1. time range                    
            2. tags                                                          
```
A Kubernetes POD informer listens Query POD add/delete on every API pod. Upon new Query POD added or deleted, API pod would refresh its DNS cache.
```
                     .───────────.                
      ┌bucket┐      (             )               
      │header│      ┌`───────────'┐               
      ├──────┤      │             │               
     ┌┤......├──────│ Timescalesdb│               
     │├──────┤      │             │               
     ││header│      └─────────────┘               
     │└──────┘                                    
     ▼                    ┌──────┐      ┌────────┐
┌────────┬────────────────┤Header├──────▶ Query 1│
│        │        ┌──────┐└──────┘      ├────────┤
│ API    ├────────┤Header├─────────────▶│ Query 2│
│        │        └──────┘ ┌──────┐     ├────────┤
│ DNS    ├─────────────────┤Header├────▶│ ...    │
│Informer│        ┌──────┐ └──────┘     ├────────┤
│        ├────────┤Header├─────────────▶│ Query N│
└────────┘        └──────┘              └────────┘
          API scatters buckets headers            
        evenly among all available query pods.                                 
```
Query pod will reconstruct FM-INDEX and act on it for client query
```
  ┌────────────Query───────────────────────────┐                      
  │                                            │        .───────────. 
  .   ┌──────┐               ┌─LRU cache─┐     │       ( blob store  )
 ( )  │Header│────check──────▶           │   ┌2┴┬3─┐   ┌`───────────'┐
 grpc └───┬──┘               │ ┌1─┐ ┌4─┐ │   │5K│5K│   │             │
  │       │                  │ │5K│ │5K│ ◀───┴─┬┴──┴───│ cockroachdb │
  │     ┌─▼─────────┐        │ └──┘ └──┘ │     │       │             │
  │     │ FM-INDEX  │        │  ┌`N┐     │     │       └─────────────┘
  │     ├1─┬2─┬──┬N─┤        │  │5K│     │     │                      
  │     │5K│5K│..│5K│        │  └──┘     │     │                      
  │     ├──┴──┴──┴──┤        └───────────┘     │                      
  │     │  Header   │                          │                      
  │     └───────────┘                          │                      
  └────────────────────────────────────────────┘                      
        Query pod tries to reconstruct FM-INDEX through LRU cache     
      with information in bucket header. If cache misses, Query pod   
                    will load cache miss from blob store                  
```
API prepares the result and return
```
                  ┌──API───┐                     ┌────────┐    
                  │        ◀───answer 1──────────│ Query 1│    
         final    │ ┌───┐  │                     ├────────┤    
        answer    │ │---│  ◀───answer 2──────────│ Query 2│    
   ◀──────────────┼─┤---│  │                     ├────────┤    
                  │ └───┘  ◀────answer ...───────│ ...    │    
                  │        │                     ├────────┤    
                  │        ◀───answer N──────────│ Query N│    
                  └────────┘                     └────────┘    
                                                               
    API pod consolidates final answer and return the result    
```