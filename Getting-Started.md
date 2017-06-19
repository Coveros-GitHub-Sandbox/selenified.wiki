It’s very simple to get started using Selenified. Just add selenified.jar to your project, and you can start writing your test cases. If you’re using a build tool, simply add the jar as a dependency.

### Maven
Update your pom.xml file to include
    <dependency>
     <groupId>com.coveros</groupId>
     <artifactId>selenified</artifactId>
     <version>2.0.0</version>
     <scope>test</scope>
    </dependency>
### Ant
Update your ivy.xml file to include
    <ivy-module>
     <dependencies>
     <dependency org="com.coveros" name="selenified" rev="2.0.0"/>
     </dependencies>
    </ivy-module>
### Gradle
Update your build.gradle file to include
    dependencies {
     testCompile 'com.coveros:selenified:2.0.0'
    }