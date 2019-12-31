# What is ByteWedge
ByteWedge is a schema agnostic Online Analytical Processing system designed for append only time series data. The highlights are:
* Schema agnostic. Upload a JSON, search, aggregate. DONE!
* Low total cost ownership. Data storage requires less than 50% data size. For highly repetitive data (machine generated data), storage can be as low as 5% of the original data size.
* Supports UTF-8 encoded full text search. Prefix, suffix, exact match, wild card, English, Chinese...
* Supports GraphQL with, group by, order by and  aggregation functions, like avg, min, max, sum, count, quantile(histogram).
* Supports [CEL](https://opensource.google/projects/cel) (except builtin macros) in where clause

## Why it is called ByteWedge.
[Wedge](https://eschooltoday.com/science/simple-machines/what-is-a-wedge.html) is a simple machine, people use it to lift heavy objects separating them from the surface upon which they rest. That's exactly the design principal of this system, **Helping businesses analyze their critical data with this simple but powerful machine, unearth large amount data (bytes) and reveal the truth underneath**.

## What makes ByteWedge *simple*?
The classic Chinese Taiji Quan says. 
```
四两拨千斤
```
The english translation is as [Archimedes](https://en.wikiquote.org/wiki/Archimedes)'s quote:
```
Give me a lever long enough and a fulcrum on which to place it, and I shall move the world.
```
ByteWedge leverages [FM-Index](https://en.wikipedia.org/wiki/FM-index). The index is self compressed index which means that it compresses the data and indexes it at the same time. After the index is built, original data is **not** required. The underlying data structure of FM-index is **reversible** [Burrows–Wheeler transform (BWT)](https://en.wikipedia.org/wiki/Burrows%E2%80%93Wheeler_transform). If needed, it can extract original data from the compressed index.