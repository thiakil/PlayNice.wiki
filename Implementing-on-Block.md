###Quickstart 
See [TestBlock](https://github.com/thiakil/WeCanHaveNiceThings/blob/master/src/main/java/com/thiakil/wecanhavenicethings/blocks/WrenchTestBlock.java), remember the [[Guidelines]].

# 1. Ensure you have a reference to the Capability

Remember this will be null if the mod is not present.

    @CapabilityInject(IWrench.class)
    public static Capability<IWrench> WRENCH_CAPABILITY = null;

# 2. Test for Capability on ItemStack

    if (heldItem.hasCapability(WRENCH_CAPABILITY, null))

If this returns true, you can assume the item is a 'wrench.' If that is all you want you can stop here.

# 3. Get the Interface

    IWrench wrench = heldItem.getCapability(WRENCH_CAPABILITY, null);

# 4. Find what the Wrench wants to do

    wrench.canWrench(heldItem, playerIn)

This returns (enum):

    UNABLE - Wrench cannot perform an action
    ROTATE - You should rotate
    DISMANTLE - you should dismantle (drop your block as an item)

# 5. Perform the action

For Rotate & Dismantle, you should perform the action if the player is allowed to.

# 6. Call IWrench.wrenched

This lets the wrench do things when it has been used (durability, energy use, etc). Optional when denying a user (security tiles, non-owner, etc)

# 7. Return true (onBlockActivated)

When calling this from a Block's onBlockActivated, you must return true if you processed it. The wrench will stop processing.