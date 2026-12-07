# Routendienst – Straßendaten Mittelhessen für OSRM

Dieses Repo enthält nur die Bauanleitung. GitHub Actions lädt monatlich den Hessen-Auszug von Geofabrik und schneidet ihn auf Mittelhessen zu (Länge 7,9–9,2 °O, Breite 50,1–51,0 °N). Danach bereitet es die Daten mit dem offiziellen OSRM-Bild auf (`ghcr.io/project-osrm/osrm-backend:v5.27.1`, Profil car, Verfahren MLD). Bevor etwas veröffentlicht wird, muss eine Probefahrt bestehen. Erst dann erscheint das Ergebnis als Release.

Der Server holt das jeweils neueste Release ohne Schlüssel und prüft die Prüfsumme und das OSRM-Bild. Danach tauscht er die Daten aus. Besteht die Probefahrt auf dem Server nicht, bleibt der alte Stand.

- Neuestes Paket: `releases/latest/download/osrm-mittelhessen.tar.zst` mit `.sha256` und `manifest.json`
- Auslöser: am 3. jedes Monats, bei jedem Push auf `main` und von Hand

Kartendaten: © OpenStreetMap-Mitwirkende, verfügbar unter der Open Database License (ODbL), https://www.openstreetmap.org/copyright. Die aufbereiteten Dateien sind eine abgeleitete Datenbank und stehen ebenfalls unter der ODbL.
