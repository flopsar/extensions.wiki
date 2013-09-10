Making Flopsar Formatters feature work can be a little bit tricky sometimes due to various class loading mechanisms in application servers. Below, you can find some tips which can help you to use your formatters successfully.

## JBoss Application Server 7
JBoss AS 7 changed the class loading mechanism completely. First of all, you need to add an extra JVM option **-Djboss.modules.system.pkgs**. i.e.

```bash
-Dflopsar.id=MY_SERVER_ID -Dflopsar.config=flopsar.xml -javaagent:flopsar-agent-VER.jar -Djboss.modules.system.pkgs=com.flopsar.instrumentation
```

Next, you need to create a new module under **JBOSS_HOME/modules** directory. Create a directory **JBOSS_HOME/modules/foo/bar/main** and copy your **formatter.jar** into that directory. Now, you must create a **module.xml** file in the same directory. The contents of the file should be similar to those below:

```xml
<module xmlns="urn:jboss:module:1.1" name="my.formatter">
    <properties>
        <property name="jboss.api" value="private"/>
    </properties>

    <resources>
        <resource-root path="formatter.jar"/>
        <!-- Insert resources here -->
    </resources>

    <dependencies>
        <module name="javax.api"/>
        <module name="javax.servlet.api"/>
        <!-- Insert dependencies here -->
    </dependencies>
</module>
```

Remember your module name, which in this case is **my.formatter**. If your module depends on some other modules, you must declare it in the dependencies tag. In this case, we have a HTTP formatter module, which depends on HttpServlet, so that is why we put **javax.servlet.api** module as a dependency. 
Next step is to define our module as a global one. We do it by editing a file **standalone.xml**. Open the file and find a tag **<subsystem xmlns="urn:jboss:domain:ee:1.0">**. Next, modify it:

```xml
<subsystem xmlns="urn:jboss:domain:ee:1.0">
<global-modules>
  <module name="my.formatter" slot="main"/>
</global-modules>
</subsystem>
```

Do not use the **com.flopsar.instrumentation** name for your formatters packages. It has to be different name from the **-Djboss.modules.system.pkgs** option value.


### Additional resources

[https://docs.jboss.org/author/display/AS71/Class+Loading+in+AS7](https://docs.jboss.org/author/display/AS71/Class+Loading+in+AS7)


## Oracle Containers for J2EE (OC4J) 10g
