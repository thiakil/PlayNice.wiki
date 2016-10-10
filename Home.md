# What is it?
A support lib that adds a capability for "wrenches" (wrench, screwdriver, hammer, configurator, etc) to implement, to allow inter-mod wrench support in a neutral way, in a mod with no real items of its own (simply a test block in creative).

The name is a play on "This is why we can't have nice things."

# Don't we already have this?
Things worked great in 1.7.10, where everyone usually had Buildcraft & Thermal Expansion, both of which have wrench APIs. In 1.10 land however, the support doesn't seem great. Some TE compatibility works (because some mods bundle the API - a potentially messy situation), but Buildcraft is not yet there (at time of writing), so any mods that only added BC support don't work.

# So how is your implementation better?
It uses Forge Capabilities, and with no real items, the test items can be disabled and a new version shipped out for newer MC versions much easier.

In addition:

* The interface need not necessarily be stripped should this mod not be present.

* You don't need to implement the Interface in your main class.

* You can add the capability to items that aren't yours (naturally this is discouraged in favour of getting the original developer to implement the capability).

* For default use cases, you don't even need to implement it yourself at all! Simply provide the default implementation when requested.

* The WRENCH decides what action takes place (you can have a mode that flips the normal crouch-click logic for example)

* Guidelines for common functionality easily available.

# How do I use it?
See [[Implementing|implementing]]