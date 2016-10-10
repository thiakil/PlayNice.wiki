# 1. Override `initCapabilities` in your `Item` class

    @Override
	public ICapabilityProvider initCapabilities(ItemStack stack, NBTTagCompound nbt){
		return <provider>;
	}

Replace `<provider>` with your `ICapabilityProvider`, it can be a separate class, or simply `this`.

# 2. Provide an instance of the Interface

**Remember** to check if `WRENCH_CAPABILITY` is not null, if you have a soft dep.

## (a) In your `ICapabilityProvider`, provide the default instance

	@Override
	public boolean hasCapability(Capability<?> capability, @Nullable EnumFacing facing) {
		return capability == WRENCH_CAPABILITY;
	}

	@Override
	@SuppressWarnings("unchecked")
	public <T> T getCapability(Capability<T> capability, @Nullable EnumFacing facing) {
		return capability == WRENCH_CAPABILITY ? (T)WRENCH_CAPABILITY.getDefaultInstance() : null;
	}

See [DefaultWrench](https://github.com/thiakil/WeCanHaveNiceThings/blob/master/src/main/java/com/thiakil/wecanhavenicethings/capabilities/DefaultWrench.java) for the default behaviour.

## (b) Provide your implementation of IWrench

As in 2a, but substitute `(T)WRENCH_CAPABILITY.getDefaultInstance()` with your instance. See the javadoc or [[Block|implementing-block]] for how the interface works.

#3. In your Use function
`onItemUse`pipeline **must** pass through to Block.onBlockActivated() at some point. Remember the rest of the [[Guidelines|Usage-Guidelines]]