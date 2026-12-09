# Kostenlose APIs und Open Data für Deutschland

Eine deutschsprachige Sammlung mit 46 Datenquellen für Deutschland und einem internationalen Bonus: von Postleitzahlen und DWD-Wetter über Spritpreise und Regionalstatistik bis zu Gesetzesvorhaben.

**Kostenlos heißt nicht ohne API-Schlüssel.** Manche Quellen verlangen eine Registrierung, setzen Mengenlimits oder veröffentlichen Daten als Download statt als API. Maßgeblich sind immer die Bedingungen und Lizenzen des Anbieters. Die Liste verspricht weder durchgehend kostenlosen kommerziellen Zugang noch eine stabile Schnittstelle für jedes Portal.

## Geodaten, Wetter und Verkehr

| Quelle | Daten | Zugang / Hinweis |
| --- | --- | --- |
| [OpenPLZ API](https://openplzapi.org/) | Postleitzahlen, Straßen und Gemeinden | Öffentliche API |
| [Photon](https://photon.komoot.io/) | Adressen in Koordinaten umwandeln und umgekehrt | Öffentliche Demo; für größere Last Selbsthosting prüfen |
| [Feiertage-API](https://feiertage-api.de/) | Gesetzliche Feiertage nach Bundesland | Öffentliche API |
| [Mehr Schulferien](https://www.mehr-schulferien.de/) | Schulferien nach Bundesland | Portal mit API |
| [Bright Sky](https://brightsky.dev/) | Beobachtungen und Vorhersagen des DWD | Öffentliche API |
| [Warnung.Bund](https://warnung.bund.de/) | Amtliche Warnmeldungen | Offizielles Portal; [Community-Dokumentation zur NINA-Schnittstelle](https://nina.api.bund.dev/) |
| [Autobahn-Verkehr](https://verkehr.autobahn.de/) | Baustellen und Verkehrsmeldungen | Öffentliche [JSON-Schnittstelle](https://verkehr.autobahn.de/o/autobahn/); [Community-Dokumentation](https://autobahn.api.bund.dev/). |
| [Pegelonline](https://www.pegelonline.wsv.de/) | Wasserstände an Bundeswasserstraßen | Offizielle Pegeldaten und Schnittstellen |
| [Tankerkönig](https://creativecommons.tankerkoenig.de/) | Aktuelle Benzin- und Dieselpreise | API-Key; Nutzungsbedingungen und Rate Limits beachten |
| [DB API Marketplace](https://developers.deutschebahn.com/) | Fahrpläne, Bahnhöfe, Aufzugstatus | Zugang je API; teilweise Registrierung und API-Key |
| [UBA: Luftdaten-API v4](https://luftdaten.umweltbundesamt.de/api/air-data/v4/doc) | Messstationen, Luftschadstoffe und aktuelle Luftqualität | Offizielle REST-API; [JSON-Beispiel](https://luftdaten.umweltbundesamt.de/api/air-data/v4/components/json) ohne Schlüssel geprüft. |
| [Länderübergreifendes Hochwasserportal](https://www.hochwasserzentralen.de/) | Hochwasserlage und Informationen der Länder | Öffentliche Datenendpunkte und [Community-Dokumentation](https://github.com/bundesAPI/hochwasserzentralen-api); Rechte je Pegelbetreiber beachten. |
| [BfS: ODL-Info](https://odlinfo2.bfs.de/) | Messwerte der Gamma-Ortsdosisleistung in Deutschland | Amtlicher [WFS](https://www.imis.bfs.de/ogc/opendata/ows?service=WFS&request=GetCapabilities) ohne Schlüssel. |
| [VAG Nürnberg: Echtzeitabfahrten](https://opendata.vag.de/organization/vag-verkehrs-aktiengesellschaft-nurnberg) | Abfahrten und Haltestellen im VAG-Gebiet | Offizielle API-Dokumentation; [JSON-Abfahrtsbeispiel](https://start.vag.de/dm/api/abfahrten.json/vgn/1391) ohne Schlüssel geprüft. |
| [Regionalatlas Deutschland](https://www.statistikportal.de/de/open-data) | Regionalindikatoren der amtlichen Statistik als Kartenlayer | Offizieller WCS-Download (GeoTIFF); ergänzt die tabellarische Regionaldatenbank. |
| [Abfallnavi](https://github.com/bundesAPI/abfallnavi-api) | Abfuhrtermine nach Ort, Straße und Abfallart in teilnehmenden Kommunen | Community-Dokumentation; [öffentlicher JSON-Abruf für Nürnberg](https://nuernberg-abfallapp.regioit.de/abfall-app-nuernberg/rest/orte) geprüft. Nicht bundesweit. |

## Offene Geodaten und Mobilitätsfeeds

| Quelle | Daten | Zugang / Lizenz |
| --- | --- | --- |
| [BKG: Verwaltungsgebiete VG250](https://gdz.bkg.bund.de/index.php/default/open-data/wfs-verwaltungsgebiete-1-250-000-stand-01-01-wfs-vg250.html) | Amtliche Grenzen und Schlüssel für Länder, Kreise und Gemeinden in ganz Deutschland | Offener WFS (Vektordaten); Datenlizenz Deutschland – Namensnennung 2.0. |
| [Bayerische Vermessungsverwaltung: DOP20](https://geodaten.bayern.de/opengeodata/OpenDataDetail.html?active=SERVICE&pn=dop20rgb) | Entzerrte Luftbilder für Bayern mit 20 cm Bodenauflösung | WMS und WMTS für Kartenbilder; CC BY 4.0. |
| [Geoportal Berlin: Adressen Berlin](https://gdi.berlin.de/geonetwork/geonetwork/api/records/47500aa2-b511-4167-8da6-da80e32dfbc9) | Amtliche Adresspunkte mit Koordinaten | WFS; Datenlizenz Deutschland – Zero 2.0 laut aktuellem Metadatensatz. |
| [Berlin: Baustellen, Sperrungen und Verkehrsstörungen](https://daten.berlin.de/datensaetze/baustellen-sperrungen-und-sonstige-storungen-von-besonderem-verkehrlichem-interesse) | Ausgewählte Verkehrsstörungen im Stadtgebiet | Zwei GeoJSON-Feeds für Landesmeldestelle und Verkehrsredaktion; nicht vollständig. Datenlizenz Deutschland – Namensnennung 2.0. |
| [MobiData BW: Baustelleninformationen](https://mobidata-bw.de/de/dataset/baustelleninformationen-baden-wurttemberg) | Baustellen und ausgewählte Umleitungen in Baden-Württemberg | Gebündelt als GeoParquet; BEMaS-Daten auch als GeoJSON und DATEX II. Datenlizenz Deutschland – Namensnennung 2.0. |
| [Mitteldeutscher Verkehrsverbund: Open Data](https://www.mdv.de/service/downloads/) | Haltestellen, Koordinaten und Sollfahrpläne im MDV-Gebiet | GTFS-ZIP und separate Haltestellendatei; kein Echtzeit-Feed. Lizenz laut Anbieter: CC BY 4.0. |

Fundstelle für diese Auswahl: [Google Maps/Google Earth, rechtliche Hinweise, Abschnitt 3.21 „Germany“](https://www.google.com/help/legalnotices_maps/). Verlinkt sind die Originalquellen, nicht Googles Karteninhalte. Maßgeblich sind die Lizenz und der Quellenvermerk der jeweils verlinkten Ressource.

## E-Auto: Ladesäulen, Verfügbarkeit und Preise

| Quelle | Daten | Zugang / Hinweis |
| --- | --- | --- |
| [Ladesäulenregister der Bundesnetzagentur](https://www.bundesnetzagentur.de/DE/Fachthemen/ElektrizitaetundGas/E-Mobilitaet/Schnittstellen/start.html) | Amtliches Register öffentlich zugänglicher Ladestationen mit abgeschlossener Meldung | Täglich aktualisierte öffentliche Schnittstelle; [CSV/Excel](https://www.bundesnetzagentur.de/DE/Fachthemen/ElektrizitaetundGas/E-Mobilitaet/Ladesaeulenkarte/start.html) monatlich. Keine Live-Belegung. |
| [Open Charge Map](https://www.openchargemap.org/develop/api) | Internationale Ladestationen, Anschlüsse und Leistung, auch für Deutschland | JSON-API mit kostenlosem Key nach Anmeldung. Keine verlässliche Live-Belegung. |
| [Mobilithek: AFIR-Ladeinfrastruktur](https://mobilithek.info/blog/datex-2-daten-zu-ladeinfrastruktur) | Statische Daten, Verfügbarkeit und Ad-hoc-Preise je Betreiber, etwa in [diesem dynamischen Angebot](https://mobilithek.info/offers/971513500454850560) | Kostenlose Betreiberfeeds im DATEX-II-Format. Abdeckung und Zugang je Angebot prüfen; kein einzelner deutschlandweit vollständiger Live-Feed bestätigt. |
| [MobiData BW: E-Ladesäulen](https://mobidata-bw.de/de/dataset/e-ladesaulen) | Standorte, Anschlüsse, Tarife und Status der angeschlossenen Anbieter in Baden-Württemberg | Öffentliche OCPI-3.0-API und CSV; die API-Abfrage unten funktioniert ohne Schlüssel. Abdeckung und Aktualität hängen vom Anbieter ab. |

**Beispiel: verfügbare Ladepunkte mit Aktualisierungszeit.** Das Beispiel fragt nur nach einer Antwort und setzt eine relative Zeitschranke. Es sucht nicht nach dem nächstgelegenen Ladepunkt. Bei einer Suche zusätzlich nach der Region filtern. Ein alter oder fehlender Status bedeutet „unbekannt“, nicht „frei“.

```bash
since=$(python3 -c 'from datetime import datetime, timedelta, timezone; print((datetime.now(timezone.utc) - timedelta(hours=1)).isoformat(timespec="seconds"))')
curl -fsSG 'https://api.mobidata-bw.de/ocpdb/api/public/ocpi/3.0/evses' \
  --data-urlencode 'status=AVAILABLE' \
  --data-urlencode "last_updated_since=$since" \
  --data-urlencode 'limit=1' \
  | jq '.items[] | {status, status_last_updated}'
```

Der Zeitfilter bezieht sich auf die Aktualisierung des Datensatzes. Für die Anzeige einer verfügbaren Ladestelle zusätzlich `status_last_updated` prüfen. Eine leere Antwort ist möglich.

## Wirtschaft, Energie und Statistik

| Quelle | Daten | Zugang / Hinweis |
| --- | --- | --- |
| [SMARD](https://www.smard.de/) | Stromerzeugung, Verbrauch und Strommarkt | Offizielles Portal mit Datendownload |
| [Marktstammdatenregister](https://www.marktstammdatenregister.de/) | Registrierte Solar-, Wind- und Speicheranlagen | Offizielles Portal mit Datenexport |
| [TED](https://ted.europa.eu/) | Öffentliche Ausschreibungen in der EU | EU-Portal; [API-Dokumentation](https://docs.ted.europa.eu/api/latest/index.html) |
| [Frankfurter](https://frankfurter.dev/) | Referenzwechselkurse | Öffentliche API; keine Echtzeit-Handelskurse |
| [VIES](https://ec.europa.eu/taxation_customs/vies/) | Gültigkeit von EU-Umsatzsteuer-IDs prüfen | Offizielles EU-Angebot |
| [GENESIS-Online](https://genesis.destatis.de/) | Amtliche Bundesstatistik | API; Zugangsdaten können je nach Abfrage nötig sein |
| [Regionalstatistik](https://www.regionalstatistik.de/) | Daten für Kreise und Gemeinden | Amtliche Datenbank mit Webservice |
| [Dashboard Deutschland](https://www.dashboard-deutschland.de/) | Konjunktur- und Wirtschaftsindikatoren | Offizielles Dashboard; Datenzugang je Kennzahl prüfen |
| [Jobsuche der Arbeitsagentur](https://www.arbeitsagentur.de/jobsuche/) | Stellenangebote | Offizielles Portal; [Community-Dokumentation](https://github.com/bundesAPI/jobsuche-api) ohne offizielle API-Zusage |
| [Bundeshaushalt: Download-Portal](https://www.bundeshaushalt.de/DE/Download-Portal/download-portal.html) | Haushaltspläne und Haushaltsentwürfe des Bundes | Offizielle CSV-Downloads; auch kommerziell nach den dort genannten Bedingungen nutzbar. Keine stabile öffentliche API für das interne Dashboard behauptet. |

## Politik, Recht und Nachrichten

| Quelle | Daten | Zugang / Hinweis |
| --- | --- | --- |
| [DIP des Bundestags](https://dip.bundestag.de/) | Gesetzesvorhaben, parlamentarische Vorgänge und Dokumente | Offizielle API mit Schlüssel |
| [Abgeordnetenwatch](https://www.abgeordnetenwatch.de/api) | Abgeordnete, Fragen und Abstimmungen | API des Anbieters |
| [Rechtsinformationen des Bundes](https://testphase.rechtsinformationen.bund.de/) | Gesetze und Gerichtsentscheidungen | Testphase; Änderungen möglich |
| [Tagesschau-API](https://tagesschau.api.bund.dev/) | Nachrichten | Von der Community dokumentierter Zugang; keine offizielle Stabilitätszusage |
| [Lobbyregister des Bundestags](https://www.lobbyregister.bundestag.de/informationen-und-hilfe/open-data-1049716) | Registrierte Organisationen und Angaben zur Interessenvertretung | Offizielle API und JSON-Downloads; die aktuelle Schlüsselregel steht in der Dokumentation. |
| [Bundestag: parlamentarische Open Data](https://www.bundestag.de/services/opendata/) | Plenarprotokolle, Stammdaten der Abgeordneten und weitere Originaldaten | Offizielle XML-/JSON-Downloads, ergänzend zur DIP-Suche. |
| [Auswärtiges Amt: Open Data](https://www.auswaertiges-amt.de/de/service/opendata/open-data-schnittstelle-736118) | Reise- und Sicherheitshinweise, Reisewarnungen sowie Auslandsvertretungen | Offizieller [JSON-Feed](https://www.auswaertiges-amt.de/opendata/travelwarning) ohne Schlüssel; Quellenhinweise und Nutzungsbedingungen beachten. |

## Kultur, Gesundheit und Landwirtschaft

| Quelle | Daten | Zugang / Hinweis |
| --- | --- | --- |
| [Deutsche Digitale Bibliothek: Schnittstellen](https://pro.deutsche-digitale-bibliothek.de/daten-nutzen/schnittstellen) | Suche und Metadaten digitalisierter Kulturgüter | Öffentliche API-Methoden laut aktueller Schnittstellenseite; interne Methoden getrennt. Rechte an Objekten und Metadaten einzeln prüfen. |
| [BfArM: DiGA-Verzeichnis](https://www.bfarm.de/DE/Medizinprodukte/Aufgaben/DiGA-und-DiPA/DiGA/Wissenswertes/_artikel.html) | Strukturierte Verzeichnisdaten zu bewerteten digitalen Gesundheitsanwendungen | Offizielle FHIR-API; Zugang muss beim BfArM beantragt werden. Kein anonymer Beispielabruf. |
| [BVL: Pflanzenschutzmittelzulassungen](https://psm-api.bvl.bund.de/) | Amtliche Zulassungsdaten für Deutschland | Offizielle REST-API mit Datenstand und Nutzungshinweisen; die zugrunde liegende Datenbank wird monatlich bereitgestellt. |

Ergänzende Fundstelle: [API-Katalog von bund.dev](https://bund.dev/apis) und sein [maschinenlesbarer Index](https://github.com/bundesAPI/apis/blob/main/index.json). Wenn verfügbar, führt diese Sammlung zu den Primärquellen.

## Internationaler Bonus: Softwareversionen und Support

[endoflife.date](https://endoflife.date/) sammelt Releases, Supportzeiträume und End-of-Life-Daten für Softwareprodukte. Die folgenden JSON-GETs funktionieren ohne API-Key:

- [Produktliste](https://endoflife.date/api/v1/products): Welche Produkte sind erfasst?
- [Blender: neuester erfasster Release](https://endoflife.date/api/v1/products/blender/releases/latest): `result.name` enthält die Versionsbezeichnung.
- [Blender: Release-Zyklen](https://endoflife.date/api/v1/products/blender/): Versionszweige und, soweit dokumentiert, Supportdaten.

Für automatische Update-Entscheidungen die Angaben bei Bedarf mit den Release- oder Support-Hinweisen des Herstellers abgleichen.

## Mitmachen

Eine relevante Quelle fehlt oder ein Link funktioniert nicht mehr? Öffne ein [Issue](https://github.com/Livvux/deutsche-apis/issues/new) oder schick einen Pull Request: Repo [forken](https://github.com/Livvux/deutsche-apis/fork), die README im eigenen Fork ändern und den PR gegen `Livvux/deutsche-apis:main` öffnen. Du brauchst keine Schreibrechte im Original. Nenne Link, kurzes Anwendungsbeispiel und, wenn bekannt, Zugang, Limits und Lizenz. Reine Linkwerbung und veröffentlichte Zugangsschlüssel gehören nicht in die Liste.

Ausgangspunkt: die beiden Beiträge von [@Rachiiiid (Teil 1)](https://x.com/Rachiiiid/status/2129940433941725525) und [@Rachiiiid (Teil 2)](https://x.com/Rachiiiid/status/2130258190839247309). Die Sammlung ist neu auf Deutsch formuliert und nach Datenart und Zugangsform geordnet.
