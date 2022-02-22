# Requirements
## Business
* [DONE] add also Verwendungszweck from raw data to MoneyTransfer to know more about the transaction
* improve category suggestion by including Verwendungszweck
* set paymentInstrument via a PaymentInstrumentRule to handle accounts like Nebenkosten and d20cs



## Technical
* replace map of payment instrument rules with list of PaymentInsturmentRule instances
* [DONE] fix deprecation warning in MainWindow.kt: Window() is deprecated
* [DONE] update dependencies



# ToDos
* reuse value of CategoryRule to check also content of reasonForTranfer column, so no changes to CategoryRule is necessary
* separate loading of CategoryRules from CategorySuggestion
* write CategorySuggestion test without database access



# Know-How
* [Top level windows management](https://github.com/JetBrains/compose-jb/tree/master/tutorials/Window_API_new#top-level-windows-management)



# Ideas
* replace getBean() statements in main with separate class/bean
* add reasonForTransfer to MoneyTransferService.isDuplicateMoneyTransfer()


