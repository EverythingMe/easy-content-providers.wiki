It is possible to present all providers data in Chrome Dev Tool by extending Stetho library.

### Dependency
```
compile 'me.everything:providers-stetho:1.0.1' 
```

### Setup

Setup in default mode + this extension with all Android built-in providers
``` java
public class MainApplication extends Application {

    public void onCreate() {
        super.onCreate();

		ProvidersStetho providersStetho = new ProvidersStetho(context);
		providersStetho.enableDefaults();

		Stetho.initialize(Stetho.newInitializerBuilder(context)
		    .enableDumpapp(Stetho.defaultDumperPluginsProvider(context))
		    .enableWebKitInspector(providersStetho.defaultInspectorModulesProvider())
		    .build());	

	}

}
```

And this is how it looks:

![Screenshot](https://github.com/EverythingMe/easy-content-providers/wiki/images/stetho-providers.png)