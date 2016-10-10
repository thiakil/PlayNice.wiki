# 1. Add Dependency

You can use a soft or hard dependency. Hard is ideal, but I'm not gonna force your hand.

## (a) Soft Dependency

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

## (b) Hard Dependency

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

# 2. Store a reference for the capability

In a common class is probably desirable if you're going to use it in more than one place.

    import com.thiakil.wecanhavenicethings.api.capabilities.IWrench;
    
    @CapabilityInject(IWrench.class)
    public static Capability<IWrench> WRENCH_CAPABILITY = null;

# 3. Next Steps
See [[Wrench|Implementing-on-Wrench]] or [[Block|Implementing-on-Block]]