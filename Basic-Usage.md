# Basic Usage

Property Inject relies on convention in the absence of configuration. In the example below, Property Inject searches for a system property passed to the Java process as package + class + field.

```
-Dcom.example.injection.Example.simple=theValue
```

If no such system property is found, Property Inject searches for property key 'simple' in properties file
`com/example/injection/Example.properties` on the class path.

When neither a system property nor a matching properties file is found, the value will be set to "theDefault" as configured. If no defaultValue is configured, the value will be `null`.

```java
package com.example.injection;

import javax.inject.Inject;
import io.xlate.inject.Property;

public class Example {
    @Inject
    @Property(defaultValue = "theDefault")
    private String simple;
}
```
