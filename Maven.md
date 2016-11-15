### Set Java version for compilation

```xml
<project>
    <properties>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
        <maven.compiler.source>1.8</maven.compiler.source>
        <maven.compiler.target>1.8</maven.compiler.target>
    </properties>
</project>
```

[LINK](http://maven.apache.org/plugins/maven-compiler-plugin/compile-mojo.html)

### Dipendenze di una libreria

```
mvn dependency:get -Dartifact=groupId:artifactId:version:pom -Dtransitive=false -Ddest=pom.xml
mvn dependency:tree -Dverbose
```

### Visualizzare gli aggiornamenti alle dipendenze

```
mvn versions:display-dependency-updates
```

### Pubblicare su maven central

[OSSRH Guide](http://central.sonatype.org/pages/ossrh-guide.html)

[LINK](http://central.sonatype.org/pages/apache-maven.html)

### Creare applicazioni standalone

Vedi come hanno fatto [JMeld](https://github.com/albfan/jmeld)
