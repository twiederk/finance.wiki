# Definition of Done

* checked code with IntelliJ code inspection
* all code committed to VCS
* Tests passed: 45 of 45 tests
* Test coverage:  Class: 100% | Method: 96% | Line: 97% | Branch: 71%
* squashed to one commit
* merged into main branch
* released version from main branch
  * remove -SNAPSHOT from version in **build.gradle.kts**, **FinanceApplication.kt** and **banner.txt**
* pushed to GitHub
* deleted feature branch
* build application run Gradle: bootJar to create `fincance-x.xx.x.jar` in `build/libs` directory
* deploy applicaton
  * Copy `fincance-x.xx.x.jar` to installation both directories (`Umsaetze`, `ElternUmsaetze`)
  * Update version `Finance.bat` and `FinanceEltern.bat`
  * Delete old jar
* turned requirements into features of [version](https://github.com/twiederk/finance/wiki/Versions)
* move ideas to [backlog](https://github.com/twiederk/finance/wiki/Backlog)
* send Know-How links to OnlineKnowHowList project
