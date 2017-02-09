Train operations:
-----------------

- Add constant integer
- Subtract by a constant integer (may be implicitly clamped to non-negative zero constant in Sanity Check mode)
- Multiply a constant integer greater than 1
- Divide by integer which of of nearest common factor greater than 1 (factor will hint to player on nature of polynomial coeffecients sharing common factor) 
- Multiply by x
- Divide by (x) or (x+1), whichever will produce zero remainder.  (x only will hint to player that constant value of polynomial is actually zero). May consider dividing by (x+n) as well where n is greater than 1, depending on whether there is a higher common factor to use for n.

Sanity check mode: (to simulate actual cargo quantities of non-negative whole units)
--------------

Given variable range of x, if maxima of polynomial < 1,  player must also stop train to catch clamped zero exception. 

Powerups/inventory:
-----------------

- (Activated/Consummable) Pre-stop warning system. (active for a few turns, useful for anticipating stops in difficult situations)
- (Activated/Consummable) Fast-forward Speed-drive (fast-forward by a fixed amount of jumps, each jump is a set of several turns) If you missed a stop along the way, it's considered a "Crash" at that given stop, which will result in severe penalties. Differentt speed drives has different amount of turns per jump and min/max amount of jumps it supports.
- (Passive) Line map (how many more turns to go)