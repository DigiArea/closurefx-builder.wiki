#### Message: Only implemented in GoogleCodingConvention
If you see the following message in the console, you configure the compiler's options which require enforcing of Closure style rules and conventions.

![GoogleCodingConvention Problem](https://lh5.googleusercontent.com/bZHV9agKuY1wMeb6vydFJmpE16CllUIX7fyHpvV5WA0=w325-h264-no)

**The solution:**
- Go to **Compiler** page and select **Basic** tab.
- In the **Input/Output Language Options** section, check **Enforce Closure style rules and conventions** 

#### Message: Application Requires a Newer Version
If you see the following dialog, you launch Closure FX Builder using Java 6 or lower.
Closure FX Builder uses modern [JavaFX](http://www.oracle.com/technetwork/java/javafx/overview/index.html) technology. Therefore, it requires Java 7.

![Closure FX Builder - Java Problem](https://lh4.googleusercontent.com/-xdhDtVggUsc/Uq4ZCkHZfmI/AAAAAAAABes/aCjvRlmKv7g/w320-h237-no/version-problem.PNG)

#### Closure FX Builder Freezes

If your Closure FX Builder looks like the following (light theme) and freezes creating/opening new build configuration file, you launch Closure FX Builder using Java 8.
Currently, Closure FX Builder supports Java 7 only.