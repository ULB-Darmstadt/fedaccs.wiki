# Projekt „Kooperative Bibliotheksnutzung mit FOLIO“ (FedAccs)

Gefördert vom Hessischen Ministerium für Wissenschaft und Kunst in den Jahren 2020/21.

In einem Bibliotheksverbund, der FOLIO einsetzt, können mittels der Projektergebnisse die Identitäten der Nutzenden aus den Identity Management (IDM)-Systemen der verbundenen Hochschulen im Bibliothekssystem genutzt werden, es sind für die Nutzenden kein Anlegen mehrerer Konten zur Nutzung mehrerer Bibliotheken mehr notwendig und auch für die Bibliotheken entfällt der Aufwand und die Kosten der Generierung von Nutzerkonten für hochschulexterne Nutzenden. Die Nutzung der Daten aus den IDM-Systemen erlaubt es zudem dem Grundsatz der Datensparsamkeit umzusetzen: im Bibliothekssystem FOLIO werden nur noch minimale personenbezogene Daten, die für die gewöhnliche Bibliotheksnutzung sind, gespeichert (Name, Emailadresse). Weitere Daten werden nur nach Bedarf bei den IDM-Systemen abgerufen (z.B. Adressdaten im Fall ausstehender Mahngebühren).

###  Software-Implementierung

Insgesamt wurde das Backend von FOLIO an zahlreichen Stellen geändert und das Frontend entsprechend angepasst und teils neu erarbeitet. Die Arbeiten am Backend wurden nach den Vorgaben der ULB Darmstadt von Knowledge Integration Ltd. (K-Int) durchgeführt, die Arbeiten am Frontend großteils durch die ULB selbst.  

Die Implementierung der kollaborativen Bibliotheksnutzung in den entsprechenden FOLIO-Modulen steht in diesen GitHub-Repos frei zur Verfügung:
•	https://github.com/ULB-Darmstadt/mod-login-saml
•	https://github.com/ULB-Darmstadt/ui-tenant-settings
•	https://github.com/ULB-Darmstadt/ui-sso
•	https://github.com/ULB-Darmstadt/stripes-core
