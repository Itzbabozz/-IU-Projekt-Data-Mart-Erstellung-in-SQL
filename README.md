# -IU-Projekt-Data-Mart-Erstellung-in-SQL
Öffentliches Code Repository zum Kurs DLBDSPBDM01_D von Maxim P*******

Installationsanleitung
Öffne die offizielle PostgreSQL-Webseite: https://www.postgresql.org/download/
Wähle dein Betriebssystem (Windows, Linux oder macOS).
Lade den passenden Installer herunter. Im Projekt wurde PostgreSQL 18 verwendet.
Starte die Installation.
Wähle PostgreSQL Server und pgAdmin 4 aus, sofern der Installer diese Auswahl anbietet.
Lege ein Passwort für den Datenbankbenutzer postgres fest.
Behalte den vorgeschlagenen Port 5432 bei, sofern dieser nicht bereits belegt ist.
Schließe die Installation ab.
Vor der Ausführung muss PostGIS für die verwendete PostgreSQL-Installation verfügbar sein.
Unter Windows kann die Erweiterung beispielsweise über Stack Builder installiert werden. Unter Linux und MacOS erfolgt die Installation über das jeweilige Paketverwaltungssystem.
Im Falle des Projekts wurde es einfach über die offizielle PostGIS Webseite installiert: https://postgis.net/documentation/getting_started/#installing-postgis
Ohne installierte PostGIS-Erweiterung kann das SQL-Skript nicht vollständig ausgeführt werden.
Öffne pgAdmin 4 im installierten PostgreSQL Ordner.
Verbinde dich mit deinem PostgreSQL-Server.
Gib das zuvor festgelegte Passwort ein.
Klicke mit der rechten Maustaste auf Databases.
Wähle Create Database.
Vergib den Datenbanknamen: bookshare_db
Bestätige mit Save
Lade die bereitgestellte Datei Buchtausch.sql auf den Computer herunter.
Öffne pgAdmin 4.
Wähle links die Datenbank bookshare_db aus.
Öffne über die rechte Maustaste das Query Tool.
Klicke im Query Tool auf das Öffnen-Symbol und wähle Buchtausch.sql aus.
Kontrolliere, dass die Verbindung zur richtigen Datenbank besteht.
Starte die Ausführung über das Symbol Execute (F5).
Warte, bis die Ausführung abgeschlossen ist.
Nach erfolgreicher Ausführung sollte die Datenbank 13 Tabellen enthalten, die unter Tables einsehbar sind.
Falls Sie die Suchfunktion nutzen oder die Datenbank durch SQL-Statements verändern wollen müssen sie zunächst diesen Befehl in dem Terminal vom pgAdmin Tool ausführen: 
SET search_path TO bookshare, public
Wenn alles funktioniert hat, sollten sie die Datenbank in PostgreSQL importiert haben und können nun durch SQL-Abfragen mit der Datenbank interagieren.
