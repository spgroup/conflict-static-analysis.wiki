1. Clone spgroup's version of [Soot](https://github.com/spgroup/soot)
  * Build with `mvn clean install -DskipTest`
2. Clone [SVFA-Scala](https://github.com/rbonifacio/svfa-scala)
  * Run `sbt compile` and `sbt publish`
3. Clone [this](https://github.com/spgroup/conflict-static-analysis) project
  * Run `mvn clean install -DskipTests`