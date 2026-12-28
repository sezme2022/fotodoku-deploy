# FotoDoku PDF

Fotodokumentationen im Browser erstellen. Die Installation benötigt Docker Standalone auf Linux AMD64, Portainer und eine Internetverbindung für Lizenzprüfung und Updates. Nur im geschützten internen Netz betreiben. Der HTTPS-Port ist standardmäßig auf allen Host-Schnittstellen erreichbar.

## Schnellstart

1. In Portainer unter **Stacks → Add stack → Repository** einen Stack namens `fotodoku` anlegen. Die HTTPS-Adresse dieses öffentlichen Repositorys kopieren und ohne Anmeldung eintragen. Branch `refs/heads/main`, Compose-Datei `docker-compose.yml`.
2. **GitOps updates** einschalten. **Polling** wählen, beispielsweise alle 30 Minuten. Die Option zum erzwungenen Neuaufsetzen ausgeschaltet lassen. **Deploy the stack** wählen. Falls Portainer die Git-Quellen separat verwaltet, unter **GitOps → Sources → fotodoku-deploy → Settings → Edit** auch **Enable polling** aktivieren und das Intervall speichern.
3. In Portainer **Stacks → fotodoku → Containers** öffnen. Beim Container **fotodoku-setup-1** auf das Blattsymbol **Logs** klicken. Bei einem anderen Stacknamen ändert sich der Teil vor **-setup-1**. Der erfolgreiche Abschluss mit Exit-Code 0 ist normal. Den letzten Eintrag **Setup-Code bis zum ersten Passwortwechsel** verwenden. Solange kein eigenes Passwort gespeichert ist, erzeugt jeder Start des Setup-Containers einen neuen Code. Den Code vertraulich behandeln und den SHA-256-Fingerabdruck des Zertifikats prüfen.
4. Die Serveradresse im Browser über HTTPS an Port **18125** öffnen. Beim selbstsignierten Zertifikat vor der Eingabe den Fingerabdruck abgleichen. Unter **Einrichtung** mit dem Setup-Code anmelden und ein eigenes Konfigurationspasswort festlegen.
5. **Lizenz beantragen oder verlängern** öffnen, den Mailentwurf um den Empfänger ergänzen oder die Registrierung dem Anbieter übergeben. Bei neuen Registrierungen nach der Freigabe **Aktivierung prüfen** wählen. Für ältere Registrierungen unter **Aktivierungsdatei für ältere Registrierungen** einmalig die vertrauliche Datei (.lic oder .json) einspielen. Anschließend Logo, Firmenanschrift, Überschrift und Farbe speichern.

Das Zertifikat gilt ein Jahr. Bei Änderungen des Servers oder vor Ablauf ein passendes Zertifikat bereitstellen. Optional lassen sich der veröffentlichte Port über `HTTPS_PORT` und der Empfänger für Anfragen über `LICENSE_EMAIL` einstellen.

## Updates und Daten

Der Stack verwendet festgelegte Image-Prüfsummen. Portainer übernimmt neue Freigaben über Änderungen an der Compose-Datei. Während eines Updates kann die Anwendung kurz ausfallen. Den Stacknamen beibehalten, die benannten Volumes sichern und bei Updates erhalten. Sie enthalten auch vertrauliche Aktivierungsdaten.

Der öffentliche Download umfasst keine Lizenz. Die Nutzung der Software erfordert eine Freigabe für die jeweilige Installation.
