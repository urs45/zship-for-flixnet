# zShip Android – Update-Changelog

## 734.35 – Revision 36
- zShip 1.1.7 – Bewährte Suchmodule aus 734.33. Die APK steuert die automatische Updateprüfung und die Fallback-Suche.

## 734.34 – Revision 35
- Standardsuche – Frühstart nach 30 Sekunden bei automatischer Wiedergabe ab Build 792. Basis 734.33.

## 734.33 – Revision 34
- FHDfilme – Hosterprüfung wie bei StreamCloud und Diagnose abgelehnter Links. Basis 734.32.

## 734.32 – Revision 33
- FHDfilme – Suche und Diagnose nach StreamCloud-Vorbild. Basis 734.31.

## 734.31 – Revision 32
- FHDfilme – hd-filme.stream, Film- und Episodensuche, Diagnose. TELE-Trailer-IDs aus Build 787. Basis 734.30.

## 734.30 – Revision 31
- BurningSeries – manuelle Katalogsuche als aktualisierbares Modul. Basis 734.29.

## 734.29 – Revision 30
- TopStreamFilm – topstreamfilm.best, DeVideoSRC und aktualisierte Hosterlinks. Basis 734.28.

## 734.28 – Revision 29
- FilmPro – interne Film- und Episodenlinks im Suchfilter zulassen. Basis 734.27.

## 734.27 – Revision 28
- FilmPro – filmpalast.my und aktueller DeVideoSRC-Player für Filme und Serien. Basis 734.26.

## 734.26 – Revision 27
- xCine.io – Filmsuche, Episoden und Serienkatalog. Basis 734.25.

## 734.25 – Revision 26
- Kellerkino: Filmquellen über Video Manager, bisherige Player als Rückfall, KK5-Diagnose. Basis 734.24.

## 734.24 – Revision 25
- Filmo und Moflix berücksichtigen Byse. Huhu, Kool, Oha und Vavoo erkennen weitere Byse-Domains. Auflösung bei Auswahl nach Hosterprüfung. Basis 734.23.

## 734.23 – Revision 24
- KinoKing: zusätzlicher HTML-Fallback für ältere Trefferformate mit Titel-, Jahrgangs- und Episodenprüfung. Basis 734.22.

## 734.22 – Revision 23
- Movie2K: zusätzliche Titel- und Staffelvarianten. KinoKing: erweiterter Titelvergleich mit Identitätsprüfung und bis zu zwei Kandidatentiteln im Debug-Log. Movie2K2: genauere Netzwerkdiagnose. Basis 734.21.

## 734.21 – Revision 22
- Movie2K gibt Treffer früher zurück und wiederholt leere Filmabfragen einmal ohne Jahresfilter. KinoKing prüft Kurztitel, Kartenjahr und Serverlisten. Movie2K2 unterscheidet Verbindungsfehler bei Suche und Detailabruf. Basis 734.20.

## 734.20 – Revision 21
- Movie2K: JSON-Suche und Episodenprüfung. Movie2K2: Filmdatenprüfung. Beide mit Diagnose. Netzkino: GraphQL und Katalogsuche. Filmo: Titelsuche. KinoKing: Karten und Serverlisten. HDFilme: doppelte Aufrufe reduziert. Basis 734.19.

## 734.19 – Revision 20
- Einschalten und Movie2K2 nur für Filme. Movie2K und Movie2K2 prüfen Titel und Jahr. Movie2K prüft Staffel und Episode exakt. Basis 734.18 / Release 1.1.5.

## 734.18 – Revision 19
- Huhu: Vorhandene TMDb-ID verwenden, sonst IMDb über TMDb zuordnen und bei Bedarf Trakt abfragen. Basis APK #746.

## 734.17 – Revision 18
- FlixiTV: HTTPS-Weiterleitungen bei Suche und Detailseiten, Hubu-Unterstuetzung und Diagnose. Identisch mit APK-Modulstand 734.17.

## 734.16 – Revision 17
- FlixiTV und Modulstand 734.15 mit 15 Sekunden Hosterpruefung. Identisch mit dem APK-Modulpaket 734.16.

## 734.15 – Revision 16
- 15 Sekunden pro gemeinsamer Hosterprüfung für alle 28 teilnehmenden Scraper. H15-Diagnose für FireStream, Dr0pStream und DoodStream. Gesamtsuchlimit unverändert.

## 734.14 – Revision 15
- OHA, Kool, Huhu und Vavoo warten je Hosterprüfung bis zu 15 Sekunden. Nach Zeitüberschreitung entfällt das zusätzliche Warten auf den Netzwerkaufruf. Gesamtsuchlimit unverändert. Diagnose A14.

## 734.13 – Revision 14
- Testupdate für OHA, Kool, Huhu und Vavoo. 15 Sekunden Wartezeit je Hosterprüfung, Diagnose A13. Gesamtsuchlimit und übrige Provider unverändert.

## 734.12 – Revision 13
- Diagnose für OHA, Kool, Huhu und Vavoo. Getrennte Zähler für API-Antwort, Vorauswahl, Hosterprüfung und Zeitüberschreitung im Debug-Log. Suchregeln unverändert.

## 734.11 – Revision 12
- KinoGer: Prüfung des Hostnamens, AllVideo-Registrierung und Diagnose der Hoster-Auswahl. StreamCloud und übrige Anbieter unverändert.x§

## 734.10 – Revision 11
- StreamCloud: zusätzliches Player-Antwortformat. KinoGer: Suchformular und HTML-Fragmente. Diagnose für beide Anbieter mit HTTP-Fehlercodes.

## 734.9 – Revision 10
- Testupdate für KKiste, MeineCloud, StreamCloud, KinoX und KinoGer. Enthält weiterhin die Maloney-Korrekturen aus 734.8.

## 734.8 – Revision 9
- Play Suisse: separat als Film katalogisierte Serienepisoden anhand von eindeutigem Serien- und Episodentitel finden (z. B. Maloney). SRF Play und übrige Module unverändert.

## 734.7 – Revision 8
- SRF Play / Play Suisse: neue Maloney-Episoden 16–19, sicherer TMDb-Episodentitel-Fallback bei abweichender Nummerierung.

## 734.6 – Revision 7
- Analyse-Update: Debug-Zähler und HTTP-Status der bestehenden KKiste-, MeineCloud- und Streamcloud-Aufrufe. Keine Änderung der Such- und Wiedergabelogik, keine zusätzlichen Anfragen.

## 734.5 – Revision 6
- KKiste, MeineCloud, Streamcloud: Android-Aufrufvertrag, Eingabevalidierung, Zustandsreset, Fehlerdiagnose. Keine neue Wiedergabeschnittstelle.

## 734.4 – Revision 5
- Kellerkino: gezielte HTML-Strukturdiagnose der Detailantwort. Such- und Wiedergabelogik unverändert.

## 734.3 – Revision 4
- Kellerkino-Diagnose erweitert: Abrufe, HTML-Erkennung, Filter und Fehlerklassen im Debug-Log. Suchlogik unverändert.

## 734.2 – Revision 3
- Kellerkino, MegaKino Scraper update und neuer FilmFrei24 Scraper ergänzt.

## 582.1 – Revision 1
- Referenz: Build #582, Commit 859955b536a97a3a15cbc1c769827c17d79c6b81.
- 32 Provider-Dateien aus `sites/` und 23 freigegebene Python-Hilfsmodule.
- Keine Funktionsänderungen gegenüber dem zusammengesetzten Python-Stand von Build #582.
- API 1; RSA-SHA256-signiertes Manifest, SHA-256-Paketprüfung.
- Enthält die vorhandene Play-Suisse-Lizenz. Weitere Weiterverteilungsrechte vor öffentlicher Veröffentlichung prüfen.
