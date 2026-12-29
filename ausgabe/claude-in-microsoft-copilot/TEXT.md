# Claude in Microsoft Copilot: Diese Einstellungen sollten Sie jetzt prüfen

## Microsoft hat Claude in Copilot für viele Firmen eingeschaltet

Copilot arbeitet mit KI-Modellen mehrerer Anbieter. Neben OpenAI gehört Anthropic mit den Claude-Modellen dazu. In der EU war Claude in Copilot jedoch ab Werk gesperrt. **Am 9. Dezember 2026 hat Microsoft diese Voreinstellung umgedreht:** Wenn in Ihrem Unternehmen niemand eine Auswahl getroffen hat, ist Claude jetzt für alle Benutzer freigegeben.

Angekündigt hat Microsoft das im Nachrichtencenter für Administratoren, in der [Meldung MC1546438](https://mc.merill.net/message/MC1546438). Wer dort nicht regelmäßig mitliest, erfährt von der Änderung oft erst, wenn Mitarbeitende Claude in der Modellauswahl sehen.

## Claude in Copilot: Welche Einstellung gilt jetzt bei Ihnen?

Entscheidend ist, was vor dem Stichtag in Ihrem Microsoft-365-Tenant eingestellt war:

- **Nie etwas ausgewählt:** Alle Benutzer dürfen Claude verwenden. Dabei stehen nur Modelle zur Verfügung, die in der EU gehostet werden.
- **Claude war freigegeben:** Der Benutzerkreis ist gleich geblieben. Die Verarbeitung ist dabei auch außerhalb der EU erlaubt.
- **Claude war nur in den Microsoft-365-Apps erlaubt:** Diese Option hat Microsoft gestrichen. Deshalb ist Claude jetzt für alle Benutzer offen, auch mit Verarbeitung außerhalb der EU.
- **Claude war gesperrt:** Es bleibt bei der Sperre.

**Genau hinsehen sollten Firmen, die Claude schon früh getestet haben.** Denn bei ihnen bleibt der Weg aus der EU heraus offen, bis jemand die Auswahl ändert.

## Verarbeitung in der EU: 2 Schalter gehören zusammen

Wenn Sie für Claude in Copilot die Auswahl "innerhalb der EU" treffen, stehen Ihren Mitarbeitenden derzeit 2 Modelle zur Verfügung: Claude Opus 5.5 und Claude Sonnet 5.5. Für alle anderen Claude-Modelle gibt Microsoft diese Zusage jedoch noch nicht.

Der zweite Schalter heißt [Flex-Routing](https://learn.microsoft.com/de-de/copilot/manage/copilot-flex-routing). Wenn er aktiv ist, darf Microsoft Anfragen bei hoher Auslastung in den USA, Kanada oder Australien berechnen lassen. Bei Tenants, die nach dem 25. März 2026 angelegt wurden, ist Flex-Routing ab Werk an. Ältere Tenants sollten den Stand ebenfalls nachsehen. **Erst wenn Flex-Routing aus ist, findet die gesamte Verarbeitung innerhalb der EU-Datengrenze statt.**

Ein dritter Punkt ist ab Werk aus und sollte es ohne Prüfung bleiben: "Anthropic-Modelle mit Datenaufbewahrung". Denn bei diesen Modellen speichert Anthropic die meisten Ein- und Ausgaben bis zu 30 Tage. Außerdem gelten die Verträge von Anthropic statt der Vereinbarung zur Auftragsverarbeitung mit Microsoft.

Der Ort der Verarbeitung beantwortet allerdings noch keine Datenschutzfrage. Ob Personaldaten, Patientendaten oder Mandantenakten in Copilot dürfen, klären Sie mit Ihrem Datenschutzbeauftragten.

## Claude in Copilot freigeben, begrenzen oder sperren?

### Sie setzen Copilot noch nicht gezielt ein

Sperren Sie Claude, bis Sie wissen, wofür Sie es brauchen. Die Freigabe können Sie jederzeit nachholen. Der Copilot Chat, der in vielen Microsoft-365-Abos enthalten ist, läuft trotzdem mit den anderen Modellen weiter.

### Einige Mitarbeitende haben eine Copilot-Lizenz

Geben Sie Claude in Copilot nur für diese Gruppe frei. Ganz sperren hat hier allerdings einen Preis: Die [Agents für Word, Excel und PowerPoint](https://learn.microsoft.com/en-us/copilot/manage/wordexcelppt-agents) in der Copilot-App arbeiten ausschließlich mit Claude. Ohne Freigabe fallen sie deshalb weg, auch bei bezahlter Lizenz.

### Copilot gehört bei Ihnen zum Arbeitsalltag

Eine Freigabe für alle ist vertretbar, wenn die Verarbeitung auf die EU begrenzt und Flex-Routing aus ist. Behalten Sie dabei die Kosten im Blick, denn Copilot Cowork rechnet nach Verbrauch ab. Administratoren können dafür Grenzen je Benutzer oder Gruppe setzen. Cowork läuft auch ohne Claude und nutzt dann die übrigen Modelle.

## Claude in Copilot einstellen: Anleitung in 5 Schritten

Sie brauchen die Rolle KI-Administrator oder Globaler Administrator.

1. **Einstellungen öffnen:** Im Microsoft 365 Admin Center zu Copilot > Einstellungen > Alle anzeigen gehen.
2. **Anbieter wählen:** "KI-Anbieter, die als Microsoft-Unterauftragsverarbeiter fungieren" öffnen und Anthropic auswählen.
3. **Ort festlegen:** Die Modelle auswählen, die innerhalb der EU gehostet werden.
4. **Benutzer festlegen:** Alle Benutzer, bestimmte Benutzer und Gruppen oder keine Benutzer. Mit "Speichern" bestätigen.
5. **Flex-Routing prüfen:** Zurück zu Alle anzeigen, "Flex-Routing in Spitzenlastzeiten" öffnen und nicht zulassen.

Microsoft baut das Admin Center laufend um. Daher können einzelne Bezeichnungen bei Ihnen abweichen.

## Selbst gekaufte Lizenzen gleich mitprüfen

Mitarbeitende können viele Microsoft-Produkte selbst kaufen oder testen, ohne die IT zu fragen. Neue Produkte sind dafür ab Werk freigegeben. Gekaufte Abos verlängern sich zudem automatisch, manche Testversionen gehen nach Ablauf in ein bezahltes Abo über.

Einen Hauptschalter gibt es allerdings nicht. Stattdessen sperrt ein Globaler Administrator [Self-Service-Käufe und Testversionen](https://learn.microsoft.com/de-de/microsoft-365/commerce/subscriptions/manage-self-service-purchases-admins) für jedes Produkt einzeln, in den Einstellungen der Organisation. Bis eine Sperre greift, können 72 Stunden vergehen. Unser Rat: Käufe sperren und die Liste einmal im Quartal auf neue Produkte durchsehen.

## Mitarbeitende brauchen eine klare Regel

Die Technik legt zwar fest, ob Claude in Copilot erreichbar ist. Welche Daten in den Chat dürfen, muss Ihr Unternehmen jedoch selbst festlegen. Eine Seite reicht für den Anfang: erlaubte Werkzeuge, verbotene Daten, Ansprechperson bei Fragen. Was ohne solche Regeln passiert, lesen Sie im Beitrag [Schatten-KI im Unternehmen](https://www.pcd-systems.de/schatten-ki-im-unternehmen-erkennen-und-regulieren/).

Den sicheren Umgang mit KI vermittelt unsere [KI-Kompetenz-Schulung](https://www.pcd-systems.de/ki-kompetenz-schulung/). Wie Ihr Team Copilot in Word, Excel und Outlook einsetzt, zeigt der [Microsoft Copilot Workshop](https://www.pcd-systems.de/microsoft-copilot-workshop/).

## Fazit: Selbst entscheiden statt Voreinstellung übernehmen

Claude in Copilot ist kein Grund zur Sorge, wenn die Freigabe eine bewusste Entscheidung ist. Prüfen Sie 4 Punkte: Benutzerkreis, Ort der Verarbeitung, Flex-Routing und Self-Service-Käufe. Halten Sie das Ergebnis außerdem schriftlich fest. Bei der nächsten Änderung von Microsoft wissen Sie, wo Sie stehen.

Stand: 29. Dezember 2026. Grundlage ist die [Microsoft-Dokumentation zu Claude-Modellen](https://learn.microsoft.com/de-de/copilot/implement/connect-to-ai-subprocessor). Der Beitrag ersetzt keine Rechtsberatung.

### Was ist in Ihrem Tenant eingestellt?

Wir sehen uns die Copilot-Einstellungen gemeinsam mit Ihnen an und setzen um, was Sie entscheiden. **Sie sprechen direkt mit unserem Team in Köln.**

[Jetzt Kontakt aufnehmen](https://www.pcd-systems.de/kontakt/)
