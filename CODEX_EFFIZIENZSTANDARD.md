# CODEX_EFFIZIENZSTANDARD.md — Allgemeinverbindlicher Standard V2.2
Stand: 2026-11-20. Gilt für Codex-, Work- und sonstige agentische Entwicklungsarbeiten in diesem Repository, soweit der konkrete Auftrag dies erlaubt.

## Priorität und Grenzen
Dieser Standard ergänzt AGENTS.md, projektspezifische Arbeitsanweisungen, Sicherheits- und Datenschutzvorgaben, Lizenzanforderungen, Tests und konkrete Nutzeraufträge. Strengere Schutz- und Abnahmevorgaben haben Vorrang. Keine selbstständige Freigabe für kostenpflichtige Dienste, neue Entwicklungsaufträge, Pushes auf andere Branches, Merges, Releases, Veröffentlichungen oder destruktive Aktionen. Vorhandene Projektregeln nicht löschen oder abschwächen.

## Verbindlicher Ablauf
1. **Gezielter Einstieg:** Branch, HEAD, Arbeitsbaum, letzte relevante Änderungen, Projektanweisungen und vorhandene Status-/Testnachweise prüfen. Erst Dateiliste/Suche/Diff, dann gezielt betroffene Dateien und Abhängigkeiten lesen. Kein pauschaler Vollscan bei kleinen Aufgaben.
2. **Arbeitsstufe wählen:** SPARSAM für klar begrenzte Routine (geringer Denkaufwand); AUSGEWOGEN als Standard für Entwicklung (mittlerer Denkaufwand); GRÜNDLICH für Architektur, Sicherheit, Datenverlustgefahr oder schwierige Fehler (höherer Denkaufwand). Nur tatsächlich verfügbare Modelle/Einstellungen wählen; Qualität hat Vorrang. Fast-Modus nicht automatisch als kontingentsparend betrachten.
3. **Änderungsumfang begrenzen:** Zusammenhängende Arbeiten in prüfbaren Schritten bearbeiten; keine ungefragten Refactorings, Formatierungswellen oder Neuaufbauten unveränderter Teile. Bestehende Werkzeuge und Dokumentation bevorzugen.
4. **Ein Agent als Standard:** Zusätzliche Agenten, parallele Vollanalysen und doppelte Recherchen nur bei begründetem Nutzen. Keine künstliche Aufteilung in neue Sitzungen.
5. **Ergebnisse gültig wiederverwenden:** Vorhandene Analysen, Tests, Builds und Artefakte nur übernehmen, wenn Änderungen, Eingaben, Umgebung und nötige Nachweise dies erlauben; bei kritischen Artefakten ggf. Hashes/Versionen prüfen. Keine Wiederverwendung allein aufgrund eines Dateinamens.
6. **Risikobasiert testen:** Zuerst kleinste aussagekräftige Prüfung, dann betroffene Integrationen; vollständige Regressionen bei Sicherheitsrisiken, übergreifenden Änderungen, Pflichtgates oder konkretem Fehlerverdacht. Niemals Datenschutz-, Sicherheits-, Lizenz- oder verpflichtende Abnahmetests wegsparen.
7. **Fehler lokal eingrenzen:** Reproduzierbaren Fehler isolieren, kleinste geeignete Korrektur durchführen und Auswirkungen nachtesten. Keine unbelegten Erfolgsmeldungen.
8. **Unterbrechungen fortsetzen:** Bestehenden Thread/Branch und überprüfbaren Stand bevorzugen. Bei längeren Arbeiten nach sinnvollen Meilensteinen eine kurze Fortsetzungsnotiz pflegen: Branch/Commit, erledigt, offen, gültige Ergebnisse, Invalidierungsbedingungen, nächster Schritt, Risiken. Sicherung/Push nur im autorisierten Rahmen; keine unnötigen Checkpoint-Läufe.
9. **Kompakte Kommunikation:** Nur wesentliche Entscheidungen, Risiken und Meilensteine; große Logs nicht in den Chat kopieren, sondern Pfad und Kurzbefund angeben. Abschluss: geänderte Dateien, echte Tests, Ergebnis, Risiken und nächste Schritte.
10. **Verbrauch transparent messen:** Wenn verfügbar und datenschutzverträglich: Datum, Auftrag, Modell, Denkstufe, Dauer, Umfang, Kontingent vorher/nachher, ausgeführte/wiederverwendete Tests und Nacharbeit dokumentieren. Keine persönlichen Kontingent-Screenshots oder Geheimnisse in öffentliche Repos. Ohne vergleichbare Baseline keine Prozent-Einsparungen behaupten. ChatGPT-Kontingente nicht mit API-Tokenkosten gleichsetzen.

## Erfolgskriterium
Optimierung ist nur gelungen, wenn Verbrauch und Laufzeit sinken, **ohne** Qualität, Sicherheit, nachvollziehbare Tests oder spätere Nacharbeit unverhältnismäßig zu verschlechtern. Kein künstliches Tokenlimit und keine pauschale Testvermeidung.

## Projektregeln
Projektbezogene Anweisungen in AGENTS.md und bestehenden Dokumenten bleiben gültig. Projektspezifische Zusatzregeln dürfen diesen Standard konkretisieren und verschärfen. Konflikte offen benennen; Sicherheitsvorgaben nicht stillschweigend überschreiben.


## V2.1 – Experimentelle Modell- und Agentensteuerung (2026-11-25)
Verbindlich bei jedem neuen Auftrag prüfen, auch bei Fortsetzung älterer Threads. Hauptmodell bevorzugt GPT-6.2 Sol, Mittel. Standardmodus; Fast/Ultrafast aus. Einzelagent bleibt Standard. Routine zuerst deterministisch per vorhandenen Skripten erledigen; falls Delegation sinnvoll und unterstützt: Luna für Routine, Terra für begrenzte Änderungen, Sol für Entwicklung; Astra nur mit ausdrücklicher Freigabe. Maximal zwei zusätzliche gleichzeitig aktive Unteragenten, keine rekursive Delegation. Keine zusätzlichen kostenpflichtigen APIs.
Vor erstmaliger Delegation die tatsächlich verfügbare Codex-Version, Agentenrollen, Modellkennungen, Denkstufen und Unterstützung in der aktuellen Umgebung anhand offizieller Dokumentation bzw. verfügbarer Konfiguration prüfen. Nur bestätigte Parameter in .codex/config.toml und Agentendateien verwenden; keine erfundenen Modellkennungen. Bei fehlender Unterstützung oder unklarem Nutzen beim Hauptagenten bleiben. Keine eigenständigen zusätzlichen Testaufträge außerhalb des Nutzerauftrags starten.
Bei geeigneter realer Aufgabe Modell und Denkstufe je Agent, Laufzeit, Ergebnisqualität, Nacharbeit und verfügbare Verbrauchsdaten dokumentieren; mit vergleichbarer Einzelagenten-Baseline vergleichen. Fehlende Messwerte als unbekannt markieren. Keine Einsparung aus Business-Preisen für Plus ableiten. Experiment erst nach nachgewiesenem Nutzen als bewährt kennzeichnen.
Fertige ZIP/APK/EXE nicht ausschließlich in temporären Cloud-Verzeichnissen belassen: im autorisierten Rahmen zugänglichen Download oder dauerhafte Ablage bereitstellen, Existenz, Größe und möglichst SHA-256 prüfen; fehlende Sicherung ausdrücklich melden. Keine ungefragten Releases oder Uploads. Alle V2-Regeln bleiben gültig.


## V2.2 – Parallele Vorbereitung und gebündelte Umsetzung (2026-11-27)
Alle bisherigen Regeln bleiben unverändert gültig. ChatGPT kann unabhängig von Codex Recherche, Anforderungsanalyse, Testplanung, Protokollauswertung und externe Testwerkzeuge vorbereiten. Codex konzentriert sich auf Implementierung, Integration und notwendige Prüfungen. Nutzer führt physische Gerätetests aus. Keine parallelen Änderungen derselben Quelldateien; neue Dokumente an Meilensteinen gezielt abgleichen, laufende Builds nicht unnötig unterbrechen. Quellen, Versionsstände und offene Fragen dokumentieren; keine ungeprüften Fremdcodekopien. Befunde bündeln, vorhandene gültige Nachweise wiederverwenden, nur betroffene Tests wiederholen, Pflichtprüfungen erhalten. Kein neuer Build nur wegen Dokumentation. Modellwahl nach V2.1, mittlere Denkstufe als Ausgangspunkt. Verbrauch und Nacharbeit messen; fehlende Werte offenlassen.

---
## Bisherige Regeln und projektspezifische Ergänzungen (weiter gültig)

# CODEX_EFFIZIENZSTANDARD.md — Allgemeinverbindlicher Standard V2.0
Stand: 2026-11-20. Gilt für Codex-, Work- und sonstige agentische Entwicklungsarbeiten in diesem Repository, soweit der konkrete Auftrag dies erlaubt.

## Priorität und Grenzen
Dieser Standard ergänzt AGENTS.md, projektspezifische Arbeitsanweisungen, Sicherheits- und Datenschutzvorgaben, Lizenzanforderungen, Tests und konkrete Nutzeraufträge. Strengere Schutz- und Abnahmevorgaben haben Vorrang. Keine selbstständige Freigabe für kostenpflichtige Dienste, neue Entwicklungsaufträge, Pushes auf andere Branches, Merges, Releases, Veröffentlichungen oder destruktive Aktionen. Vorhandene Projektregeln nicht löschen oder abschwächen.

## Verbindlicher Ablauf
1. **Gezielter Einstieg:** Branch, HEAD, Arbeitsbaum, letzte relevante Änderungen, Projektanweisungen und vorhandene Status-/Testnachweise prüfen. Erst Dateiliste/Suche/Diff, dann gezielt betroffene Dateien und Abhängigkeiten lesen. Kein pauschaler Vollscan bei kleinen Aufgaben.
2. **Arbeitsstufe wählen:** SPARSAM für klar begrenzte Routine (geringer Denkaufwand); AUSGEWOGEN als Standard für Entwicklung (mittlerer Denkaufwand); GRÜNDLICH für Architektur, Sicherheit, Datenverlustgefahr oder schwierige Fehler (höherer Denkaufwand). Nur tatsächlich verfügbare Modelle/Einstellungen wählen; Qualität hat Vorrang. Fast-Modus nicht automatisch als kontingentsparend betrachten.
3. **Änderungsumfang begrenzen:** Zusammenhängende Arbeiten in prüfbaren Schritten bearbeiten; keine ungefragten Refactorings, Formatierungswellen oder Neuaufbauten unveränderter Teile. Bestehende Werkzeuge und Dokumentation bevorzugen.
4. **Ein Agent als Standard:** Zusätzliche Agenten, parallele Vollanalysen und doppelte Recherchen nur bei begründetem Nutzen. Keine künstliche Aufteilung in neue Sitzungen.
5. **Ergebnisse gültig wiederverwenden:** Vorhandene Analysen, Tests, Builds und Artefakte nur übernehmen, wenn Änderungen, Eingaben, Umgebung und nötige Nachweise dies erlauben; bei kritischen Artefakten ggf. Hashes/Versionen prüfen. Keine Wiederverwendung allein aufgrund eines Dateinamens.
6. **Risikobasiert testen:** Zuerst kleinste aussagekräftige Prüfung, dann betroffene Integrationen; vollständige Regressionen bei Sicherheitsrisiken, übergreifenden Änderungen, Pflichtgates oder konkretem Fehlerverdacht. Niemals Datenschutz-, Sicherheits-, Lizenz- oder verpflichtende Abnahmetests wegsparen.
7. **Fehler lokal eingrenzen:** Reproduzierbaren Fehler isolieren, kleinste geeignete Korrektur durchführen und Auswirkungen nachtesten. Keine unbelegten Erfolgsmeldungen.
8. **Unterbrechungen fortsetzen:** Bestehenden Thread/Branch und überprüfbaren Stand bevorzugen. Bei längeren Arbeiten nach sinnvollen Meilensteinen eine kurze Fortsetzungsnotiz pflegen: Branch/Commit, erledigt, offen, gültige Ergebnisse, Invalidierungsbedingungen, nächster Schritt, Risiken. Sicherung/Push nur im autorisierten Rahmen; keine unnötigen Checkpoint-Läufe.
9. **Kompakte Kommunikation:** Nur wesentliche Entscheidungen, Risiken und Meilensteine; große Logs nicht in den Chat kopieren, sondern Pfad und Kurzbefund angeben. Abschluss: geänderte Dateien, echte Tests, Ergebnis, Risiken und nächste Schritte.
10. **Verbrauch transparent messen:** Wenn verfügbar und datenschutzverträglich: Datum, Auftrag, Modell, Denkstufe, Dauer, Umfang, Kontingent vorher/nachher, ausgeführte/wiederverwendete Tests und Nacharbeit dokumentieren. Keine persönlichen Kontingent-Screenshots oder Geheimnisse in öffentliche Repos. Ohne vergleichbare Baseline keine Prozent-Einsparungen behaupten. ChatGPT-Kontingente nicht mit API-Tokenkosten gleichsetzen.

## Erfolgskriterium
Optimierung ist nur gelungen, wenn Verbrauch und Laufzeit sinken, **ohne** Qualität, Sicherheit, nachvollziehbare Tests oder spätere Nacharbeit unverhältnismäßig zu verschlechtern. Kein künstliches Tokenlimit und keine pauschale Testvermeidung.

## Projektregeln
Projektbezogene Anweisungen in AGENTS.md und bestehenden Dokumenten bleiben gültig. Projektspezifische Zusatzregeln dürfen diesen Standard konkretisieren und verschärfen. Konflikte offen benennen; Sicherheitsvorgaben nicht stillschweigend überschreiben.

