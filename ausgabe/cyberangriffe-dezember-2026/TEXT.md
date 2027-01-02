# Cyberangriffe im Dezember 2026: Das sollten Unternehmen jetzt prüfen

## Cyberangriffe im Dezember 2026: Telefonanlagen, Webserver, Arztpraxen

Die Cyberangriffe im Dezember 2026 trafen auch Systeme, die viele kleine und mittlere Unternehmen nutzen. Am 20. Dezember, dem 4. Advent, begannen Angriffe auf STARFACE-Telefonanlagen. Zu diesem Zeitpunkt verbreitete sich auf Windows-Webservern schon ein Wurm, während IONOS einen Einbruch in seine Cloud aufarbeitete.

Wir haben 7 Vorfälle aus dem Dezember ausgewertet, die kleine und mittlere Unternehmen betreffen können. **Zu jedem Vorfall lesen Sie, was Sie jetzt prüfen sollten.** Am Ende steht außerdem eine Checkliste für den Januar.

## 3 Angriffe auf Systeme, die aus dem Internet erreichbar sind

### STARFACE: Schadmodule in Telefonanlagen

Diese Cyberangriffe begannen am 20. Dezember 2026. Gefährdet sind vor allem Anlagen, deren Weboberfläche offen im Internet steht. Die Angreifer installierten Schadmodule und lasen zudem [Zugangsdaten der Telefonanschlüsse](https://www.insys.de/news/starface-angriffe-dezember-2026) aus. Seit dem 23. Dezember gibt es ein Update. Außerdem hat der Hersteller [seinen Partnern Module zur Bereinigung](https://starface.com/sicherheitsvorfall-bei-starface-telefonanlagen/) bereitgestellt.

**Das sollten Sie prüfen:** Das Update schließt zwar die Lücke, entfernt aber keine Schadmodule. Lassen Sie Ihre Anlage deshalb auch nach dem Update untersuchen. Für eine Wiederherstellung eignen sich nur Sicherungen vom 19. Dezember oder früher. Wenn die Anlage befallen war, setzen Sie nach der Bereinigung alle dort hinterlegten Zugangsdaten neu.

### Microsoft: Wurm auf Windows-Webservern

Am 8. Dezember schloss Microsoft eine Lücke in ASP.NET, bekannt als NemesIIS (CVE-2026-142748). Am 15. Dezember meldete [Microsoft](https://www.microsoft.com/en-us/security/blog/2026/12/11/critical-asp-net-iis-vulnerabilities-exploitation-mitigation-microsoft-defender-guidance/) einen Wurm, der diese Lücke ausnutzt und sich selbst verbreitet. [Borns IT-Blog](https://borncity.com/news/nemesiis-wurm-greift-windows-server-an-ueber-3-000-systeme-kompromittiert/) berichtet von über 3.000 betroffenen Servern. Außerdem erschien am 10. Dezember ein weiteres Update für eine zweite Lücke im Webserver IIS.

**Das sollten Sie prüfen:** Beide Updates wirken erst nach einem vollständigen Neustart des Servers. Nur den Webserver neu zu starten reicht daher nicht. Denken Sie auch an eigene Exchange- und SharePoint-Server. Für Windows Server 2012 und 2012 R2 gibt es laut Borns IT-Blog allerdings kein Update. Nehmen Sie solche Server deshalb vom Internet und planen Sie den Ersatz.

### Fortinet: Lücke in der Firewall-Verwaltung

Am 9. Dezember warnte [Fortinet](https://fortiguard.fortinet.com/psirt/FG-IR-26-290) vor einer Lücke in FortiManager und FortiAnalyzer (CVE-2026-147577). Angreifer umgehen damit die Anmeldung an der Verwaltungsoberfläche. Cyberangriffe auf FortiManager hat der Hersteller im Dezember 2026 bestätigt. Die Firewall FortiGate steht jedoch nicht auf der Liste der betroffenen Produkte.

**Das sollten Sie prüfen:** Betroffen sind die Versionen 8.0.1, 8.0.2 und 7.6.8. Die Lücke ist ab 8.0.3 und 7.6.9 geschlossen. Wenn Ihr FortiManager angegriffen wurde, brauchen auch alle darüber verwalteten Firewalls neue Zugangsdaten.

## TeamViewer: Lücke mit der Höchstwertung 10,0

Am 7. Dezember veröffentlichte [TeamViewer](https://www.teamviewer.com/en/resources/trust-center/security-bulletins/tv-2026-1017/) Updates für die Lücke CVE-2026-125690. Für einen Angriff genügten die TeamViewer-ID und eine Verbindung zum Gerät. Dabei musste sich niemand anmelden oder etwas bestätigen. Hinweise auf tatsächliche Angriffe hatte der Hersteller zu diesem Zeitpunkt jedoch nicht.

**Das sollten Sie prüfen:** Auf Windows, macOS und Linux ist die Lücke ab Version 15.84.7 geschlossen. Das gilt für die Vollversion, den Host und QuickSupport. Installieren Sie gleich die neueste Version, da am 22. Dezember [weitere Lücken](https://www.teamviewer.com/en/resources/trust-center/security-bulletins/tv-2026-1020/) gemeldet wurden. Alte QuickSupport-Dateien liegen oft noch im Download-Ordner. Löschen Sie diese daher und laden Sie das Programm vor der nächsten Fernwartung neu.

## IONOS und toom: Wenn es einen Dienstleister trifft

Auch bei IONOS wurde im Dezember 2026 ein Cyberangriff bekannt. Das Unternehmen bemerkte in der zweiten Novemberhälfte einen unbefugten Zugriff auf seine Cloud-Plattform und [informierte am 3. Dezember](https://www.ionos.de/newsroom/news/angriff-durch-cyberkriminelle-bei-ionos-schutzmassnahmen-fuer-kunden-eingeleitet/) die Öffentlichkeit. Die Täter kamen an Zugangs- und Konfigurationsdaten und auf Systeme einzelner Kunden. Ob Kundendaten abgeflossen sind, war bei der Mitteilung noch offen.

Kurz vor Weihnachten [warnte toom seine Kundschaft](https://www.mobiflip.de/datenleck-bei-toom-baumarktkette-warnt-ihre-kunden/). Über einen externen Dienstleister waren Namen und Vorteilskartennummern in fremde Hände gelangt. E-Mail-Adressen, Passwörter und Zahlungsdaten sind [nach bisherigem Stand](https://wortfilter.de/toom-datenleck/) dagegen nicht betroffen.

**Das sollten Sie prüfen:** Schreiben Sie auf, welche Anbieter Ihre Daten speichern oder Zugriff auf Ihre Systeme haben. Notieren Sie außerdem, welche Zugangsdaten Sie im Ernstfall tauschen müssen. Mit einer eigenen Sicherung bei einem zweiten Anbieter oder im Haus kommen Sie auch dann an Ihre Daten, wenn die Cloud ausfällt.

## Ransomware: Cyberangriff auf 41 Praxen im Dezember 2026 bekannt geworden

Zu den Cyberangriffen, die im Dezember 2026 bekannt wurden, gehört auch ein Angriff auf einen Verbund von 41 Arztpraxen und Versorgungszentren in München und Südbayern. Die Ermittler sprechen von [bis zu 225.000 Betroffenen](https://www.it-daily.net/shortnews/ransomware-muenchner-praxen). Ob Patientendaten veröffentlicht wurden, war Anfang Dezember nicht bekannt.

**Das sollten Sie prüfen:** Spielen Sie eine Sicherung testweise zurück und messen Sie, wie lange das dauert. Mindestens 1 Kopie muss getrennt vom Firmennetz liegen, weil Ransomware sie sonst mitverschlüsseln kann. Wie wir das nach der 3-2-1-Regel umsetzen, steht auf der Seite [Datensicherung](https://www.pcd-systems.de/datensicherung/).

## Checkliste nach den Cyberangriffen im Dezember: 7 Punkte für den Januar

- **Telefonanlage:** Das Update vom 23. Dezember ist installiert und die Anlage auf Schadmodule geprüft.
- **Windows-Server:** Die Dezember-Updates sind installiert und jeder Server wurde vollständig neu gestartet.
- **Fernwartung:** Auf allen Geräten läuft die neueste Version, alte QuickSupport-Dateien sind gelöscht.
- **Verwaltungszugänge:** Firewall, Telefonanlage und Server lassen sich nur intern oder per VPN verwalten.
- **Altsysteme:** Alle Server ohne Herstellersupport sind erfasst und der Ersatz ist geplant.
- **Sicherung:** Die Wiederherstellung ist getestet und 1 Kopie liegt getrennt vom Firmennetz.
- **Team:** Alle wissen, dass nach Datenlecks gefälschte Zahlungsaufforderungen kommen können.

Denn mit echten Namen und Kundennummern wirken Phishing-Mails glaubwürdiger. Wie Ihr Team sie erkennt, üben wir in der Schulung [Mitarbeiter-Sensibilisierung](https://www.pcd-systems.de/mitarbeiter-sensibilisierung/).

## Was die Cyberangriffe im Dezember 2026 zeigen: Updates brauchen einen festen Ablauf

Zwischen dem Microsoft-Update und der Meldung über den Wurm lagen 7 Tage. Wer Server nur einmal im Monat aktualisiert, ist bei solchen Lücken also zu spät. Legen Sie deshalb fest, wer Herstellerwarnungen liest, wer Updates einspielt und wer das an Feiertagen übernimmt.

Mit der [IT-Flatrate](https://www.pcd-systems.de/it-flatrate/) übernehmen wir Updates und Überwachung für die vereinbarten Systeme zum monatlichen Festpreis. Wie sich Updates automatisch verteilen lassen, lesen Sie im Beitrag [Automatisches Patch-Management](https://www.pcd-systems.de/automatisches-patch-management-it-sicherheit-in-echtzeit/).

Stand: 2. Januar 2027. Grundlage sind die verlinkten Meldungen der Hersteller und Medienberichte. Maßgeblich sind die aktuellen Hinweise der Hersteller.

### Wie gut ist Ihre IT auf solche Angriffe vorbereitet?

Die [ITQ-Sicherheitsprüfung](https://www.pcd-systems.de/itq-sicherheitspruefung/) umfasst 135 Fragen aus 16 Prüfgruppen. Sie erhalten einen schriftlichen Bericht mit den gefundenen Lücken. **Sie sprechen direkt mit unserem Team in Köln.**

[Jetzt Kontakt aufnehmen](https://www.pcd-systems.de/kontakt/)
