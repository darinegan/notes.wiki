# Latency Numbers Every Programmer Should Know

Example | Duration | Description
------------ | -------------: | -------------
L1 cache reference | `0.5 ns`
Branch mispredict | `5 ns` | on a bad CPU architecture you're pretty much screwed
L2 cache reference | `7 ns` | 14x L1 cache
Mutex lock/unlock | `25 ns`
Main memory reference | `100 ns` | 4x mutex op, 20x L2 cache, 200x L1 cache
Compress 1K bytes with Zippy | `3,000 ns`
Send 2K bytes over 1 Gbps network | `20,000 ns`
SSD: Disk seek | `100,000 ns`
Read 1 MB sequentially from memory | `250,000 ns`
Round trip within same datacenter | `500,000 ns`
HDD: Disk seek | `10,000,000 ns` | 20x datacenter roundtrip
HDD: Read 1 MB sequentially from disk | `20,000,000 ns` | 80x reading in seq from memory
Send packet CA -> Netherlands -> CA | `150,000,000 ns`


## References
* [Jeff Dean](http://research.google.com/people/jeff/)
* [Latency Numbers Every Programmer Should Know By Year](https://people.eecs.berkeley.edu/~rcs/research/interactive_latency.html)
