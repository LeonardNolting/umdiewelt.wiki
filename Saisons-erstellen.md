1. in Google Cloud->Um Die Welt->Functions fast alle Functions löschen (NICHT die ext-..., die ist für E-Mails da)
2. warten, bis alle gelöscht wurden (evtl. Seite neu laden), dauert ein paar Minuten höchstens
3. in Firebase->Datenbank /spezifisch komplett löschen
3. sobald gelöscht, in Intellij->Um Die Welt gehen
3.1 master auschecken
3.2 ggf. (bei neuem computer) https://firebase.google.com/docs/functions/get-started?hl=de#set-up-node.js-and-the-firebase-cli befolgen, um firebase functions deployen zu können
3.3 `firebase deploy --only functions` ausführen
4. auf website als admin einloggen und "Neue Saison anlegen" klicken
(Anzahl Runden wird einfach nicht berücksichtigt, hat keinen Effekt)

Das Ganze ist nötig, da beim Löschen von /spezifisch normalerweise haufenweise cloud functions getriggered werden (z.B. für jede Strecke "passeStreckeUndAnzahlStreckenAn-decrement"). In den obigen Schritten werden also die functions temporär deaktiviert (gelöscht), dann die schwierige Operation durchgeführt, dann die functions wieder aktiviert (deployed).