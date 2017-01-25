# Daten aus der SQLite Datenbank exportieren
* in der bisherigen Umgebung das folgende Kommando ausführen: `./manage.py dumpdata --indent 2 > all.json`

# Docker-Container vorbereiten
* starte deine neue Docker-Umgebung mit `docker-compose up`
* liste die laufenden Docker Container auf `docker ps` und finde den django container
* verbinde dich auf den Container: `docker exec -it ofmhelper_django_1 bash`
* zunächst die Datenbank initialisieren: `./manage.py migrate`
* danach kannst du den Container wieder verlassen und dich zur PostgreSQL verbinden:
  da der Port nach außen sichtbar ist, kannst du von deinem Hostsystem aus einfach das hier machen `psql -h localhost -p 5432 -U postgres`
* bestehende Daten im Container löschen: (Statements einzeln ausführen)

  `delete from django_site;`

  `delete from auth_permission;`

  `delete from django_content_type;`

  `delete from auth_user;`

  `delete from south_migrationhistory;`

  bei manchen dieser Befehle kann es zu diesem Fehler kommen `ERROR:  relation XXX does not exist`. Das kann ignoriert werden.


# Daten in Docker-Container importieren
* die zuvor exportierten Daten von deinem Hostsystem in den Container kopieren: `docker cp ./all.json ofmhelper_django_1:/tmp/all.json`
* verbinde dich wieder zum django Container: `docker exec -it ofmhelper_django_1 bash`
* die Daten in die Applikation importieren: `./manage.py loaddata /tmp/all.json`
* Fertig :)