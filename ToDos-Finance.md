# Requirements
## Business
* [DONE] Add adapter to load data from Volksbank


## Technical



# ToDos
* Fix error
```
Exception in thread "main" java.lang.reflect.InvocationTargetException
        at java.base/jdk.internal.reflect.NativeMethodAccessorImpl.invoke0(Native Method)
        at java.base/jdk.internal.reflect.NativeMethodAccessorImpl.invoke(NativeMethodAccessorImpl.java:64)
        at java.base/jdk.internal.reflect.DelegatingMethodAccessorImpl.invoke(DelegatingMethodAccessorImpl.java:43)
        at java.base/java.lang.reflect.Method.invoke(Method.java:564)
        at org.springframework.boot.loader.MainMethodRunner.run(MainMethodRunner.java:49)
        at org.springframework.boot.loader.Launcher.launch(Launcher.java:108)
        at org.springframework.boot.loader.Launcher.launch(Launcher.java:58)
        at org.springframework.boot.loader.JarLauncher.main(JarLauncher.java:88)
Caused by: java.lang.NullPointerException
        at com.d20charactersheet.finance.domain.PaymentInstruments.findPaymentInstrumentById(PaymentInstruments.kt:18)
        at com.d20charactersheet.finance.service.PaymentSuggestionDb.suggestPaymentInstrument(PaymentSuggestionDb.kt:47)
        at com.d20charactersheet.finance.service.PaymentSuggestionDb.suggestPaymentInstrument$lambda-1(PaymentSuggestionDb.kt:32)
        at java.base/java.util.ArrayList$ArrayListSpliterator.forEachRemaining(ArrayList.java:1625)
        at java.base/java.util.stream.ReferencePipeline$Head.forEach(ReferencePipeline.java:658)
        at com.d20charactersheet.finance.service.PaymentSuggestionDb.suggestPaymentInstrument(PaymentSuggestionDb.kt:31)
        at com.d20charactersheet.finance.FinanceApplicationKt.main(FinanceApplication.kt:42)
        ... 8 more
```

* Document how to build application 
  * Gradle: bootJar
* Document how to deploy app
  * Copy fincance-x.xx.x.jar to C:\Daten\Finanzen\Umsaetze and C:\Daten\Finanzen\Eltern\ElternUmsaetze
  * Update version Finance.bat and FinanceEltern.bat
  * Delete old jar



# Know-How



# Ideas
* Update dependencies
* Check IntelliJ warnings
* Remove transferfile.parser from src/main/application.properties, because each installation must set this property on its own

