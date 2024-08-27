Switching to the Chivalry 2 system (at least partially) will make things a lot easier. We cannot use animation events with blend trees, but we can with regular animations, which would clean up a lot of things. Not to mention, Animancer Lite is now back on the table.

# Weapon states

Make a WeaponState wrapper class which contains information about the state of a weapon. This will be used for the AI to respond to other entities' actions.

This class will contain:
* animation state (winding, idle, blocking, attacking, riposting, countering)
* attack type (light, overhead, thrust, jab, kick)