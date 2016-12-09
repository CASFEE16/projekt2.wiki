# Projektantrag

Name: Projekt 2 "Radio-App"

## Beschreibung

Die Applikation soll Radio Moderatoren bei der Recherche, Durchführung und Nachbearbeitung 
von Radio Sendungen unterstützen. 

Sie richtet sich in erster Linie an Moderatoren einer Sendung, wenn genügend Zeit zur Verfügung steht werden aber auch Funktionen für Hörer integriert.

## Module

### Modul Benutzerverwaltung

Moderatoren können von anderen Moderatoren eingeladen werden (Email).
Hörer von Radiosendungen können sich registrieren und ihr Konto verwalten.

### Modul Beitragsvorschläge (Moderatoren, Hörer)

Moderatoren und Hörer können Beitragsvorschläge erfassen, z.Bsp. 
* Links zu Webseiten
* Zeitungsartikel
* Youtube Videos

Sie können ihre eigenen Beiträge bearbeiten, löschen und kategorisieren und die Beiträge von anderen Benutzern ansehen und bewerten.

### Modul Recherche (Moderatoren)

Moderatoren können die Beiträge für eine nächste Sendung merken, Kommentare dazu erfassen und für eine Sendung planen.

Sie können Kategorien erfassen und Beiträge zu Kategorien hinzufügen.

### Modul Sendung (Moderatoren)

Moderatoren können Sendungen erfassen und Beiträge einer Sendung zuordnen. 
Während der Sendung können sie gebrachte Beiträge markieren und den Sendungsverlauf kontrollieren, z.Bsp. mit einem Timer, offenen Beiträgen, etc.
Nach der Sendung können sie die Sendung und die Beiträge in einer Sendungsübersicht für die Hörer veröffentlichen.

### Modul Frontpage

Dieses Modul soll alle anderen Module integrieren. Es bietet zudem:
* Login / Logout für Moderatoren und Hörer
* Eine Sendungsübersicht sowie die Beiträge vergangener und ev. zukünftiger Sendungen mit zugehörigen Links, etc.
* Eine Liste der eingestellen Vorschläge mit verschiedenen Sortierungsmöglichkeiten (beliebteste, neuste, etc)

### Modul Integration

Die Sendungen / Beiträge werden z.Bsp. in Form eines REST APIs zur Verfügung gestellt, so dass sie auch in anderen Web-Applikationen eingebunden werden können. Z.Bsp. wenn sie auf einer bereits existierenden Webpage integriert werden sollen.


