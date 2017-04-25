# Requirements #

You need to have installed:
  * [Java](http://java.sun.com) JDK v.1.6.0
  * [mercurial](http://mercurial.selenic.com) in case you want sources
  * [maven 3](http://maven.apache.org/) for building the project and work with it
  * [the AspectJ compiler](http://www.eclipse.org/aspectj) in case you don't want to work with maven

# Sample Project #

A standalone configured project is available for [download](http://code.google.com/p/n-orm/downloads/detail?name=sample-project.zip) and [in the repository](http://code.google.com/p/n-orm/source/checkout).

Once you have it, just unzip, cd into the main folder and run `mvn test` to see it at work. The first time, it may take a while as many different libraries are to be downloaded.

Otherwise, you can open it as an [Eclipse](http://www.eclipse.org/) project with the [m2eclipse](http://m2eclipse.sonatype.org/) and [AspectJ](http://www.eclipse.org/ajdt/) plugins enabled. In case you miss those plugins, you may find them in the Eclipse market: use menu Help / Eclipse marketplace ; you can search for "maven integration for eclipse" to get m2eclipse installed, and "AspectJ" to get the AJDT installed. Now, import the sample project with menu File / Import / General / Existing project. For obscure reasons, once imported, you may need to clean the project by invoking menu Project/clean. Once the project is OK, you can run the tests in src/test/java by right-clicking on the latter folder, and invoking menu Run as / JUnit test.

# Compiling from sources #

This part is optional.

Once mercurial is installed, you can get the sources by executing the following command:

```
hg clone https://n-orm.googlecode.com/hg/ n-orm
```

You can then enter the created n-orm folder:<br>

```
cd n-orm
```

You have there the latest (development) version for n-orm.<br>
In case you prefer working with a more stable version, or in case you want to select another version for your data store, use another branch. At the time of writing, other branches are `hbase-0.90.3`, `hbse-0.90.2`, and `hbase-0.90.0`. Please note that the `hbase 0.20.6` isn't supported anymore
To change branch, you can now invoke

```
git checkout //branch_name//
```

Once you have downloaded the sources, the project can be compiled using maven:<br>

```
mvn install -P hbase
```

In case you prefer working with Cloudera's CDH, invoke install using the hbase-cdh profile:

```
mvn install -P hbase-cdh
```

This operation may take a long time the first time as numerous libraries need to be downloaded from maven central.

If the compilation process is OK and if tests pass, n-orm will be available in your local maven repository. Jars are available in `storage/target` and `hbase/target` folders.

## Updating project ##

Sources for new releases of the project may be obtained by merely invoking `hg pull -u` in the n-orm folder.

Once updated, you need to compile again.

```
mvn clean install -P hbase
```

# Using n-orm #

Usage of maven is highly recommended (see next chapter). If you prefer to use [ant](http://ant.apache.org/), give a try to [ivy](http://ant.apache.org/ivy/), and edit this page to share your experience ;-). However, if you don't want to use maven, here is some more information you need to be aware of.

n-orm makes use of [aspect-oriented programming](http://en.wikipedia.org/wiki/Aspect-oriented_programming), and more specifically of [AspectJ](http://www.eclipse.org/aspectj), which requires your project to obey some particular rules.

Aspect-oriented programming is a mean to integrate new behavior into existing code. One may see it as some (very special) kind of patch mechanism that works according to the semantics of the language (Java in our case) instead of depending on line numbers (even though this view is very raw and restrictive).

In order to work as expected, your data model, made of annotated Java classes, needs to be "exposed" to the n-orm aspects. To do so, the easier is to use the [ajc tool](http://www.eclipse.org/aspectj/doc/released/devguide/ajc-ref.html) instead of the javac tool to compile your data classes. Most javac options are available in the ajc tool so that you do not need to change the way you work too much. Just set the `-aspectpath` option to the [n-orm jar](https://oss.sonatype.org/content/groups/public/com/googlecode/n_orm/storage/0.0.1-SNAPSHOT/) (e.g. `-aspectpath lib/storage-0.0.1-20110930.163102-87.jar`) not forgetting dependencies (see [storage](http://code.google.com/p/n-orm/source/browse/storage/pom.xml) and [parent-aspect](http://code.google.com/p/n-orm/source/browse/parent-aspect/pom.xml') POMs for all dependencies). Note that the n-orm jars also have all to to be in your classpath both at compile-time and runtime, together with dependencies.

To simplify jar management a bit, you can create a jar with full n-orm capabilities and including its dependencies by compiling it using the following command:

```
cd n-orm/hbase
mvn assembly:single
```

Jar is then available under `hbase/target/hbase-hbase-//HBASE-version//-n-orm-//N-ORM-version//-jar-with-dependencies.jar`. This jar can be used for compiling (using the aspectpath option) and running (as part of the classpath) time.

# Using n-orm with maven #

No project archetype is developed so far. The easiest is to inspire yourself from the <a href='http://code.google.com/p/n-orm/source/browse/sample/pom.xml'>POM for the sample project</a>.

To use n-orm in your maven project, just add the following lines in your pom.xml file:

```
       <dependencies>
                <dependency>
                        <groupId>com.googlecode.n_orm</groupId>
                        <artifactId>storage</artifactId>
                        <version>${n-orm.version}</version>
                        <type>jar</type>
                        <scope>compile</scope>
                </dependency>
        </dependencies>
        <repositories>
                <repository>
                        <id>org.sonatype.oss.public</id>
                        <name>OSS public</name>
                        <url>http://oss.sonatype.org/content/groups/public</url>
                </repository>
        </repositories>
```

Latest n-orm version is visible in [the parent pom](http://code.google.com/p/n-orm/source/browse/pom.xml). Either add a property to your POM, or replace `${n-orm.version}` by the version you want. An example is `0.0.1-SNAPSHOT`.

The `repository` part makes you avoid downloading sources and compiling.

In addition, you need [AspectJ](http://www.eclipse.org/aspectj) to be enabled in the project where resides the data model. You thus need to use the [AspectJ plugin for maven](http://mojo.codehaus.org/aspectj-maven-plugin/) and weave your project with the aspects defined in the [storage](http://code.google.com/p/n-orm/source/browse/storage) project. Again, improve your pom.xml by adding:

```
	<build>
		<plugins>
			<plugin>
				<groupId>org.codehaus.mojo</groupId>
				<artifactId>aspectj-maven-plugin</artifactId>
				<version>1.4</version>
				<configuration>
					<source>1.6</source>
					<target>1.6</target>
					<complianceLevel>1.6</complianceLevel>
					<aspectLibraries>
						<aspectLibrary>
							<groupId>com.googlecode.n_orm</groupId>
							<artifactId>storage</artifactId>
						</aspectLibrary>
					</aspectLibraries>
				</configuration>
				<executions>
					<execution>
						<goals>
							<goal>compile</goal>      <!-- use this goal to weave all your main classes -->
							<goal>test-compile</goal>  <!-- use this goal to weave all your test classes -->
						</goals>
					</execution>
				</executions>
			</plugin>
		</plugins>
	</build>
```

To [[ n-orm/hbase | work with HBase ]], you need to add one more dependency:

```
                <dependency>
                        <groupId>com.googlecode.n_orm</groupId>
                        <artifactId>hbase</artifactId>
                        <version>hbase-${hbase.version}-n_orm-${n-orm.version}</version>
                        <type>jar</type>
                        <scope>compile</scope>
                </dependency>
```

# First data model #

The easiest way to learn how to write a data model is to read the tests:
* A data model is given in [[ http://code.google.com/p/n-orm/source/browse/sample/src/main/java/com/googlecode/n_orm/sample/businessmodel/BookStore.java | BookStore ]] [[ http://code.google.com/p/n-orm/source/browse/sample/src/main/java/com/googlecode/n_orm/sample/businessmodel/Book.java | Book ]] and [[ http://code.google.com/p/n-orm/source/browse/sample/src/main/java/com/googlecode/n_orm/sample/businessmodel/Novel.java | Novel ]]
* Sample usages given in the [[ http://code.google.com/p/n-orm/source/browse/sample/src/test/java/com/googlecode/n_orm/sample/businessmodel/BasicTest.java | BasicTest ]] test

The [[ n-orm/writemodels | Data Model ]] article may also be helpful.

# Selecting a store #

Once your data model is created, you need to state in which [[ http://wiki.n-orm.googlecode.com/hg/storage/apidocs/com/googlecode/n_orm/storeapi/Store.html | store ]] your persisting elements are to be stored and retrieved from. This is merely done by placing a `store.properties` file in the CLASSPATH. Stores are defined at package level, and should be placed in the package of your data model. For instance, the store for class `com.mycompany.myproject.mycomponent.MyClass` will be searched in `com/mycompany/myproject/mycomponent/store.properties` anywhere in the CLASSPATH. If this resource is not found, it will the be searched in:
1. `com/mycompany/myproject/store.properties`,
2. `com/mycompany/store.properties`,
3. `com/store.properties` and
4. `store.properties`

Available stores are the following:<br>
<table><tr><td>Store</td><td>Description</td><td>`store.properties`</td></tr>
<tr><td>[[ http://wiki.n-orm.googlecode.com/hg/storage/apidocs/com/googlecode/n_orm/memory/Memory.html | Memory ]]</td><td>Simple in-memory store ; nice for testing. Not serialized, i.e. looses all its data as soon as the JVM stops.</td><td>
`class=com.googlecode.n_orm.memory.Memory`
`singleton=INSTANCE`
</td></tr>
<tr><td>[[ http://wiki.n-orm.googlecode.com/hg/hbase/apidocs/com/googlecode/n_orm/hbase/Store.html | HBase ]] - [[ http://wiki.n-orm.googlecode.com/hg/hbase/apidocs/com/googlecode/n_orm/hbase/HBase.html | alternative ]] - see [[ n-orm/hbase | HBase integration ]]</td><td> HBase store. Version available in the maven repositories are for hbase 0.90.3, 0.90.2, 0.90.0 and cloudera's 0.90.3-cdh3u1, 0.90.1-cdh3u0. If you need another client version, change property `hbase.version` in [[ http://code.google.com/p/n-orm/source/browse/hbase-test-deps/pom.xml | hbase-test-deps ]] and [[ http://code.google.com/p/n-orm/source/browse/hbase/pom.xml | hbase ]] POMs, and compile as described above. In some case, that work is already done in a branch of the project. </td><td> `class=` [[ http://wiki.n-orm.googlecode.com/hg/hbase/apidocs/com/googlecode/n_orm/hbase/Store.html | com.googlecode.n_orm.hbase.Store ]] or [[ http://wiki.n-orm.googlecode.com/hg/hbase/apidocs/com/googlecode/n_orm/hbase/HBase.html | com.googlecode.n_orm.hbase.HBase ]]</a>
`static-accessor=getStore`
`1=`comma-separated HBase and Hadoop locations (e.g. `/usr/lib/hbase,/usr/lib/hadoop`)
`compression=`none, gz, lzo, or snappy (if installed on you cluster) ; if omitted, it is assumed 'none' ; see [[ http://hbase.apache.org/book/perf.configurations.html#perf.compression | HBase documentation ]]
`forceCompression=`true or false ; makes possible for existing tables to be changed their compressor in case it's not that one defined by the compression parameter
`scanCaching=` the number of elements downloaded from the base while searching ; default value is 1 ; see [[ http://hbase.apache.org/book/perf.reading.html#perf.hbase.client.caching | HBase documentation ]]<
see the [[ http://wiki.n-orm.googlecode.com/hg/hbase/apidocs/com/googlecode/n_orm/hbase/Store.html | javadoc ]] for more options (see setter methods ; also works with the com.googlecode.n_orm.hbase.HBase launcher) </td></tr>
<tr><td>[[ http://wiki.n-orm.googlecode.com/hg/redis/apidocs/com/googlecode/n_orm/redis/RedisStore.html | Redis ]]</td><td> Redis store. Based upon [[ https://github.com/xetorthio/jedis | Jedis ]] 2.0.0</td><td> `class=com.googlecode.n_orm.redis.RedisStore`
`static-accessor=getStore`
`1=`server host (e.g. localhost)
`2=`server port (e.g.  6379)</td></tr></table>