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

You can choose between several [SLF4J](http://www.slf4j.org/) implementations to colorize your Maven console. Just pick one from below:

## [Gossip](https://github.com/jdillon/gossip) (beta)

This is the single implementation that should stay in `maven-color 2.0`. Currently in beta waiting for `Maven 3.5.0` release.

Get maven-color-gossip-bundle: [tar.gz](https://dl.bintray.com/jcgay/maven/com/github/jcgay/maven/color/maven-color-gossip/2.0.0-beta/maven-color-gossip-2.0.0-beta-bundle.tar.gz) or [zip](https://dl.bintray.com/jcgay/maven/com/github/jcgay/maven/color/maven-color-gossip/2.0.0-beta/maven-color-gossip-2.0.0-beta-bundle.zip).  

Extract it in your `$M2_HOME` folder. It contains gossip dependencies.  

    tar xvfz maven-color-gossip-2.0.0-beta-bundle.tar.gz -C $M2_HOME

Delete `$M2_HOME/lib/slf4j-simple-1.7.x.jar`.

    rm $M2_HOME/lib/slf4j-simple-1.7.*.jar

## Logback

Get maven-color-logback-bundle: [tar.gz](http://dl.bintray.com/jcgay/maven/com/github/jcgay/maven/color/maven-color-logback/1.6.0/maven-color-logback-1.6.0-bundle.tar.gz) or [zip](http://dl.bintray.com/jcgay/maven/com/github/jcgay/maven/color/maven-color-logback/1.6.0/maven-color-logback-1.6.0-bundle.zip).  

Extract it in your `$M2_HOME` folder. It contains logback dependencies and logging configuration.  

    tar xvfz maven-color-logback-1.6.0-bundle.tar.gz -C $M2_HOME

Delete `$M2_HOME/lib/slf4j-simple-1.7.x.jar`.

    rm $M2_HOME/lib/slf4j-simple-1.7.*.jar

## Log4j 2

Get maven-color-log4j2-bundle: [tar.gz](http://dl.bintray.com/jcgay/maven/com/github/jcgay/maven/color/maven-color-log4j2/1.6.0/maven-color-log4j2-1.6.0-bundle.tar.gz) or [zip](http://dl.bintray.com/jcgay/maven/com/github/jcgay/maven/color/maven-color-log4j2/1.6.0/maven-color-log4j2-1.6.0-bundle.zip).  

Extract it in your `$M2_HOME` folder. It contains Log4j 2 dependencies and logging configuration.  

    tar xvfz maven-color-log4j2-1.6.0-bundle.tar.gz -C $M2_HOME

Delete `$M2_HOME/lib/slf4j-simple-1.7.x.jar`.

    rm $M2_HOME/lib/slf4j-simple-1.7.*.jar

# Update from previous installation

Cleanup your previous installation before following the guides.  
In `$M2_HOME/lib/ext`, delete `maven-color*`, `logback*`, `log4j*`, `gossip*`, `jansi*`, `slf4j*`, `groovy*` and `cal10n*` files. (May vary between `Logback`, `Log4j 2` and `Gossip` installation)

# Ansible

If you are provisionning your installation with Ansible you can find [freemanjp](https://github.com/freemanjp)'s role on [Ansible Galaxy](https://galaxy.ansible.com/gantsign/maven-color/).

# Maven 3.0.x

Use [maven-color 1.1](https://github.com/jcgay/maven-color/tree/v1.1#maven-30x) which is the last release compatible with Maven 3.0.x.