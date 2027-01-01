# E-VRPTW with VNS

My project for the graph theory and metaheuristics course (final year of industrial engineering, IIT Sfax, 2026).

Electric vehicles have to deliver to customers inside their time windows, with a limited load and a battery that sometimes has to be recharged on the way. The goal is to use as few vehicles as possible, then to shorten the total distance.

I use a Variable Neighbourhood Search (relocate, swap and 2-opt\*) and compare it with ALNS, ILS-VND, a nearest neighbour heuristic, and the exact model on the small instances.

## Results

10 runs per method, same time limit and same starting solution for all. Average number of vehicles / average distance:

| Customers | VNS | ALNS | ILS-VND |
|---|---|---|---|
| 30 | 5.0 / 1067.5 | 5.0 / 1057.8 | 5.0 / 1065.4 |
| 50 | 7.6 / 1318.5 | 7.0 / 1340.3 | 7.7 / 1304.0 |
| 100 | 13.4 / 1941.1 | 12.0 / 2009.4 | 13.4 / 1925.3 |

- Up to 10 customers, the three methods always find the optimum proved by Gurobi.
- With 12 customers they all find the same solution, but the exact model stopped after 30 minutes without proving it is optimal.
- With 50 and 100 customers ALNS needs fewer vehicles than my VNS. ALNS has an operator that removes a whole route, while the VNS only moves a few customers at a time.

![Routes with 50 customers](results/routes_R50_s1.png)

The other figures and the tables are in `results/`.

## Running it

```
pip install -r requirements.txt
```

Then open `evrptw_vns.ipynb` (Jupyter or Colab) and run the cells in order. Gurobi is used through AMPL if you have a licence, in the `AMPL_LICENSE` environment variable. Otherwise it uses HiGHS.

## Limits

- The instances are random, I have not tested the Schneider benchmark yet.
- Only one instance per size.
- Recharging is always full.

## References

- Schneider, Stenger and Goeke (2014), *The electric vehicle-routing problem with time windows and recharging stations*
- Keskin and Çatay (2016), for the ALNS
- Cortés-Murcia et al. (2019), for the ILS-VND
