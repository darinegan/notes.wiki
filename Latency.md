# Latency Numbers Every Programmer Should Know

Example | Duration | Description
------------ | -------------: | -------------
L1 cache reference | `0.5 ns`
Branch mispredict | `5 ns`
L2 cache reference | `7 ns` | 14x L1 cache
Mutex lock / unlock | `25 ns`
Main memory reference | `100 ns` | 20x L2 cache, 200x L1 cache
Compress 1K bytes with Zippy | `3 us`
Send 1K bytes over 1 Gbps network | `10 us`
SSD: Read 4K randomly | `150 us` | ~ 1GB / sec SSD
Read 1 MB sequentially from memory | `250 us`
Round trip within same datacenter | `500 us`
SSD: Read 1 MB sequentially | `1 ms` | ~ 1GB / sec SSD, 4X memory
HDD: Disk seek | `10 ms` | 20x datacenter roundtrip
HDD: Read 1 MB sequentially | `20 ms` | 20x SSD, 80x memory
Send packet: CA / Netherlands / CA | `150 ms`

## Legend
Notation | Unit | Magnitude | Quantity
------------: | -------------: | -------------: | -------------:
`1 ns` | Nanosecond | `10^-9 seconds` | `1 ns`
`1 us` | Microsecond | `10^-6 seconds` | `1,000 ns`
`1 ms` | Millisecond | `10^-3 seconds` | `1,000 us`
`1 s` | Second | `10^0 seconds` | `1,000 ms`

## References
* [Brendan Gregg: "Systems Performance: Enterprise and the Cloud"](https://www.safaribooksonline.com/library/view/systems-performance-enterprise/9780133390124/)
* [Latency Numbers Every Programmer Should Know By Year](https://people.eecs.berkeley.edu/~rcs/research/interactive_latency.html)
* [Jeff Dean](http://research.google.com/people/jeff/)
