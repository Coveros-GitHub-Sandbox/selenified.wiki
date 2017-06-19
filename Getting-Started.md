It’s very simple to get started using Selenified. Just add selenified.jar to your project, and you can start writing your test cases. If you’re using a build tool, simply add the jar as a dependency.

### Maven
Update your pom.xml file to include
    &lt;dependency&gt;
     &lt;groupId&gt;com.coveros&lt;/groupId&gt;
     &lt;artifactId&gt;selenified&lt;/artifactId&gt;
     &lt;version&gt;2.0.0&lt;/version&gt;
     &lt;scope&gt;test&lt;/scope&gt;
    &lt;/dependency&gt;
### Ant
Update your ivy.xml file to include
    &lt;ivy-module&gt;
     &lt;dependencies&gt;
     &lt;dependency org="com.coveros" name="selenified" rev="2.0.0"/&gt;
     &lt;/dependencies&gt;
    &lt;/ivy-module&gt;
### Gradle
Update your build.gradle file to include
    dependencies {
     testCompile 'com.coveros:selenified:2.0.0'
    }