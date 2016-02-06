Welcome to the maven-color wiki!

# Installation

[Installation Maven >= 3.1.x](https://github.com/jcgay/maven-color#maven--31x)  
[Installation Maven 3.0.x](https://github.com/jcgay/maven-color/tree/ba7da52b4b3d8ca764cac5faaa1aaced89297acc#maven-30x) with `maven-color 1.1` (latest version compatible with Maven 3.0.x)

# Customization

Starting with `maven-color 1.2`, you can define your own [Color customization](https://github.com/jcgay/maven-color/wiki/Color-customization).

# Disable coloring

Starting with `maven-color 1.3`, you can disable coloring when launching `mvn`:

    MAVEN_OPTS="$MAVEN_OPTS -Dmaven.color=false" mvn verify