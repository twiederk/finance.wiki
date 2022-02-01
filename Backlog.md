* add also Buchungstext;Verwendungszweck from raw data to MoneyTransfer to know more about the transaction
* set paymentInstrument via a PaymentInstrumentRule to handle accounts like Nebenkosten and d20cs
* apply OPEN/CLOSE to `MoneyTransferService.filterMoneyTransfer(List<Predicate>)`
  * `class DuplicateFilter: Predicate`
* fix deprecation warning in MainWindow.kt: Window() is deprecated. Use new Composable Window API (https://github.com/JetBrains/compose-jb/tree/master/tutorials/Window_API_new)
* set focus in SearchView of CategorySearchView
* display version in banner
* SearchView should stay on top of CategoryList and should not scroll
* how to test screens in Jetpack for Desktop?
* increase coverage in gui package
* close cmd window after starting app with Finance.bat
* display even and odd rows of money transfers in different colors
* display valuta in german date format
* add keyboard support to GUI (use tabs to select GUI controls)
* replace map of payment instrument rules with list of PaymentInsturmentRule instances
* sort payment instruments alphabetically
* replace MoneyTransferService with MoneyTransfers class
* validate data before commit to database

* use private _name as MutableState and wrap it with public name as LiveData. Then use name.observeAsState in composable to observe name. Change _name to change the value
* use LazyColumn and items for CategoryList





