# Add the API to you project - Soft dependency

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

# Add the API to you project - Hard dependency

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