## Scale
Notation | Unit | Magnitude
------------: | -------------: | -------------:
`1 ns` | Nanosecond | <code>10<sup>-9</sup> seconds</code>
`1 us` | Microsecond | <code>10<sup>-6</sup> seconds</code>
`1 ms` | Millisecond | <code>10<sup>-3</sup> seconds</code>
`1 s` | Second | <code>10<sup>0</sup> seconds</code>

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

## References
* [Brendan Gregg: "Systems Performance: Enterprise and the Cloud"](https://www.safaribooksonline.com/library/view/systems-performance-enterprise/9780133390124/)
* [Latency Numbers Every Programmer Should Know By Year](https://people.eecs.berkeley.edu/~rcs/research/interactive_latency.html)
* [Jeff Dean](http://research.google.com/people/jeff/)
