* align category names in db and excel
* check missing values
* Export messages should be in German
* Categories in export messages should be in brackes: `Assigned [Spielzeug] (Id: 12) to [Spielzeug] (Row: 20): 20,99`
* Use pull request and release in DoD, instead of manual merge and version wiki page
* Categorize back lock in New, Now, Next, Later
* Add queries to display same data as in excel
* Remove real data from test data `volksbank_06_rows.csv`
* Update dependencies
* Check IntelliJ warnings
* Remove transferfile.parser from src/main/application.properties, because each installation must set this property on its own
* Make default payment instrument configurable. Remove constant in companian object.
* replace getBean() statements in main with separate class/bean
* add reasonForTransfer to MoneyTransferService.isDuplicateMoneyTransfer()
* set focus in SearchView of CategorySearchView
* SearchView should stay on top of CategoryList and should not scroll
* increase coverage in gui package
  * how to test screens in Jetpack for Desktop?
* close cmd window after starting app with Finance.bat
* display even and odd rows of money transfers in different colors
* add keyboard support to GUI (use tabs to select GUI controls)
* replace MoneyTransferService with MoneyTransfers class
* validate data before commit to database
* use private _name as MutableState and wrap it with public name as LiveData. Then use name.observeAsState in composable to observe name. Change _name to change the value
* use LazyColumn and items for CategoryList





