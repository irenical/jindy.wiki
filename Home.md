## How to use

### In a library
From anywhere in your code, call

```java
Config config = ConfigFactory.getConfig();
```

With the returned Config object you can do the following

Fetch a value
```java
config.getString("my.property");
´´´

Fetch a value or a default if none is defined
```java
config.getString("my.property","my default string");
´´´

Force error handling if a value is not defined
```java
try{
    config.getMandatoryString("my.property");
} catch(ConfigNotFoundException noConfig){
    ...
}
```

### In a final application (a war, an executable jar, a test suite, etc...)
Same as in a library but you have to include an actual implementation (a binding). No library in your upstream should include a Jindy binding, as it would force that upon your application.
Multiple bindings are not allowed, you should get a runtime error if more than one (or none) are detected.


## Creating your binding