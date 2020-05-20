1. To build this project, you will need Maven and Java 8 (or higher)
2. Clone spgroup's version of [Soot](https://github.com/spgroup/soot)
  * Build with `mvn clean install -DskipTest`
3. Clone [SVFA-Scala](https://github.com/rbonifacio/svfa-scala)
  * Run `sbt compile` and `sbt publish`
4. Clone [this](https://github.com/spgroup/conflict-static-analysis) project
  * Run `mvn clean install -DskipTests`