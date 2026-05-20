# Estimating job size of SW4 simulations

The total number of cell-updates in an SW4 simulation is given by $N_{updates} = n_x \times n_y \times n_z \times n_t$ where $n_x$, $n_y$, $n_z$ are 
the number of grid cells in the $x$, $y$, and $z$ dimensions, respectively, and $n_t$
is the total number of time steps in the simulation.


The compute, $C$, required for a simulation of $N_{updates}$ cell updates is given by

```math
C = \frac{N_{updates}}{(T \times 10^9)} 
```
where $C$ is in core-hours, and $T$ is the throughput value from the
table below in Giga cell-updates / core-hour.

Assuming ideal scaling, the required wall-clock time, $t_w$, in hours, is given by 

```math
t_w = \frac{C}{n_{core}}
```

where $n_{core}$ is the number of processor cores.

Measured throughputs and scaling efficiencies of several HPCs are shown in the following table

| HPC (binary build)      | Throughput, $T$ <br> (Giga cell-updates / core-hour) | Scaling <br> efficiency  (%) |
|---                      |---                                                   |---                           |
| Cascade (znver4)        | 3.5                                                  | 99                           |
| Mahuika Genoa (znver4)  | 3.0                                                  | 96                           |
| Mahuika Genoa (znver3)  | 2.8                                                  | 90\*                         |
| Mahuika Milan (znver3)  | 1.6                                                  | 90\*                         |
| RCH (znver3)            | 1.4                                                  | 90                           |

\* Estimated as the largest efficiency drop that could be hidden by the inter-run variability.

Throughputs are the median across the four weak-scaling runs (126, 252, 378, and 504 cores). Enabling SW4's optional NaN check adds approximately 5 % overhead. 

## Memory

The memory required for a simulation domain of $N$ grid cells can be estimated with the empirical model

$M \approx 270 + 510 \times 10^9 N$ 

where $M$ is the memory in MB.

## Cascade's domain-shape dependence

Cascade's throughput drops by roughly 30 % for non-cubic simulation
domains such as thin slabs. The cause isn't fully understood, but
likely relates to the interplay of its processor architecture and
memory system.
