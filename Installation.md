# OS X ?

You can install a pre-packaged maven named [maven-deluxe](https://github.com/jcgay/homebrew-jcgay#maven-deluxe) using `brew`.  
It comes with [maven-color](https://github.com/jcgay/maven-color), [maven-notifier](https://github.com/jcgay/maven-notifier) and [maven-profiler](https://github.com/jcgay/maven-profiler).  
It is based on latest maven release.

    brew tap jcgay/jcgay
    brew install maven-deluxe

# Maven >= 3.1.x

`$M2_HOME` refers to maven installation folder.

```
maven
├── bin
├── boot
├── conf
└── lib
``` 

If you are using Windows with Cygwin and you have `M2_HOME` environment variable set to something like:

    C:\lib\apache-maven-3.3.9

Just replace all further occurences in example commands of `$M2_HOME` by `$(cygpath $M2_HOME)`.

Maven relies on [SLF4J](http://www.slf4j.org/) internally, meaning you can choose what logger implementation you want to use. By default it comes with `slf4j-simple`.

Read [United colors of Maven](http://aheritier.net/united-colors-of-maven/) to learn more about it !

You can have colored console using `Logback` or `Log4j 2`.

## Logback

Get maven-color-logback-bundle: [tar.gz](http://dl.bintray.com/jcgay/maven/com/github/jcgay/maven/color/maven-color-logback/1.3/maven-color-logback-1.3-bundle.tar.gz) or [zip](http://dl.bintray.com/jcgay/maven/com/github/jcgay/maven/color/maven-color-logback/1.3/maven-color-logback-1.3-bundle.zip).  

Extract it in your `$M2_HOME` folder. It contains logback dependencies and logging configuration.  

    tar xvfz maven-color-logback-1.3-bundle.tar.gz -C $M2_HOME

Delete `$M2_HOME/lib/slf4j-simple-1.7.x.jar`.

    rm $M2_HOME/lib/slf4j-simple-1.7.*.jar

## Log4j 2

Get maven-color-log4j2-bundle: [tar.gz](http://dl.bintray.com/jcgay/maven/com/github/jcgay/maven/color/maven-color-log4j2/1.3/maven-color-log4j2-1.3-bundle.tar.gz) or [zip](http://dl.bintray.com/jcgay/maven/com/github/jcgay/maven/color/maven-color-log4j2/1.3/maven-color-log4j2-1.3-bundle.zip).  

Extract it in your `$M2_HOME` folder. It contains logback dependencies and logging configuration.  

    tar xvfz maven-color-log4j2-1.3-bundle.tar.gz -C $M2_HOME

Delete `$M2_HOME/lib/slf4j-simple-1.7.x.jar`.

    rm $M2_HOME/lib/slf4j-simple-1.7.*.jar

# Update from previous installation

Cleanup your previous installation before following the guides.  
In `$M2_HOME/lib/ext`, delete `maven-color*`, `logback*`, `log4j*`, `jansi*`, `slf4j*`, `groovy*` and `cal10n*` files. (May vary between `Logback` or `Log4j 2` installation)

# Maven 3.0.x

Use [maven-color 1.1](https://github.com/jcgay/maven-color/tree/v1.1#maven-30x) which is the last release compatible with Maven 3.0.x.