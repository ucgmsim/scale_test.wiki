# SW4 scaling-performance investigation

A scaling-performance investigation for the [SW4](https://github.com/geodynamics/sw4)
earthquake-simulation code on several HPCs.

See the [Estimating](Estimating) page for information needed to estimate a 
simulation's core-hour usage, wall-clock time, and
memory footprint.

## Measured throughputs

![Per-core throughput](images/sw4_weak_throughput.png)

## Ratio of weak- to strong-scaling throughput

Throughputs derived from weak and strong scaling regimes are similar for all tested
HPCs except Cascade. See [here](Estimating.md#cascades-domain-shape-dependence) for more information.

![Weak / Strong throughput ratio](images/sw4_weak_strong_ratio.png)


