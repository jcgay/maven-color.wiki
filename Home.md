Welcome to the maven-color wiki!

Since 3.1.0, Maven relies on [SLF4J](http://www.slf4j.org/) internally, meaning you can choose what logger implementation you want to use. By default it comes with `slf4j-simple`.

Read [United colors of Maven](http://aheritier.net/united-colors-of-maven/) to learn more about it !

You can have colored console using `Logback` or `Log4j 2`.

# Installation

Full instructions [here](https://github.com/jcgay/maven-color/wiki/Installation)

# Customization

Starting with `maven-color 1.2`, you can define your own [Color customization](https://github.com/jcgay/maven-color/wiki/Color-customization).

# Disable coloring

Starting with `maven-color 1.3`, you can disable coloring when launching `mvn`:

    MAVEN_OPTS="$MAVEN_OPTS -Dmaven.color=false" mvn verify