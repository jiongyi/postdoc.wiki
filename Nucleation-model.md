## Simulation setup
1. Create a square domain spanning [-500, 500] along the x axis and [-500, 500] along the y axis.
2. Create an array containing the position of uniformly random-distributed nucleation promoting factors. Assume that nucleation promoting factors are dimers, so a single Arp2/3 complex occupies one nucleation promoting factor instance.
3. The occupancy of nucleation promoting factor dimers by Arp2/3 complex is determined by an association rate constant.
4. To nucleate a filament, an existing one must bind to Arp2/3 complex at the square domain.
5. Dissociation of the filament is characterized by two lifetimes: 0.16 s (96%) and 1 s (3.3%). In the remaining dissociation events, the nucleation promoting factor lets go of Arp2/3 so a daughter filament can grow. The lifetime of these factors is 0.7 s.
