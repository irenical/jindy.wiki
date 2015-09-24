# Creating an Apache Commons Configuration based binding

You need to create a class and a file in your application or library to get everything up and running.

* Include both jindy-api and jindi-commons-base in your project
* Create a factory class, extending CommonsConfigurationBaseFactory, like so:

```java
public class CommonsConfigurationExample extends CommonsConfigurationBaseFactory {
    
    @Override
    protected Configuration createConfiguration(String name) throws ConfigurationException {
        CompositeConfiguration config = new CompositeConfiguration();
        config.addConfiguration(new SystemConfiguration());
        config.addConfiguration(new PropertiesConfiguration(name+".properties"));
        return config;
    }
}
```

* Create a file called org.irenical.jindy.IConfigFactory to your resources/META-INF/services/ folder, containing one line with the name of your new factory class
```
org.irenical.jindy.common.CommonsConfigurationExample
```

* That's it. If this is a library, you can simply build it and include it in every other project you want. Either way the setup should run on your first call to ConfigFactory.getConfig()