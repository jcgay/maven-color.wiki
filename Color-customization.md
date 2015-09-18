If you're not fine with default color settings, you can roll your own in `~/.m2/maven-color` with Groovy.
You must extends `com.github.jcgay.maven.color.core.CustomColorization` and overwrite the part you're interested in.

```groovy
import com.github.jcgay.maven.color.core.CustomColorization
import org.fusesource.jansi.Ansi

import static org.fusesource.jansi.Ansi.Color.RED

class MyColor extends CustomColorization {

    @Override
    Ansi onSuccess() {
        ansi().bold()
    }

    @Override
    Ansi onFailure() {
        ansi().fgBright(RED)
    }
}
```

Possible custom points are documented in `com.github.jcgay.maven.color.core.ConfigurableColor`.

Customization is done by returning an [Ansi](https://github.com/fusesource/jansi/blob/master/jansi/src/main/java/org/fusesource/jansi/Ansi.java) instance with desired behavior.  
If you don't wan't to modify a style just return an unconfigured `ansi()` instance like
```groovy
@Override
Ansi onSuccess() {
    ansi()
}
```

You can refer to default maven-color implementation in `com.github.jcgay.maven.color.core.DefaultColorConfiguration `.