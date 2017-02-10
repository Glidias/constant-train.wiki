Train operations:
-----------------

Under standard operation, cards are drawn each time to represent a typical train operation to mutate a given polynomial expression that starts with unknown variable 'x".

The operations are:

- Add constant integer
- Subtract by a constant integer (may be implicitly clamped to non-negative zero constant in Sanity Check mode)
- Multiply a constant integer greater than 1
- Divide by integer which of nearest common factor of existing number greater than 1 (factor will hint to player on nature of polynomial coeffecients sharing common factor) to produce zero remainder.
- Multiply by x
- Divide by (x) or another polynomial via factorisation, to produce a zero remainder.  (plain division by x will hint to player that constant component of polynomial is actually zero at the moment). 
- Derivative

If division cannot be achieved without remainder, an alternative operation must be used for the card to maintain polynomial form.

Train movement:
-----------------
Present  new train card operation that is yet to be executed. If train operation will result in a constant, (ie. no more variables), it's deemed station is inbound, so swipe right must be done to apply brakes on the train to stop it, else, swipe left to hit the accelerator (ie. pump in forward-gas) and move on.... If a constant station is missed, you will be penalized. If you stop too early, you will be delayed. Once a stop occurs, `x` is automatically added to the expression again before setting off. If you missed a stop, you must reverse back to the stop, with time delay represented by a base time amount required to reverse back to previous stop + your current forward-gas meter reading.

Your forward gas meter reading represents roughly how quick/speedy your train has been moving so far in it's forward direction. Everytime you swipe left, the forward gas meter increases by a fixed large chunk amount, and the train continues travelling leftwards. There is no cap to this meter and it can increase as high as it can. At real time, the forward gas meter amount will subside down at a slow and regular rate. Sweeping through your cards leftwards without consideration for pausing, represents "speeding", and thus may incur greater penalties if you missed a stop and need to reverse back to that stop..

Sanity check mode: (to simulate actual cargo quantities of non-negative whole units)
--------------
Given variable range of x, if maxima of resultant polynomial < 1,  player must also stop train to catch clamped zero exception. 

Powerups/inventory:
-----------------

- (Consummable) Pre-stop warning system. (active for a few turns, useful for anticipating stops in difficult situations)
- (Consummable) Fast-forward Jump-drive (fast-forward by a fixed amount of jumps, each jump is a set of several turns) If you missed a stop along the way, it will result in severe penalties having to reverse back to the missed stop from hyper-speed, and would have to do so from the jump end position, which would usually result in a very long delay. Different speed drives has different amount of turns per jump and min/max amount of jumps it supports. Use of this is a risk/reward calculation on your part, and can allow you to win races immediately or possibly screw it up.
- (Consummable/Passive) Show current polynomial expression for a few turns. Again, similar to pre-stop warning system but requires you to read the expression yourself and predict the next result.
- (Passive) Line map (how many more turns to go) before the race is finished.