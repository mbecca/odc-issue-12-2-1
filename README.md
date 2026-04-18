# Issue reproduction in 12.2.1

```bash
./gradlew dependencyCheckAnalyze '-PdependencyCheck.data.directory=C:\tmp\nvd-12'
```

Output:

```bash
./gradlew dependencyCheckAnalyze '-PdependencyCheck.data.directory=C:\tmp\nvd-12'
Downloading https://services.gradle.org/distributions/gradle-9.1.0-bin.zip
............10%.............20%.............30%.............40%.............50%............60%.............70%.............80%.............90%.............100%

> Task :dependencyCheckAnalyze FAILED
Verifying dependencies for project odc-issue-12-2-1

[Incubating] Problems report is available at: file:///C:/Users/Beca/OneDrive/Documentos/Beca/Mecon/odc-issue-12-2-1/build/reports/problems/problems-report.html

FAILURE: Build failed with an exception.

* What went wrong:
Execution failed for task ':dependencyCheckAnalyze'.
> java.util.ConcurrentModificationException (no error message)

* Try:
> Run with --stacktrace option to get the stack trace.
> Run with --info or --debug option to get more log output.
> Run with --scan to generate a Build Scan (Powered by Develocity).
> Get more help at https://help.gradle.org.

Deprecated Gradle features were used in this build, making it incompatible with Gradle 10.

You can use '--warning-mode all' to show the individual deprecation warnings and determine if they come from your own scripts or plugins.

For more on this, please refer to https://docs.gradle.org/9.1.0/userguide/command_line_interface.html#sec:command_line_warnings in the Gradle documentation.

BUILD FAILED in 9s
1 actionable task: 1 executed
```

If changed to `id "org.owasp.dependencycheck" version "12.2.0"` the command works correctly:

```bash
./gradlew dependencyCheckAnalyze '-PdependencyCheck.data.directory=C:\tmp\nvd-12' -s

> Task :dependencyCheckAnalyze
Verifying dependencies for project odc-issue-12-2-1
Checking for updates and analyzing dependencies for vulnerabilities
Generating report for project odc-issue-12-2-1
Found 0 vulnerabilities in project odc-issue-12-2-1

[Incubating] Problems report is available at: file:///C:/Users/Beca/OneDrive/Documentos/Beca/Mecon/odc-issue-12-2-1/build/reports/problems/problems-report.html

Deprecated Gradle features were used in this build, making it incompatible with Gradle 10.

You can use '--warning-mode all' to show the individual deprecation warnings and determine if they come from your own scripts or plugins.

For more on this, please refer to https://docs.gradle.org/9.1.0/userguide/command_line_interface.html#sec:command_line_warnings in the Gradle documentation.

BUILD SUCCESSFUL in 37s
```