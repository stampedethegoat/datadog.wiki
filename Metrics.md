<details>
<summary>High Level Overview</summary>

![birds-eye-view](https://cl.ly/91ab40/Image%202019-04-20%20at%2011.04.01%20AM.png)
![metrics-intake](https://cl.ly/c332f9/Image%202019-04-20%20at%2011.19.15%20AM.png)
* receives a JSON packet (propjoe) <-- checks it
* Puts that packet inside the Intake queue (usually Nicky) --> Checks it, figures out the tags etc.
* Values from Nicky goes into Kafka, Context, data and value
* Contexts goes to HMS Resolver and PShards (Maps context keyes)

![datastores](https://cl.ly/d1153a/Image%202019-04-20%20at%2011.09.54%20AM.png)
</details>

<details>

<summary>Points and Queries</summary>

## What's in a Point
1. orgID - `2`   
2. metric - `system.cpu.system`   
3. tags - `role:mcnulty`, `app:coffee-house`   
4. host - `i-0536eea615bed9cdb`  
5. timestamp - `Dec 1, 2017`  
6. value - `3.14`

## What's in a Query
1. query - `example.metric{tag:abc} by {host}`
    * metric - `example.metric`     
    * filter - `tag:abc`
2. interval - "300" (seconds) 
3. timeframe - `"2 hours ago" to "now"`
4. orgID - `2`

</details>

<details>
<summary>Metric Storage</summary>

## How Data is Stored
![store-data](https://cl.ly/2254bd/Image%202019-04-20%20at%2011.07.59%20AM.png)
![postgres](https://cl.ly/d5c356/Image%202019-04-20%20at%2011.31.20%20AM.png)

</details>

<details>
<summary>Metric Query</summary>

![query-process](https://cl.ly/2f6028/Image%202019-04-20%20at%2011.21.15%20AM.png)
![aggregation](https://cl.ly/384bb0/Image%202019-04-20%20at%2011.32.05%20AM.png)
![when-to-aggregate](https://cl.ly/259b68/Image%202019-04-20%20at%2011.32.43%20AM.png)

</details>

<details>
<summary>Marlo</summary>

![marlo](https://cl.ly/0da912/Image%202019-04-20%20at%2011.33.37%20AM.png)

</details>

<details>
<summary>Rocky, Slicer, and Killing PShards</summary>

## Rocky
![rocky-short-term](https://cl.ly/100996/Image%202019-04-20%20at%2011.37.24%20AM.png)
![rocky-long-term](https://cl.ly/7cee70/Image%202019-04-20%20at%2011.36.41%20AM.png)
![rocky-distributed-long-term](https://cl.ly/fddb6d/Image%202019-04-20%20at%2011.36.57%20AM.png)

## Slicer
![slicer](https://cl.ly/4bc7dd/Image%202019-04-20%20at%2011.35.11%20AM.png)
![slicer-stages](https://cl.ly/27a1d1/Image%202019-04-20%20at%2011.35.40%20AM.png)

## Killing PShards
![current-system](https://cl.ly/cf2890/Image%202019-04-20%20at%2011.38.20%20AM.png)
![transition](https://cl.ly/71591c/Image%202019-04-20%20at%2011.38.58%20AM.png)
![where-we-are-going](https://cl.ly/70c026/Image%202019-04-20%20at%2011.39.16%20AM.png)

</details>

<details>
<summary>Other Notes</summary>

* Metric Intake - everything that is being submitted via the agent/api
* Metric Query - space/time functions and aggregations
* Metric Storage - all of the data that is stored in the s3 buckets/caching
* Metric Aggregation - distribution metrics and histograms
</details>