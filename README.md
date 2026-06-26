# Projekt_11 – Verteilung von Elektrofahrzeugen in Deutschland

## Beschreibung
Dieses Jupyter Notebook analysiert die Verteilung von Elektrofahrzeugen (BEV) 
in Deutschland auf Bundeslandebene und visualisiert die Ergebnisse als 
interaktive Karte sowie als Balkendiagramm.

## Datenquellen
- **Elektrofahrzeuge:** Kraftfahrtbundesamt (KBA), FZ 13 – Bestand an 
  Kraftfahrzeugen nach Umwelt-Merkmalen, Stand 1. Januar 2026  
  Quelle: https://www.kba.de/DE/Statistik/Produktkatalog/produkte/Fahrzeuge/fz13_b_uebersicht.html  
  Lizenz: Datenlizenz Deutschland – Namensnennung 2.0 (dl-de/by-2.0)

- **Einwohnerzahlen:** Statistisches Bundesamt (Destatis), 
  Einwohnerzahl der Bundesländer, Stand 31.12.2024  
  Quelle: https://www.destatis.de/DE/Themen/Gesellschaft-Umwelt/Bevoelkerung/Bevoelkerungsstand/_inhalt.html

## Ergebnisse
- Interaktive Karte: `output/elektroautos_karte.html`
- Balkendiagramm: `output/diagramm_pro_einwohner.png`

## Ausführung
1. Virtual Environment aktivieren: `.venv\Scripts\activate`
2. Benötigte Pakete installieren: `pip install -r requirements.txt`
3. Jupyter Notebook öffnen: `notebooks/elektroautos_karte.ipynb`
4. Alle Zellen ausführen: **Run All**