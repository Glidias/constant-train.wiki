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
Interface is simply to swipe left or swipe right, when presented with either a popup card or a card already existing on the basic default pre-arranged deck.

Present  new train card operation that is yet to be executed. If you know that the train operation will result in a constant, (ie. no more variables), it's deemed station is inbound, so swipe right must be done to apply brakes on the train to stop it, else, swipe left to hit the accelerator (ie. pump in forward-gas) and move on.... If a constant station is missed, you will be penalized. If you stop too early, you will be delayed before being presented with the next card to swipe again. Once a stop occurs, `x` is automatically added to the expression again before setting off. If you missed a stop, you must reverse back to the stop, with time delay represented by a base time amount required to reverse back to previous stop + your current forward-gas meter reading. The objective of the player is to predict the stops by swiping right, but also race forward speedily by swiping left when he knows the variables are still (likely) to exist.

Your forward gas meter reading represents roughly how quick/speedy your train has been moving so far in it's forward direction. Everytime you swipe left, the forward gas meter increases by a fixed large chunk amount, and the train continues travelling leftwards. There is no cap to this meter and it can increase as high as it can. At real time, the forward gas meter amount will subside down at a slow and regular rate. Sweeping through your cards leftwards without consideration for pausing, represents the act of "speeding", and thus may incur greater penalties if you missed a stop and need to reverse back to that stop. If you successfully arrived at a stop by swiping right at a constant, your forward gas meter resets back to zero immediately.

When you reach a stop, you must get to guess the constant. if you swipe right successsfully to arrive at a constant stop, then you're only presented with 2 choices, one of which is correct. Answering correctly gives you bonus points and a special item/powerup at that stop. Answering wrongly incurs a short delay before being able to set off again.

However, if you missed a stop, you'd need to reverse with 2 time units + wait for forward gas meter to subside back to zero as part of the mandatory wait time and be assumed to be at the stop. After waiting for that mandatory amount of time, you'd be presented a guess card where you need to guess the "value" of the constant at that stop given a random choice of 2 answers. If the answer is wrong, you'd be given a hint of whether the answer is lower or higher and attempt to re-guess continually until the answer is correct. For each wrong answer,  you'll be delayed 1 or 2 time units before being presented the next guess card, depending on whether you chose the closer or further away answer.

If you swipe right when you haven't arrived at a stop yet, you'd end up delaying the train with 1 time unit before being presented with the next card. During this delay period, the forward gas meter will NOT subside.

Experiment with penalties:
-------------------------
- Limited lives? Maximum allowed penalties?
- Or if you suffer too much penalties and have no more lives left, you must sacrifice 1 of your inventory items (given 2 randomly chosen items to sacrifice?..)

Sanity check mode: (to simulate actual cargo quantities of non-negative whole units)
--------------
Given variable range of x, if maxima of resultant polynomial < 1,  player must also stop train to catch clamped zero exception as well. This is also considered a valid stop. 

Powerups/inventory:
-----------------
Your inventory is simply a minecraft like horizontal grid on top of your screen where items can be collected.  If the item is non-passive and requires actively triggering it, clicking on the item will provide you with popup cards guiding you triggering the popup action.

- (Passive/Permanent) Line map (how many more turns to go) before the race is finished. (By default, you have this!)
- (Consummable/Passive effect) Pre-stop warning system. (active for a few turns, useful for anticipating stops in difficult situations)
- (Consummable) Fast-forward Jump-drive (fast-forward by a fixed amount of jumps, each jump is a set of several turns). Swipe left to increase the number of jumps. Swipe right to confirm it and trigger the jump. If you missed a stop along the way, it will result in severe penalties having to reverse back to the first missed stop from hyper-speed, and would have to do so from the jump end position, which would usually result in a very long delay based off ~1~ (or maybe less) time unit per stop to a minimum of 2 time units. Different speed drives has different amount of turns per jump and min/max amount of jumps it supports. Use of this is a risk/reward calculation on your part, and can allow you to win races immediately or possibly screw it up.
- (Consummable/Passive effect) Show current polynomial expression for a few turns. Again, similar to pre-stop warning system but requires you to read the expression yourself and predict the next result.


Winning:
---------
Winning is determined by who finishes the race first. Though other criterias can be experimented with (such as score, etc.) as possible variants.