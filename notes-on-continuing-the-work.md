Hier sind einige Informationen zusammengetragen, die für die Fortsetzung der Arbeit an der URfit-App relevant sein könnten.

***

## Ideen

**Erweiterung der ContentCard um ein Bild**

- die [React Card component](https://material-ui.com/components/cards/) bietet die Möglichkeit ein Bild als <[CardMedia](https://material-ui.com/api/card-media/)> einzubinden
- Codebeispiel [hier](https://material-ui.com/components/cards/#complex-interaction) zu finden
- die Karten für die Mensagerichte können natürlich auch um Bilder erweitert werden (Bilder sind teilweise beim stwno verfügbar)

**Nährstofftabellen**

- es war im Gespräch, ob man vom stwno zusätzlich zum Speiseplan auch Nährwerttabellen bekommen kann
- bis zum Abschluss der Arbeit des Teams im April 2021 lagen diese Informationen noch nicht vor

**Suchen/Filtern**

- eine globale oder lokale (alle Inhalte vs. Inhalte einer (Sub-)Kategorie) Suche nach Titel, Länge oder Tags würde Nutzer:innen einen Mehrwert bringen
- eine Filterfunktion mit diesen drei Attributen würde den gleichen (oder sogar mehr?) Mehrwert bringen
- wird nicht nativ von Firestore unterstützt, kann aber durch verschiedene Frameworks ermöglicht werden

**Sortieren der Inhalte**

- die Anforderung, die Inhalte nach Länge zu sortieren, konnte in der gegebenen Zeit nicht mehr umgesetzt werden (siehe Issue #131)
- eine Möglichkeit nach verschiedenen Attributen zu sortieren, würde für Nutzer:innen auf jeden Fall einen Mehrwert bieten
- von Firestore wird ein solcher Use Case sehr gut unterstützt

**Gamification**

- alle möglichen Arten der Gamification sind denkbar
  - z.B.: Punkte für Übungen, Punkte für Mahlzeiten, Punkte für Pausen, ..., Wochenübersicht, statistische Auswertung, ...

**Erweiterung der Einstellungen**

- nur bei neuen Features sinnvoll möglich
- z.B. für Personalisierung: Profil, Benachrichtigungen, Präferenzen

**Notifications**

- z.B. für Meldungen und Erinnerungen
- sollten "personalisierbar" sein, z.B.: Wie oft dürfen Notifications gesendet werden? Für welche Infos will ich Notifications?

**Events**

- einpflegen von Events als Admin: für (besondere) Events des Sportzentrums und der AG Campus MOBIL
- Benachrichtigung per Notification denkbar
- Darstellung auf "Meine Seite" denkbar
  - das würde "Meine Seite" inhaltlich auch aufwerten (wäre dann nicht "nur noch" Favoritensammlung)
- Zugriff auf vergangene Events in einem Archiv denkbar

**Profil**

- Anlegen eines nutzbaren Profils (mindestens mit Name und Bild)
- Ideen zu Features: persönlichen Ziele setzen, Forstschritt zu persönlichen Zielen einsehen
- könnte auch ein erster Schritt zur Kommunikation mit anderen Nutzer:innen sein
  - z.B. auch zum Inhalte teilen (in-app), Erfolge mitteilen, gemeinsame gesunde Wochen, ...

**System zum Vorschlagen bestimmter Inhalte**

- verschiedene Ideen dazu: vom Admin vorgeschlagene Inhalte, neue Inhalte, passender Inhalte auf Basis früherer Aktivität

**Rollensystem für den Upload**

- es ist möglich (und womöglich sinnvoll) nur bestimmten Nutzer:innen Zugang zum Upload-Screen zu geben
- die Voraussetzungen dafür sind schon geschaffen
  - während des Authentifizierung werden aktuell claims gesetzt, eine Abfrage nach "admin" ist damit möglich
  - auch an anderen Stellen könnte diese Rollenunterscheidung implementiert werden

Die ursprünglich gesammelten Anforderungen sind [hier](https://github.com/UniRegensburg/unsere-app-fur-die-universitat-regensburg-ur-fit/wiki/Anforderungen) festgehalten worden.

## Potentielle Probleme (und ihre Lösungen)

**Wie "schlimm" ist es, wenn firebase nicht genutzt werden kann oder darf?**

- Der Wechsel von Firebase zu einer alternativen Datenbanktechnologie ist möglich, allerdings werden die mächtigen Funktionen von Firebase (caching, event driven updates, etc.) vielseitig eingesetzt.
- Ein Wechsel wäre mit erheblichem Arbeitsaufwand verbunden.

**Was ist, wenn die App nicht mehr auf dem Server der Medieninformatik laufen soll?**

- Die App kann auf jedem beliebigen Linux-Server laufen.
- Die entsprechenden Prozesse und Konfigurationen müssen auf den neuen Server überführt bzw. eingerichtet werden.
- Für die Authentifizierung über die Server der Universität Regensburg wird ein zertifizierter Server der Universität Regensburg benötigt (ob dieser Server Teil der Medieninformatik oder des Rechenzentrums ist, spielt dabei keine Rolle).

**Was ist zu tun, damit die App als _trusted web app_ im Appstore aufgeführt werden kann?**

- Hinweise hierzu sind [hier](https://github.com/UniRegensburg/unsere-app-fur-die-universitat-regensburg-ur-fit/wiki/Guidelines-regarding-TWA) festgehalten.