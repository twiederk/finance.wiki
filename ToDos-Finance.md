# Requirements
## Business
* [DONE] add also reasonForTransfer (Verwendungszweck) from raw data to MoneyTransfer to know more about the transaction
* improve category suggestion by including reasonForTransfer
* set paymentInstrument via a PaymentInstrumentRule to handle accounts like Nebenkosten and d20cs



## Technical
* replace map of payment instrument rules with list of PaymentInsturmentRule instances
* [DONE] fix deprecation warning in MainWindow.kt: Window() is deprecated
* [DONE] update dependencies



# ToDos



# Know-How
* [Top level windows management](https://github.com/JetBrains/compose-jb/tree/master/tutorials/Window_API_new#top-level-windows-management)



# Ideas
* replace getBean() statements in main with separate class/bean
* add reasonForTransfer to MoneyTransferService.isDuplicateMoneyTransfer()


