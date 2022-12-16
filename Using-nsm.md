# Using Network State Machine (nsm)
``nsm`` is a Python tool we've put together to coordinate responsibility for resources in a shared network.

That's it!  Probably all you need to know about ``nsm``.  Isn't that awesome ... ??!!
.
.
.
.
.

OK, that was an dreadful attempt at humor, so let's just drop that attitude and get a little more serious...

## What's It Do?
Alright, the best way to explain the need for and operation of ``nsm`` is to explain by way of example.  So, let's go with a typical example where something like [EBS](https://github.com/rallytac/pub/wiki/Engage-Bridging-Service) acts as a gateway between a MANET radio network and the organization's enterprise network.

Something like this:
<p  style="text-align:center">
<img src="res/nsm/nsm-p1.png" width="300">
</p>

Now, for purposes of, say, redundancy, we setup two EBS instances so that if one of them falls over (actually that would never happen because our software has absolutely no bugs and has NEVER EVER EVER been known to crash!), we'd want the other one to automatically take over.  Also, we need to be absolutely sure that only one EBS is active at any one time because if two are active, we'd end up with a packet loop and nasty things would ensue.

This situation would create a loop and kill the system pretty quickly.
<p  style="text-align:center">
<img src="res/nsm/nsm-p2.png" width="300">
</p>


We want something like this!
<p  style="text-align:center">
<img src="res/nsm/nsm-p3.png" width="300">
</p>


Of course we could modify EBS to check in with it's "partner" and coordinate with it who is active.  But say we're not using EBS.  Maybe we're using Rallypoints, or Engage Activity Recorders, or someone else's software that we have no hope of changing.  Even if we could change the software to support this kind of thing, we'd need to change all of those components.  And for those that cannot be changed, we're SOL!  So we need something else to take care of this very specialized task and which can be used in a generic fashion for all situations where we want to apply the "Highlander Principle" ("*The can be only one*").

>OK, we made up that business of "Highlander Principle".  It's not a thing.  But it does sound cool - no?

Anyway ... let's just add a little to our requirement.  Perhaps, instead of just 2 instances of EBS in our example, we want 3.  Maybe 4?  Maybe 137?  (Yeah, we've seen that kind of thing before.)  And ... let's say that instead of just EBS, we have a combination of stuff on each gateway machine - let's say an instance of EBS and an RP on each of our 137 machines.  Modifying all those components for each machine and having each instance on each machine coordinating with other instances of itself on the other 136 machines; will become quite painful and messy very quickly.

So, we figured that we'd build something outside of all this that is solely responsible for this hairy scary coordination business and leave the other goodies to perform the jobs they're specialized in.

