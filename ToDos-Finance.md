# Requirements
## Business
* Add adapter to load data from Volksbank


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

| ING | Volksbank | RawMoneyTransfer |
|-----|-----------|------------------|
|Buchung | Buchungstag|entryDate|
|Valuta | Valutadatum|valutaDate|
|Auftraggeber/Empfänger | Name Zahlungsbeteiligter|recipient|
|Buchungstext | Buchungstext|postingText|
|Verwendungszweck | Verwendungszweck|reasonForTransfer|
|Betrag | Betrag|amount|
|Währung | Währung|currency|


|Buchungstag|Valutadatum|Name Zahlungsbeteiligter|Buchungstext|Verwendungszweck|Betrag|Waehrung|
|-----------|-----------|------------------------|------------|----------------|------|--------|
|30.08.2024|31.08.2024||ABSCHLUSS|Abschluss per 31.08.2024|-13,9|EUR|
|30.08.2024|30.08.2024|Lastschrift aus Kartenzahlung|Basislastschrift|ALLDRINK GMBH/Heidelberg/DE29.08.2024 um 12:35:28 Uhr 68052603/182831/ECTL/      67092300/0033108036/0/1224|-20,94|EUR|
|30.08.2024|30.08.2024|Bundeskasse - Dienstort Trier -|Gehalt|Zahltag Versorgung 09-202403141003-2024-45012908-041914 EREF: 03141003-2024-45012908-041914|3300,58|EUR|
|30.08.2024|30.08.2024|Deutsche Post AG NL Renten Service|Gehalt|66519094270190103 VBL-RENTE 09.2024 BRUTTORENTE  721,70 KV-BEITRAG  88,82 PV-BEITRAG 24,54 EREF: PANR66519094270190103|608,34|EUR|
|30.08.2024|30.08.2024|Deutsche Post AG NL Renten Service|Gehalt|97061310339W00011 RV-RENTE  08.2024 EREF: PANR97061310339W00011|155,61|EUR|
|30.08.2024|30.08.2024|Deutsche Post AG NL Renten Service|Gehalt|97061190942D50911 RV-RENTE  08.2024 EREF: PANR97061190942D50911|1633,97|EUR|

* Buchung;Valuta;Auftraggeber/Empfänger;Buchungstext;Verwendungszweck;Betrag;Währung
* Bezeichnung Auftragskonto;IBAN Auftragskonto;BIC Auftragskonto;Bankname Auftragskonto;Buchungstag;Valutadatum;Name Zahlungsbeteiligter;IBAN Zahlungsbeteiligter;BIC (SWIFT-Code) Zahlungsbeteiligter;Buchungstext;Verwendungszweck;Betrag;Waehrung;Saldo nach Buchung;Bemerkung;Kategorie;Steuerrelevant;Glaeubiger ID;Mandatsreferenz





# Know-How



# Ideas
* Update dependencies
* Check IntelliJ warnings

