Stellen:
Stellen aus dem BE:
Systemnachricht "so geht's weiter"
Registrierung: Beratungsstellen mit Beschreibung aus der Datenbank
Passwort vergessen Prozess → Keycloak
E-Mail Texte, Subjects
Consulting type json 
Welcome message Text
Welcome Screen (vor der Registrierung)
Title (zB für die weitere Registrierungen für Ratsuchende im Profil)
Zusatzangaben bei "so geht's weiter" (zB in der Sucht)
Spielregeln im Gruppenchat (zB Kreuzbund)


Video-Calls (Jitsi)
Video-Link kopieren
Logo (Beratung & Hilfe) svg in allen Sprachen?
e2ee Text auf hover


Alle anderen Stellen sind im FE
Sprachumstellung
pro User speichern (Datenbank)
Spracheinstellung speichern im Local Storage


NICHT ÜBERSETZT WIRD
Content von den Beratern
Nachrichten
Beschreibung Termine
Topic (Beschreibung der Gruppenchats)
Abwesenheitsnotiz
Übersetzungsprozess
Konzept (Texte) werden in deutsch formuliert (FE Texte in figma & BE Texte im Ticket)
Übersetzung mit deepl oä. Translator Programm
Check von Muttersprachler (oder fließend sprechender/ schreibender Person)
Deadline für Übersetzungen um Feedback nach dem Check einzuarbeiten (>2WT vor Sprintende)
Offene Fragen
Alle Routen auf englisch oder bleibt deutsch? @POs - deutsch lassen
Welche Sprachen genau sollen initial nutzbar sein? @POs - [Jörn Hoffmann](https://collaboration.virtual-identity.com/display/~joern.hoffmann@diakonie.de) und [Christoph Langer](https://collaboration.virtual-identity.com/display/~christoph.langer@caritas.de) stimmen es ab.
Werden Beratungsstellen übersetzt? (Name und Beschreibung zB Schwangerschaftberatung Freiburg → Pregnancy consulting Freiburg) @POs - Beratungsstellenname bleibt auf Deutsch - Beratungsfeld (consultingType) wird übersetzt - Beschreibung muss im ersten Schritt nicht übersetzbar sein, mittelfristig aber schon 
Im Warteraum: Ratsuchende_r 24 übersetzten oder generellerer Name? @POs - Lassen wir auf deutsch
Wer macht die Übersetzung? @POs - Übersetzung wird vom Fachbereich final freigegeben - [Jörn Hoffmann](https://collaboration.virtual-identity.com/display/~joern.hoffmann@diakonie.de) nimmt es mit zum Migrationsbereich - [Christoph Langer](https://collaboration.virtual-identity.com/display/~christoph.langer@caritas.de) klärt es im Lenkungsausschuss/Begleitgruppe
Wie gehen wir mit neuen Features und der Übersetzung um? @POs - siehe oben dran
Wie gehen wir mit langen Texten um? (Bisher noch nichts identifiziert)


Beantwortete Fragen

Monitoring bei Sucht und u25. Woher kommen die Texte? [Alexander Benz (EXTERNAL)](https://collaboration.virtual-identity.com/display/~alexander.benz.ext@virtual-identity.com)
Texte kommen aus dem Frontend, es findet ein Mapping zwischen den BE Werten/IDs und den Übersetzungen statt. 
Zusatzangaben bei "so geht's weiter" (zB in der Sucht) wird das noch verwendet? [Alexander Benz (EXTERNAL)](https://collaboration.virtual-identity.com/display/~alexander.benz.ext@virtual-identity.com)
Texte kommen aus dem ConsultingTypeService über die /full API und werden im BE in der consultingType.json gepflegt.
Unterstützt jitsi die Mehrsprachigkeit? Kann sie Sprache mitgegeben werden. [Alexander Benz (EXTERNAL)](https://collaboration.virtual-identity.com/display/~alexander.benz.ext@virtual-identity.com)
Jitsi hat einige Sprachen out of the box dabei: https://github.com/jitsi/jitsi-meet/blob/master/lang/languages.json
Setzen der Sprache kann dann über einen URL Parameter erfolgen: ?lang=fr&jwt=...