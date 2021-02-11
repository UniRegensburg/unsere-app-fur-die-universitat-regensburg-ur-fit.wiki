Wir versuchen unsere Teammeetings zu protokollieren und diese "Meeting Minutes" hier festzuhalten.

Neue Einträge bitte oben hinzufügen und die Formatierung beachten.

***

### 2021-02-11

marie

**Besprechung mit Alex**

- Anmerkungen zur Demo
  - bessere Lösung für die Größe des iFrame mit youtube-Content finden
  - Verortungsmöglichkeit für Nutzer fehlt: wo bin ich grade in der App?
  - login-Status ist nicht klar
  - landing page (Home) ist nicht als solche erkennbar
  - evtl. noch Zeit in ordentlichere fake-Daten stecken: damit die App auch wirklich wie die App aussieht, die sie werden soll
  - wording: "NDS-Account" evtl. unklar, "RZ-Account" besser?
- Anmerkungen zur Roadmap
  - sehr technisch, kein Plan für die features (wann ist was fertig? was ist der Benefit für user?)
  - mehr in feature-Metapher arbeiten!
  - aus technischer Perspektive ein sinnvoller Plan
- Gleichgewicht finden: fertige App liefern vs. technische Aspekte vollständig verstehen und optimale Lösung finden
- Impressum: später evtl. auf Uni-Impressum verlinken und Formulierungen für z.B. Youtube ergänzen (dafür gibt es Generatoren), derweil App als WIP herausstellen und Alex Daten angeben
- feedback-email: ur.fit.app@mailman.uni-regensburg.de (von Alex eingerichtet, leitet Mails an das dev-Team)
- Upload mit Rollen: vorbereiten und mit unserem Accounts testen
- Ende nächster Woche: Mail an Alex, was er sich in der App anschauen und ausprobieren kann

***

### 2021-01-21

marie

**Besprechung mit Alex**

Welche Formen (automatischer) Tests habt ihr in euren Arbeitsablauf integriert?

- github actions beredet
- Tests sollen aber auch lokal von den Devs durchgeführt werden


Wie sieht der aktuelle CI-Workflow aus? Funktioniert das bereits oder gibt es Probleme?

- CI: möglich Anwendung zu starten so wie sie im repo liegt?
  - git hooks setzen: script auf server, das das repo runterlädt und die Anwendung installiert und startet -> so ein hook kann bei jedem merge in den master laufen (dann kann man die aktualisierte Version im Netz haben) 
  - das geht auch von github actions aus (hooks wären etwas schöner)
  - Fabis Server aus der BA: können wir nutzen, auch per url -> Auslieferung

Könnt Ihr realistisch bis Ende Januar eine erste, lauffähige Version mit ersten implementierten Features eurer Anwendung bereitstellen?

- Design steht, noch nichts implementiert
- unsere App als Container für verschiedene Funktionen -> großer Rahmen, den sollten wir bis Ende Januar haben
- Container schaffen, Webanwendung starten, Login (als erstes, übergreifendes), Features können danach kommen (die gehen dann vlt auch fix, modularisiert ergänzen)
- Meilenstein: nicht leere react-App, sondern Rahmen mit Design (vlt. nur der Startseite)
- CI auch wichtig: dann immer aktuelle Version per URL erreichbar und anschaubar (automatisierter Weg)

Probleme: LDAP

- Server mit DFN-Zertifikat: kein Problem, gibts in der MI (z.B. Wiki-, Projekt-Server)
- müssen ihm technisch sagen, wie das in unserer Anwendung funktioniert
- reverse-proxy vlt wirklich am einfachsten: zertifizierter Server macht LDAP-Anfrage, Anwendung liegt woanders
- sigle-sign on: würde dann über Webserver der Uni laufen (komfortabelste Variante!) -> nochmal beim RZ nachfragen und auf der Homepage schauen!

***

### 2020-01-19

marie

- kurzum: preact funktioniert nicht mit jest, wenn die material components (bzw. dieser [wrapper](https://material.preactjs.com/)) genutzt werden
  - der wrapper ist deprecated, das steht aber leider nicht auf der homepage, sondern im [githup-repo](https://github.com/prateekbh/preact-material-components) -> das nervt!!
- Entscheidung: wir wechseln zu react (Manu pusht das neue Projekt direkt ins repo)
  - direkt das template für PWA (see [this](https://create-react-app.dev/docs/making-a-progressive-web-app/))
- github-action hat Manu schon vorbereitet, pusht er dann auch
- fabi hat coding guidelines und code review guidelines im wiki ergänzt


***

### 2020-01-11

marie

**Designvorstellung für Julia und Ronja**

- Vorstellung der einzelnen Screens (erstmal alle durchgegangen und erklärt)
  - Julia: Favoriten als Startseite vlt. nicht perfekt -> aktuelle Events sollten da auf der Startseite sein (hatten wir aber schon besprochen und nicht als muss festgelegt, soll aber im Hinterkopf sein - könnte dann von anderen erweitert werden)
- leider immer noch keine Antwort der TK bzgl. der Nutzung der Videos/Inhalte
- bei der ADH sind aber einige Online-Kurs (https://www.adh.de/service/hsp-onlinekurse/)
- Logo: soll bis Ende Januar fertig sein
- Mensa: Gespräch in Planung
- "perfektes Design" jetzt nicht so wichtig
- Marie schickt den beiden die Screens, die dann auch genutzt werden dürfen


**Dev-Besprechung**

- Manu hat die github actions ausprobiert
- gibt Probleme mit preact und jest -> das Testing aufzusetzen ist das Problem (nicht die actions)
- ausführen bei jedem Pull Request
- noch nicht alles so ganz klar, aber möglichst viele Unklarheiten geklärt
- code-guidelines: müssen wir besprechen bevor wir zum Programmieren anfangen -> https://developer.mozilla.org/en-US/docs/MDN/Guidelines/Code_guidelines/JavaScript
- Fabi schreib Coding-Guidelines und Review-Guidelines ins Wiki (Workflow and Conventions)

***

### 2021-01-08

by marie

**Besprechung CI/CD-Workflow**

- Review als Teil bzw. Startpunkt -> löst den Workflow aus
- auf jeden Fall ESlint
- automatische Tests sollten vor dem Code Review stattfinden (damit da schon möglichst wenig Fehler/Probleme drin sind)
- Veröffentlichung macht da nicht in jedem Schritt Sinn -> CI vs CD!
  - wie können wir das im Web überhaupt sinnvoll machen? => zip?
  - zip bereitstellen erst, wenn es eine release-Version gibt


**Vorstellung des Designs** (Isi+Marie): Screens von Isi in Axure erstellt

- alle Screens durchgegangen und besprochen
- offen:
  - wo ist die Suche? wie kann man suchen?
  - 'sortieren'-Funktion noch unklar

- feedback:
  - Beschreibungen sinnvoll (im Kategorienmenü) als Untertitel oder info-Button oder _ausklappbares Card-Item_ -> Listenoption besser (2. Variante)
  - sieht gut umsetzbar aus
  - Content-Screen wirkt etwas leer (vlt. nächstes Video drunter anzeigen? an sich aber kein Problem für Nutzer:innen)
  - Text-Content: Möglichkeit zum Bilder einbinden? Formatierung (markdown zu html machbar)?
  - Uploadmaske: per eigener Sub-URL in der App per RZ-Authentifizierung oder extra Passwort
  - Feedback: Eingabe prüfen, um injection und Probleme zu verhindern

**Probleme mit LDAP?**

- "Ich habe gerade mit dem Rechenzentrum telefoniert und für die LDAP-Anfrage an den Server der Uni benötigen wir ein Zertifikat der DFN und für das müssen wir versichern, dass der Server der die Anfrage sendet sicher ist und regelmäßig gewartet wird...Es gibt auch die Möglichkeit einen Server vom Rechenzentrum zu mieten, welcher das gewährleistet, aber der kostet. Eine weitere Möglichkeit wäre die Verifizierung durch einen reverse proxy und single sign-on zu gestalten. Er erkundigt sich und gibt nochmal Bescheid."
- Möglichkeit für erste Implementierung: eigenes User-System mit Checkbox "Bin Mitglied der UR" per firebase authentication
- Probleme müssen klar kommuniziert werden!

***

### 2020-12-21
by marie

- ldap-Plugin für firebase? -> Todo: recherchieren

**Workflow: Reviews**

- rotierendes System mit Möglichkeit zum Überspringen
- Reviewer:in wird direkt im Pull Request in github angefordert
- je nach Notwendigkeit auch noch zweite:n Reviewer:in hinzuziehen (z.B. für Fachwissen)
- Fabi erstellt Guideline, kommt ins Wiki

**Workflow: Aufgabenverteilung**

- issue-Dependencies darstellen, indem man im issue auf andere verweist: z.B. in #10 schreiben "requires #2, #4"
- freie Auswahl

**Workflow: Meilensteine**

- haben schon zwei:
  - Treffen mit Julia am 11.1. zur Präsentation des UI-Design
  - MVP (Minimum Viable Product) bis Ende Januar
- später auch beibehalten und weitere Meilensteine planen

Was ist unser MVP? -> müssen wir noch genau festlegen
> Wikipedia: "Ein Minimum Viable Product, wörtlich ein „minimal überlebensfähiges Produkt", ist die erste minimal funktionsfähige Iteration eines Produkts, das entwickelt werden muss, um mit minimalem Aufwand den Kunden-, Markt- oder Funktionsbedarf zu decken und handlungsrelevantes Feedback zu gewährleisten."

**Trusted Web Activity**

- sollen TWA in unsere Anforderungen aufnehmen
  - must have
  - Fabi schätzt den Aufwand gering ein
  - kommt in die nicht-funktionalen Anforderungen

**Content-Hosting**

- Alex würde Videos nicht auf youtube posten, sondern Server der MI nutzen: Videos über URL adressieren und so einbinden
  - Grund: erwartet besondere Anforderungen an unseren Player (Bsp. Nike-App: Timer, ...)
  - Grund: brauchen eh eine eigene Lösung für Audiodateien
  - planen weiterhin mit youtube (zumindest für MVP) 
  - mögliches rechtliches Problem, wenn die Dateien auf dem MI-Server liegen?

- Audiodateien können nicht auf youtube liegen
  - entweder finden wir eine Audio-Alternative für youtube oder wir hosten selbst
  - selbst hosten scheint uns nicht trivial und hat Potential das ganze Projekt zu verzögern
  - vorerst: hosten über firestore! => MVP
 

Klarstellung: Teams grade nur vorläufig (bis zur KW 2)

***
### 2020-12-21

by Fabi

Teilnehmer: nur Fabi und Alex

Besprechung über den UR-Fit Technologie-Stack:
- Tech-Stack weitestgehend approved
- ergänzung von pupeteer für ui testing
- Vorschlag: für das backend eine geeignete cloud lösung wählen z.b. mongodb atlas oder firebase
- vorzüge firebase:
  - authentifizierung (möglicherweise gibt es ein firebase authentication ldap plugin)
  - firebase realtime database
  - firestore für daten
  - koste würde das rechenzentrum tragen
- Vorschlag für Video und Audiohosting (statt YouTube) von Alex:
  - bereitstellen der videos von einem server der medieninformatik
  - idee: videos liegen auf dem server und sind über eine url addressierbar
  - xml datei für metadaten zu den videos
  - hochladen/verwalten/zugriff über `ftp` mit vermutlich zwei usern: 1) Verwaltung-UrFit, 2) UR-Fit-live
- Themawechsel: Bereitstellung der App in PlayStore als TWA
  - TWA ([Trusted Web Activity](https://developers.google.com/web/android/trusted-web-activity)) in Anforderungsdokumentation (Meinung Alex: must have) mit aufnehmen


***
### 2020-12-18

by Fabi

Besprechung mit Alex zum Thema Code-Conventions und Workflow im Team (ohne Marie):
- Wie erfolgt die Zuweisung von Issues an Programmierer:innen?
- Festlegen von Meilensteinen für die Entwicklung (informel bereits begonnen)
- MVP definieren (Deadline für dieses MVP: Ende Januar)
- Formalisierung des Code-Review-Prozesses:
  - Strategie zur Zuweisung von Reviwer:innen festlegen
  - Ablauf und Inhalte des Code-Reviews festlegen (z.b. auch Beschreibung)
- Dokument für finalen Technologie-Stack anlegen und weitergeben

***
### 2020-12-18

by Fabi

Offener Diskurs über User Interface Gestaltung und Aufbau
- Isi zeigt erste Design Exploration
-> Erstes Konzept: Farbliche Einordnung der verschiedenen Aktivitätenkategorie
- Heidenelkenrot wird leider nicht in das Design mit aufgenommen 😢 
- Buttons vs Icons für Kategriescreen

Übergang zu Arbeitsaufteilung im Team:
- Manu schlägt Aufteilung in kleinere Teams vor
- Festlegen erster Tag-Teams: Vorschlag 2 Leute Backend, 1 Person API-Recherche, 2 Personen User Interface-Design
- Aufteilung: Isi und Marie: UI, Oscar: Frontend Code, Fabi und Manu: Backend
- Teams bleiben erhalten bis 11.01.2021 (Treffen mit Frau Berschik)

Vorläufige technische Festlegungen:
- Javascript als Sprache und preact als Framework
- preact-material-components für das frontend

Ziele bis 11.01.2021:
- Wichtige grundlegende technische und gestalterische Entscheidungen treffen.


***
### 2020-12-11

by marie

- naming conventions gemeinsam durchgegangen und finalisiert ([hier](https://github.com/UniRegensburg/unsere-app-fur-die-universitat-regensburg-ur-fit/wiki/Workflow-and-Conventions) festgehalten)
- Oscar hat React schon ausprobiert (UI dauert da wohl etwas länger...)
- Fabi hat sich schon einige Frameworks angeschaut -> wird die auf einer neuen Wiki-Seite festhalten ([hier](https://github.com/UniRegensburg/unsere-app-fur-die-universitat-regensburg-ur-fit/wiki/Technology-Exploration))
- Nicht-funktionale Anforderungen sollen auch bei [Anforderungen](https://github.com/UniRegensburg/unsere-app-fur-die-universitat-regensburg-ur-fit/wiki/Anforderungen) festgehalten werden -> Fabi

***
### 2020-12-08

by manu

**Sportteam Meeting**

- **webbasierte** app - **nicht** in den appstore
- inhalte sind öffentlich erreichbar, bestimmte nicht öffentlich -> soll nur für studierende erreichbar sein (authentifizierung) siehe game of tuk (uni kaiserslauten)
- wohlbefinden statt stressbewältigung als kategorie
- anbindung über mensa api ([alexs repo](https://github.com/alexanderbazo/URMensa-JSON-API))
- mythencheck verweise auf externe seiten 
- videos der tk müssen noch überprüft werden ob sie auf yt verfügbar sind
  - Videos ADH: [hier](https://www.adh.de/service/hsp-onlinekurse/kurzvideos/) verfügbar, liegen auf Youtube
- anzahl der videos? eigene verschlagwortung oder herausziehen aus informationen

- feedback - rating von videos? pinnwand für studierende?
- impressum + agb -> absprache mit rechtsabteilung
- notifications - möglich auf ios (webapp)?

- event system evt auf website ausgelagert (verlinkung)
- rücksprache bzgl design

**Nachbesprechung**

- Maximale Flexibilität
- Technologie: Websockets? Bidirektionale Unterstützung und Framework , welches dies gut unterstützt
- Erste Überlegungen zu Datenbankgestaltung und Technik (siehe link zu Bild) (NOSQL, Redis?, Mongod? Couch?)
- Aufgabenzuweisung für einzelne Teammitglieder machen.

### 2020-11-30

by marie

**RZ-Account:**

- nur Authentifizierung vs. Zugriff auf Dienste
- Auth: zwei Wege = ldap + single-sign-on (Webanwendungen) -> öffentlich zugängliche Lösung vom RZ
  - bekommt Rückmeldung: ob Daten passen, ob Login klappt
- Dienste: gibt keine API, aber Mails könnte man über entsprechende Protokolle (imap) einbinden
-> technisch möglich, sinnvoll nicht unbedingt (zweiter eMail-Client)

**Framework:**

- wichtig, Android und iOS zu bedienen
- Alex würde Webanwendung (progressive WebApp) empfehlen
- falls es nativ sein soll, eben eher crossplattform
- Framework für WebApp? -> Alex würde die technische Entscheidung dann treffen, wenn die (main) features bekannt sind und feststehen und ein framework suchen, dass progressive webapp unterstützt (Button auf Home-Bildschirm, Offline-Nutzung, ...)
  - zu verstehen eher als Sammlung verschiedener APIs
  - immer im Browser ausgeführt, soll sich aber wie eine native Anwendung anfühlen
  - mobile first ist das wichtigste bei allen Entschiedungen

- Unterschied: soll die über den Playstore (Reviews, Links, ...?)
  - technisch gibt nativ keinen Mehrwert

- für spezielle Features müssen wir einfach nachschauen, ob und wie das umsetzbar ist (z.B. Notifications)
- sollen uns am Ende damit wohlfühlen
- oder falls was wichtiges nicht umsetzbar ist: erstmal nur als Android-App (Alex glaubt, dass wenn dann technische Probleme aufreten, die in jeder Variante zum Problem werden)

- klassische cross-plattform-Entwicklung: xamarin, cordova
- wenn Flutter und Co. eh nur Webtechniken nutzen, bieten die keinen Vorteil
- am Ende müssen wir pragmatische Entscheidung treffen

- müssen liefern, was die Kund:innen und Nutzer:innen wollen -> Kernanforderungen feststellen
- schnell reinarbeiten (Sprache), zügig UI (nativ aussehend) entwickeln -> frameworks anschauen (Tutorials ausprobieren) + Übersicht vorbereiten, dann diskutieren = ingenieurhafte Entscheidung

**Datenbank:**

- kann Uni einen Server bereitstellen, der fähig ist Videos zu speichern? -> Alex: einen Rechner bereitstellen, wo die Videos drauf sind
- Roadmap erstellen, wie die Stakeholder sich das in Zukunft vorstellen
- Alex: einfach auf Youtube hochladen (privat), lässt sich schnell integrieren
- evtl. problematisch, wenn die Videos verteilt sind und wir sie alle an einem Ort brauchen
- auch nochmal ansprechen (so ist nämlich der Anfang sehr schwierig) -> erstmal konzentrieren auf Daten, die in Youtube liegen (aber die Abspielquelle schonmal so konzipieren, dass sie auch anderes könnte)
- Geld: könnte schon da sein (vor allem einmalige Dinge), auf jeden Fall immer kommunizieren -> Alex hat einen Google-Account (den könnte man auch zum Veröffentlichen nutzen)


**ToDos**

- anschauen: https://developer.mozilla.org/en-US/docs/Web/Progressive_web_apps
- Anforderungen klären, Features fix machen -> dann nachschauen, welche Features mit welchem Framework machbar sind

***

### 24-11-2020

by marie

_Besprechung der Anforderungen_ mit Julia und Ronja von URfit

- soll auf jeden Fall in Android und iOS laufen -> webbasierte App am besten (löst Speicherprobleme?)
- Design: bisher Logo fix (Logofamilie: URfit für App), Schrift im corporate Design (geht das?), Farben können wir gemeinsam absprechen und rumprobieren, Struktur von Ronja überlegt und zusammengeschrieben (grundsätzlich noch relativ offen, Blöcke aber gesetzt)
- Profilsystem: anmelden, untereinander verbinden?? Nachrichten schicken?? (Probleme bei Nutzung für Beleidigungen oder DatingApp?!)
- Gamification bei Sportaktivitäten, Inhalte teilen -> Fakultätsmeisterschaften (weit in die Zukunft gedacht)
- Videos sollen bereitgestellt sein (eigene Videos hochladen können? Mit vorheriger Kontrolle?)
- Features schon auch priorisiert (Austausch zum Bsp. weiter hinten, grundsätzliches soll auf jeden Fall rein)
  - Uploadbereich vorstellbar, der aber noch nicht freigeschaltet ist
  - vlt. verschiedene Rollen (Upload zuerst nur für Mitarbeiter:innen möglich)
- Kooperation mit TK und Barmer bestehend/geplant
  - Videos werden uns bereitgestellt
  - Logos müssen auf jeden Fall mit rein!
  - Julia schickt Links für die Mediatheken
  - müssen selbst auch Content hochladen können (begeistert von Rollenaufteilung)
  - Umleitung auf Youtube denkbar (das da dann die Videos geöffnet und abspielbar sind), ist bei ADH auch schon so
- noch nicht klar, welche Infos zu Videos kommen müssen (z.B. soll **nach Zeit geordnet** werden können, Namen sollen gegeben werden) -> **Verschlagwortung zum Filtern**
- Bsp. Yoga soll doppelt drin sein -> also erreichbar über verschiedene Topics
- hätten natürlich gern die "Eier legende Wolfmilchsau"
- fünf große Bereiche im Startbereich -> davon ausgehend
- feedback an sie erstmal wichtiger (Studierendenpartizipation!)
- manche Inhalte sollen mit RZ-Account verbunden werden (direkte Verknüpfung mit dem Profil = nur einmalige Anmeldung)
- "meine Seite": Inhalte schneller zugreifbar dort speichern
- **unsere Einschätzung für Priorisierung ist gefragt**
- Notifications (auch per Einstellungen festlegen), z.B. für Events (grade: Adventskalender) - die auch per App kommunizieren -> erstmal nicht so wichtig
- für Events: extra Bereich "Aktuelles"? Inhalte entweder direkt in App oder auf Website? -> oder eher im Archiv über das man alte Inhalte erreichen kann
- Datenschutz-/Profileinstellungen?
- Zeitmanagement: Tools oder Infos (Bäume pflanzen = Handy nicht nutzen = Gamification)
- Mensa: Speiseplan wohl gut erreichbar, fraglich wie es mit Nährstofftabellen und so aussieht (grundsätzliches Infobereich geht eh, auch ohne explizite Werte)
- Designidee: Leistenmenüs (Reiter) in den einzelnen Blöcken
- **Referenzapps** (als Beispiel): Nike FitnessApp (Nike Training Club)
- Design aber sehr frei, soll auch von uns kommen
- nice to have: Profil mit Zielen, Anmeldung mit RZ-Account
- bei erstem Start: Einstellungen zeigen, Anmeldemöglichkeit, Maßeinheiten, Geschlecht, Datenschutzeinstellung (wer kann mein Profil sehen? …), ABGs bestätigen
- Sprache: deutsch -  später vielleicht noch andere _Sprachen_!
- Rechte/Lizenzen für Videos? - abgeklärt mit TK, ADH, … (unklar, ob das nur in Rahmen verwendet werden darf - sind aber bei den auf der Homepage verfügbar, sollte wohl also gehen, klärt Julia also)
- Recht/_Lizenz_ für die App?!
- Zugriff auf Webmail wär schon wichtig (und würde zur Nutzung motivieren) - denkbar auch Stundenplan oder Kalender (da könnten auch Events drin sein) -> kommt auch auf unsere Kapazitäten an
- Connections (zum RZ oder so) gerne über Julia anfragen

- weiteres Vorgehen: Treffen auf Anfrage unsererseits

_Nachbesprechung_
- welches Framework nehmen wir?
  - flutter auch möglich für WebApp?: https://flutter.dev/docs/get-started/web
- wie können wir RZ-Account verifizieren/authentifzieren?
- müssen unbedingt mit Alex reden, welches Framework wir nehmen!
	
- im Wiki festhalten: user stories/epics als Umsetzung der Anforderugen
- im Wiki festhalten: git flow als workflow
- jedes issue soll eine Programmieraufgabe sein (= Backlog)
- Kanban: project im repo anlegen (mit open/done/…)
- fixer Tag oder Besprechungsslot: Dienstag/Mittwoch sehen grade gut aus
	

**ToDos**

Anforderungen vervollständigen,  in Backlog übertragen und priorisieren

- Anforderungen in Epics+User Stories
- Issues als Backlog anlegen (Gedanken über Priorisierung machen)
-> dann wieder mit Julia und Ronja besprechen für Priorisierung
- Kanban (Projectboard) im Repo anlegen + gleich mit issues verknüpfen
- Meeting mit Alex ausmachen (Mail ist raus)
- Anforderungsdokument von Ronja (Mail ist raus)


***

### 20-11-2020

by marie

_first team meeting_

**Anforderungen**
- nicht so ganz klar (eMail-Funktion fehlt in Übersicht, steht aber im Text -> Anmeldung, Datenschutz?)
- vor Prototypen/Designentscheidungen erstmal absprechen
- nutzbares Backend wird wichtig werden (in der App oder z.B. im Browser?), damit die Kund*innen da Inhalte (Videos, etc?) einfach einpflegen können
-> Anforderungen bzw. Umfang dann mit Alex absprechen (must have/nice to have)

**Mail an Julia Berschick** mit unseren Mailadressen -> Manu
- fragt auch gleich nach Termin zur Besprechung der Anforderungen (Vorschlag: Freitag, 27.11., 16 Uhr)
- klären, was für Daten es (schon?) gibt
- wie heben wir uns von anderen Fitness-Apps ab?

**Branching-Modell, Code Conventions, Workflow...**
- müssen wir uns absprechen und festhalten -> z.B. im github-wiki
- gitflow nutzen?

**cross-plattform**
- flutter von Google
- react native von Facebook

**Auslieferung an Nutzer*innen?**
- per APK im github repo
- in die Stores zu kommen ist wohl schwierig


**ToDos:**

alle -> [flutter](https://flutter.dev/) und [react native](https://reactnative.dev/) anschauen

alle -> mit github-repo vertraut machen

alle -> gitflow anschauen (see tutorial [here](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow))


