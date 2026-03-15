# New

# Now
* Print export message also to console
* Export messages should be in German
* Categories in export messages should be in brackes: `Assigned [Spielzeug] (Id: 12) to [Spielzeug] (Row: 20): 20,99`
* Use pull request and release in DoD, instead of manual merge and version wiki page
* Add queries to display same data as in excel
* Update dependencies
* Add scrollbars
* set focus in SearchView of CategorySearchView
* display even and odd rows of money transfers in different colors



# Next
* Remove real data from test data `volksbank_06_rows.csv`
* Check IntelliJ warnings
* replace getBean() statements in main with separate class/bean
* add reasonForTransfer to MoneyTransferService.isDuplicateMoneyTransfer()
* SearchView should stay on top of CategoryList and should not scroll
* replace MoneyTransferService with MoneyTransfers class
* validate data before commit to database



# Later
* Remove transferfile.parser from src/main/application.properties, because each installation must set this property on its own
* Make default payment instrument configurable. Remove constant in companian object.
* increase coverage in gui package
  * how to test screens in Jetpack for Desktop?
* close cmd window after starting app with Finance.bat
* use private _name as MutableState and wrap it with public name as LiveData. Then use name.observeAsState in composable to observe name. Change _name to change the value
* use LazyColumn and items for CategoryList
* add keyboard support to GUI (use tabs to select GUI controls)
