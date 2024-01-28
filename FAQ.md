### Q: Can I use this for my team's robot?
A: Yes! It will require a lot of tuning and testing, but 100% yes.

### Q: Has this been used on a real robot before?
A: Yes, but not in competition (yet). 

### Q: How does it work?
It's a very complex system, but the high level sequence looks like this:

Pre-processing:
- Obstacle data stored in a json file
- Obstacles are inflated so robots don't clip
- Visiblity graph is calculated 

Per path:
- Start and target points are added to the visibility graph
- A-star is used to find the shortest path
- Bezier curves are used on the corners for smoothing
- Paths (Optionally) converted to WPILib Trajectories for easy following & more optimiziations.

### Q: How fast is it?
Oxplorer, in it's current state, has not been profiled on a robot. However, profiling done on the optimized-visibility-graph branch, which introduces several major optimizations provided path generation times of ~5ms on a rio 1. These changes will hopefully be merged soon, they just need some polish.

### Q: Is it stable?
While there are no bugs I'm aware of right now, it has not been truly battle-tested, and I'm sure there are many bugs still lurking. If you find any bugs, please report them!