# 1 (a) Add the API to your project - Soft dependency

	repositories {
		maven {
			name 'thiakil'
			url 'http://maven.thiakil.com/'
		}
	}
	dependencies {
		provided "com.thiakil:WeCanHaveNiceThings:1.10.2-<version>:api"
	}

Replace `<version>` with your desired version.

# 1 (b) Add the API to your project - Hard dependency

	repositories {
		maven {
			name 'thiakil'
			url 'http://maven.thiakil.com/'
		}
	}
	dependencies {
		provided "com.thiakil:WeCanHaveNiceThings:1.10.2-<version>:dev"
	}

Replace `<version>` with your desired version. This will make sure the mod is loaded in your dev environment, so you can add it to the dependencies in your `@Mod`

# 2 Store a reference for the capability

In a common class is desirable if you're going to use it in more than one place.

    import com.thiakil.wecanhavenicethings.api.capabilities.IWrench;
    
    @CapabilityInject(IWrench.class)
    public static Capability<IWrench> WRENCH_CAPABILITY = null;

# 3 - Wrench

## 3.1 Override `initCapabilities` in your `Item` class

    @Override
	public ICapabilityProvider initCapabilities(ItemStack stack, NBTTagCompound nbt){
		return <provider>;
	}

Replace `<provider>` with your `ICapabilityProvider`, it can be a separate class, or simply `this`.

## 3.2 (a) In your `ICapabilityProvider`, provide the default instance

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

## 3.2 (b) Provide your implementation of IWrench

As in 3.2 (a), but substitute `(T)WRENCH_CAPABILITY.getDefaultInstance()` with your instance.