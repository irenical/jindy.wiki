## Creating an Archaius based binding

You need to create a class and a file in your application or library to get everything up and running.

* Include jindi-archaius-base in your project
* Create a factory class, extending CommonsConfigurationBaseFactory, like so:

```java
public class MyArchaiusFactory extends ArchaiusBaseFactory {

    @Override
    protected DynamicConfiguration getDynamicConfiguration() {
        return new DynamicConfiguration();
    }

}
```

* Create a file called org.irenical.jindy.IConfigFactory to your resources/META-INF/services/ folder, containing one line with the name of your new factory class
```
com.mycompany.MyArchaiusFactory
```

* That's it. If this is a library, you can simply build it and include it in every other project you want. Either way the setup should run on your first call to ConfigFactory.getConfig()

Attention: If you want to access to configurations during getDynamicConfiguration() call, you should use com.netflix.config.ConfigurationManager directly.
