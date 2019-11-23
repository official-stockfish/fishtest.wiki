When a test its priority/throughput is raised it will receive ALL new available workers until it has no longer a disadvantage compared to all other tests, which DID receive workers while the changed test was on a low priority/througput.

So raising throughput/priority has a larger impact than most users expect, but it is fair if the user initially requested a lower throughput/priority than standard in order to allocate more resources to others.

In general it is better to choose a low througput for less important tests and leave it at that value. Choosing a -1 priority and changing it to 0 later results in the temporary allocation of a huge number of cores, although these tests often fail quickly.