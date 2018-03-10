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

## [Gossip](https://github.com/jdillon/gossip)

Maven >= `3.5.x`: Get maven-color-gossip-bundle (without Jansi): [tar.gz](https://dl.bintray.com/jcgay/maven/com/github/jcgay/maven/color/maven-color-gossip/2.1.1/maven-color-gossip-2.1.1-bundle-without-jansi.tar.gz) or [zip](https://dl.bintray.com/jcgay/maven/com/github/jcgay/maven/color/maven-color-gossip/2.1.1/maven-color-gossip-2.1.1-bundle-without-jansi.zip).  
Maven < `3.5.x`: Get maven-color-gossip-bundle: [tar.gz](https://dl.bintray.com/jcgay/maven/com/github/jcgay/maven/color/maven-color-gossip/2.1.1/maven-color-gossip-2.1.1-bundle.tar.gz) or [zip](https://dl.bintray.com/jcgay/maven/com/github/jcgay/maven/color/maven-color-gossip/2.1.1/maven-color-gossip-2.1.1-bundle.zip).

Extract it in your `$M2_HOME` folder. It contains gossip dependencies.  

    tar xvfz maven-color-gossip-2.1.1-bundle.tar.gz -C $M2_HOME

Delete `$M2_HOME/lib/slf4j-simple-1.7.x.jar` or `maven-slf4j-provider-x.x.x` (depends on your Maven version).

    rm $M2_HOME/lib/slf4j-simple-1.7.*.jar
    rm $M2_HOME/lib/maven-slf4j-provider*.jar

# Update from previous installation

Cleanup your previous installation before following the guides.  
In `$M2_HOME/lib/ext`, delete `maven-color*`, `logback*`, `log4j*`, `gossip*`, `jansi*`, `slf4j*`, `groovy*` and `cal10n*` files (May vary between `Logback`, `Log4j 2` and `Gossip` installation).

# Ansible

If you are provisionning your installation with Ansible you can find [freemanjp](https://github.com/freemanjp)'s role on [Ansible Galaxy](https://galaxy.ansible.com/gantsign/maven-color/).

# Maven 3.0.x

Use [maven-color 1.1](https://github.com/jcgay/maven-color/tree/v1.1#maven-30x) which is the last release compatible with Maven 3.0.x.