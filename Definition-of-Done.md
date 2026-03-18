# Definition of Done
* all code committed and pushed to VCS
* Tests: 62
* create [pull request](https://github.com/twiederk/MathDungeon/pulls)
  * squash and merge pull request
* checkout and pull main branch
* build application run Gradle: bootJar to create `fincance-x.xx.x.jar` in `build/libs` directory
* create new [release in GitHub](https://github.com/twiederk/finance/releases)
  * create tag
  * add description to release
  * upload artifact
* deploy applicaton
  * Copy `fincance-x.xx.x.jar` to installation both directories (`Umsaetze`, `ElternUmsaetze`)
  * Update version `Finance.bat` and `FinanceEltern.bat`
  * Delete old jar
* deleted feature branch
* move ideas to [backlog](https://github.com/twiederk/finance/wiki/Backlog)
* send Know-How links to OnlineKnowHowList project
