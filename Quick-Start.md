# Quick Start

## Creating an Apache Commons Configuration based binding

You need to create a class and a file in your application or library to get everything up and running.

1. Include both jindy-api and jindi-commons-base in your project
2. Create a factory class, extending CommonsConfigurationBaseFactory, like so:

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

3. Create a file called org.irenical.jindy.IConfigFactory to your resources/META-INF/services/ folder, containing one line with the name of your new factory class
```
org.irenical.jindy.common.CommonsConfigurationExample
```

4. That's it. If this is a library, you can simply build it and include it in every other project you want.