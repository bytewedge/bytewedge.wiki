ByteWedge offers [GraphQL](https://graphql.org/) API to query semi structured data (ie JSON). Field selector is dotted JSON path. The where clause supports [Google CEL](https://github.com/google/cel-spec) with some limitations, the followings are currently supported operators

|   |   |
|---|---|
| == | equals |
| > | greater |
| >= | greater equals |
| < | less |
| <= | less equals |
| && | logical and |
| \|\| | logical or |
| () | parentheses |
| contains | full text search macro |

## contains - full text search
ByteWedge supports UTF-8 Full Text Search.
#### exact token match json_path.contains("^xxx$")
```graphql
query {
  json(
    ...
    where:"name.native.hin.official.contains('^भारत गणराज्$')"
    ...
  )
}
```
### prefix json_path.contains("^")
```graphql
query {
  json(
    ...
    where:"name.native.hin.official.contains('^भारत')"
    ...
  )
}
```
### suffix json_path.contains("$")
```graphql
query {
  json(
    ...
    where:"name.native.hin.official.contains('राज्$')"
    ...
  )
}
```
### full text token match json_path.contains('token')
```graphql
query {
  json(
    ...
    where:"name.native.hin.official.contains('त ग')"
    ...
  )
}
```
### wild card json_path.contains("x*x")
```graphql
query {
  json(
    ...
    where:"name.native.hin.official.contains('भा*ज्')"
    ...
  )
}
```
## Group and Aggregate functions
note: aggregation is ignored if no group path selected

|   |   |
|---|---|
| avg | mean |
| sum | total |
| min | minimum |
| max| maximum |
| count | population |
| quantile | percentile |

get average "temp" group by city
```graphql
    select: [
      { path: "temp", aggr: avg }
      { path: "city", group: true }
    ]
```

get 90% percentile of "temp" group by city
```graphql
    select: [
      { path: "temp", quantile: { value: 0.9 } }
      { path: "city", group: true }
    ]
```

## Examples
The examples will ByteWedge GraphQL and equivalent pseduo SQL, since SQL doesn't support dotted JSON path 
### Example One

```graphql
query {
  json(
    bucket: {
      tags: ["github"]
      range: { begin: 10, end: 20 }
    }
    select: [
      { path: "actor.id", aggr: count, sort: desc }
      { path: "payload.push_id", group: true }
    ]
    limit: 40
  )
}
```
equivalent pseudo SQL
```sql
select count(actor.id) as cnt
from github
group by payload.push_id
order by cnt desc
limit 40
```

### GraphQL schema

```graphql
scalar Map
scalar Int64

enum LogicOp {
  and
  or
}

enum SortOrder {
  asc
  desc
}

enum Function {
  avg
  sum
  min
  max
  count
}

enum NodeType {
  text
  int
  float
  bool
}

input Histogram {
  """
  percentile value between [0, 1]. Only valid if aggregation function is quantile. 0.5 is median, 0.99 is 99th percentile
  """
  value: Float = 0.5

  """
  Use approximate algorithm. Default is circllhist, please refer to
  https://www.usenix.org/sites/default/files/conference/protected-files/srecon19emea_slides_hartmann.pdf
  https://promcon.io/2019-munich/slides/prometheus-histograms-past-present-and-future.pdf
  """
  approximate: Boolean = true
}

input Node {
  """
  Node path is dotted Json path notation, from root node only. Given {"a":{"b":{"c":1}}}, the value of a.b.c is 1.
  Please note: In this notation, object key can not contain dot.
  """
  path: String!

  """
  (Optional) Data type of the Node
  """
  type: NodeType = text

  """
  Aggregation function avg, sum, min, max, count
  """
  aggr: Function

  """
  Histogram function. If provided, aggregation function is ignored
  """
  quantile: Histogram

  """
  If true, node will be part of group by selections
  """
  group: Boolean = false

  """
  default is unordered
  """
  sort: SortOrder
}

"""
unix time in milliseconds
"""
input Range {
  begin: Int64!
  end: Int64!
}

input Bucket {
    """
    Bucket data source tags
    """
    tags: [String!]!,

    """
    Data source tags AND/OR logic
    """
    logic: LogicOp = and,

    """
    Buckets qualifying time range . The time must be unix time in milliseconds
    """
    range: Range!,
}

type Query {
  """
  time series json document
  """
  json (
    """
    data source bucket
    """
    bucket: Bucket!,

    """
    Selected json nodes
    """
    select:[Node!]!,

    """
    where condition
    """
    where: String,

    """
    limit output, default is 100
    """
    limit: Int = 100
  ): [Map!]!
}
```