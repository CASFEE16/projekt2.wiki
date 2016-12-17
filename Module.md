# Architektur

Angular 2 Applikation mit einem Firebase Backend.

Der Aufbau der Angular 2 Applikation basiert auf Angular Modulen und orientiert sich am Angular 2 Style Guide (https://angular.io/styleguide).

# Module
Siehe auch
* https://angular.io/docs/ts/latest/guide/ngmodule.html
* https://angular.io/styleguide#!#app-structure-and-angular-modules

## Core Modul
Basis Services und Komponenten, die in der ganzen Applikation benötigt werden, aber nur einmal im App-Modul importiert werden.
* https://angular.io/docs/ts/latest/guide/ngmodule.html#!#core-module
* https://angular.io/styleguide#04-11

## Shared Modul (Top-Level)
Services, Komponenten, etc die in verschiedenen anderen Modulen benötigt werden.
Enthält auch die Komponenten für das Layout der Applikation.
* https://angular.io/docs/ts/latest/guide/ngmodule.html#!#shared-module
* https://angular.io/styleguide#04-10

## Features Modules
Mehrere Module für die eigentliche Applikation.
* https://angular.io/styleguide#04-09

### User Modul
Alles was mit der Benutzerverwaltung zu tun hat.

### Front Module
Generelle Seiten auf der Webseite wie Home-Seite, Impressum, Support, etc.

### (Weitere Module hier dazufügen)
...

