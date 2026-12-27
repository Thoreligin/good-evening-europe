# Liftkort och skidorter – data och skript


## Innehåll
- Datafiler (CSV) för priser, kampanjperioder, ortlistor och koordinater.
– Grundfilen hittas här https://docs.google.com/spreadsheets/d/16f8a402PxAkEoXwVMLclA4qaTVkz6EY7hdGbkzUJBR4/edit?gid=0#gid=0 (sportlov) och
https://docs.google.com/spreadsheets/d/19jMyTMrulaNJgLNzoHJtphd8gxxYcCI42TrZhslZkYE/edit?gid=0#gid=0 (inför jul) och uppdateras manuellt. 
- Två scripts för scraping av skidorter kopplade till Axxess och Skistar. 
- Notebooks för databehandling och beräkningar (t.ex. avstånd mellan orter).

## Förutsättningar
- macOS
- Python 3.10 eller senare
- Paket enligt [requirements.txt](requirements.txt)

Tips: `geopandas` kan kräva systembibliotek. Om du får fel vid installation, testa `brew install gdal` eller använd en nyare `pip` och uppdatera Xcode Command Line Tools.

## Kom igång
Skapa en virtuell miljö och installera beroenden.

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
pip install -r requirements.txt
# (Valfritt för notebooks)
pip install jupyter
```

## Viktiga filer
- Skript: 
  - [scrape_liftkort.py](scrape_liftkort.py) – generell scraping av skidorter från Freeride. Behövs antagligen inte göras om. 
  - [Liftkortsscraper.py](Liftkortsscraper.py) – scraper för liftkortsdata ansluten till Axxess.
  - [skistarscraper.py](skistarscraper.py) – scraping specifikt för Skistar.
  - [count_runs.py](count_runs.py) – Enkel kod för att kolla hur skidorterna fördelas beroende på antalet nedfarter. Inte nödvändig. 
- Notebooks:
  - [mellandagar/rr-data_jul_2026.ipynb](mellandagar/rr-data_jul_2026.ipynb) – rr-data (en rad per kommun + Sverige) för julmallen.
  - [mellandagar/listor_jul_2026.ipynb](mellandagar/listor_jul_2026.ipynb) – listorna som julmallen bygger sina tabeller på (backar nära, 10 närmaste, stängda, destinationer med bilavstånd).
  - [sportlov/calculate-distances-sportlov.ipynb](sportlov/calculate-distances-sportlov.ipynb) – sportlovets avstånd, rr-data och listor (kräver `geopandas`). Beräknar fågelvägen.
  - [create_data_skidorter.ipynb](create_data_skidorter.ipynb) – Scraping av skidorter från Freeride. Behövs antagligen inte göras om. 
- Data:
  - [mellandagar/](mellandagar) – allt för julpubliceringen (liftkortspriser i mellandagarna): grunddata, `rr-data2025.csv`, `lista_mellandagar.csv`, `mellandagar_riksdata.csv`.
    - [mellandagar/Liftkort vinter 2026 - Grunddata.csv](mellandagar/Liftkort%20vinter%202026%20-%20Grunddata.csv)
    - [mellandagar/Liftkort_skidbackar - GRUNDDATA.csv](mellandagar/Liftkort_skidbackar%20-%20GRUNDDATA.csv)
  - [sportlov/](sportlov) – allt för sportlovspubliceringen: grunddata, rr-data, listor, riksdata och notebookens utfiler.
    - [sportlov/LiftkortSportlov2026 - GrundData2026.csv](sportlov/LiftkortSportlov2026%20-%20GrundData2026.csv)
    - [sportlov/skrapning/](sportlov/skrapning) – utfiler och köer från skrapningen (Axess, Skistar m.fl.) inför sportlovet 2026.
  - Gemensamt för båda: [skidorterSverige.csv](skidorterSverige.csv), [skidortskoordinater.csv](skidortskoordinater.csv), [data/municipality_capitals.csv](data/municipality_capitals.csv)
  - Geodata: [data/municipalities.gpkg](data/municipalities.gpkg), [data/counties.gpkg](data/counties.gpkg)

Obs: notebooks körs från sin säsongsmapp (sökvägarna är relativa till den). Skraparna skriver fortfarande sina utfiler i projektroten – flytta dem till rätt säsongsmapp efteråt.

## Användning

– Priserna hämtas under två intervaller. Första perioden i november och december för större skidorter med minst fem nedfarter.
– Det större jobbet (sportlov) hämtas från och med januari. Alla mindre backar med fasta priser per år kan hämtas tidigt. Dessa är märkta med "Ja" i kolumnen "FastPris?". 


Output skrivs typiskt till CSV-filer i projektroten (t.ex. `Liftkort_skidbackar_UPDATED_with_skistar.csv`) eller separata resultatfiler.

### 2) Beräkna avstånd, rr-data och listor i notebook
Se [Ordningskörning](#ordningskörning) nedan. Öppna notebooken från säsongsmappen, t.ex.:

```bash
source .venv/bin/activate
cd mellandagar && jupyter notebook
```

Säkerställ att geodatafilerna i `data/` är på plats och att `geopandas` är installerat.

### 3) Summera/beräkna antal åk

```bash
source .venv/bin/activate
python count_runs.py
```

## Struktur och dataöversikt
- [mellandagar/](mellandagar) och [sportlov/](sportlov) innehåller data och utfiler för respektive publicering.
- Katalogen [data/](data) innehåller gemensam geodata och centralorter som notebooks och skript nyttjar.

## Vanliga problem
- Installation av `geopandas` på macOS: testa `brew install gdal` innan `pip install -r requirements.txt` om du får fel.
- Filvägar med mellanslag: länkar ovan är URL-kodade när de pekar på filer med mellanslag.

---
## Ordningskörning

### Mellandagarna (jul)
1. Ladda ner fliken Grunddata från jul-arket som `mellandagar/Grunddata_jul_2026.csv` (ändra `GRUNDDATA` i notebookarna om filen heter något annat), och fjolårets jularket som xlsx (`Liftkort vinter 2026_1.xlsx`). Fjolårsfilen behövs för jul-destinationerna och bilavstånden (finns bara där).
2. Har redaktionen kollat priserna i `Koll pris backar - Blad1.csv`: kör `../.venv/bin/python uppdatera_grunddata_jul_2026.py` i mappen mellandagar (lägg till `--dry-run` för att bara se ändringarna). Skriptet för in status, öppningsdatum, nedfarter, liftar och priser i Grunddata och räknar om pris i SEK och förändringen mot i fjol för de rader som ändras. Värden som medvetet inte förs in står i `UNDANTAG` i skriptet (2026: Kungsbergets helgpris, vi använder vardagspriset).
3. Kör [listor_jul_2026.ipynb](mellandagar/listor_jul_2026.ipynb) → `listor_jul_2026.xlsx` (en flik per lista), en csv per lista och `listor_jul_2026_OsäkraBackarText.csv`.
4. Kör [rr-data_jul_2026.ipynb](mellandagar/rr-data_jul_2026.ipynb) → `rr-data_jul_2026.csv/.xlsx`. Den läser `listor_jul_2026_OsäkraBackarText.csv`, så listorna måste köras först.
5. Skicka rr-datan och listorna till Google-arken med `googlesheet.py` (eller klistra in dem).

Osäkra backar (från jul 2026): backar där det är oklart om de har öppet i jul (`öppenIJul` = Förhoppningsvis, eller Oklart med ett öppningsdatum senast 30/12) eller där priset saknas (Ja, eller IngaPriser med ett öppningsdatum senast 30/12, men inget dagpris). De är med i `ListaNäraSkidbackar` och `ListaILänetSkidbackar` med kolumnen `osäker` (`OklartOmÖppet` eller `PrisSaknas`), men mallen ska inte räkna dem som närmast, billigast eller dyrast, och de räknas inte som största anläggning i rr-datan. Hade en osäker backe blivit närmast, billigast eller dyrast i kommunens lista får rr-datan en mening om den i `OsäkraBackarText`.

Rättelser i fjolårsdatan:
- Ulricehamn skicenter: 2025 års dagspris var felinskrivet som 620 kr i fjolårets jularket (`Liftkort vinter 2026 - Grunddata.csv` / `Liftkort vinter 2026_1.xlsx`). 620 kr var priset på plats. Webbpriset som gällde jul 2025 var 445 kr (veckokort 1 750 kr för 6 dagar, priskoll 2025-11-12 i `Liftkort_skidbackar - GRUNDDATA2025.csv`). Vi jämför webbpriser, så i `Grunddata_jul_2026.csv` är `pris1dag_FörraÅret` rättat till 445 kr. Förändringen blir +65 kr (+14,6 %) i stället för −110 kr. Laddas Grunddata ner från arket igen innan rättelsen har skickats dit med `googlesheet.py`, måste den göras om.

Nästa år: byt filnamnen i inställningscellen högst upp i varje notebook.

Bilavstånd: destinationslistan (`ListaDestinationerPlusAvstånd`) innehåller bara jul-destinationerna, med Leos Google Maps-avstånd från fjolårets jul-ark. Övriga backar finns i de andra listorna med fågelvägsavstånd: `ListaNäraSkidbackar` (öppna och osäkra backar inom 10 mil eller i samma län), `ListaILänetSkidbackar` (de 10 närmaste öppna, plus osäkra som ligger närmare) och `ListaStängdaOöppnade` (de 2 närmaste stängda/oklara inom 10 mil som inte är osäkra). Nya destinationer läggs i `NYA_DESTINATIONER` i listnotebooken (2026: Grong, Vassfjellet och Narvikfjellet). Deras bilavstånd är framräknade med OSRM (table-anrop från alla centralorter till orten; median +0,7 % mot Google Maps) och ligger i `data/bilavstand_jul_2026.csv`. Grunddatas kolumn `Fotnot` följer med till destinationslistorna (den tas bort så länge den är tom).

Sammanslagna orter (en punkt per liftkort): Tänndalen, Ramundberget och Funäsdalsberget har inget eget dag- eller veckokort utan bara Fjällpasset, som gäller i sex områden (Tänndalen, Tänndalsvallen, Ramundberget, Funäsdalsberget, Tännäskröket och Kappruet). I Grunddata är de därför en rad, "Funäsfjällen (Fjällpasset)", med nedfarter och liftar för alla sex (151 nedfarter, 39 liftar) och Tänndalens koordinat. Vemdalsskalet och Björnrike är på samma sätt en rad, "Vemdalen", eftersom SkiStars Vemdalenpass är det enda kortet. Det gäller även Klövsjö/Storhogna (58 nedfarter, 37 liftar). Tännäskröket, Kappruet och Klövsjö/Storhogna har egna, billigare pass och ligger kvar som egna rader. Vilka berg ett liftkort gäller i står i Grunddatas kolumn `FleraBergInfo` (även för SkiStar Sälen), och rr-datan får en `<kolumn>FleraBergInfo` efter varje `<kolumn>ViktigInfo`. Notebookarna översätter fjolårets namn med `SAMMANSLAGNA`, och bilavståndet till en sammanslagen punkt är det kortaste till något av dess områden. Lindvallen/Högfjället och Tandådalen/Hundfjället (SkiStar Sälen) var redan en rad.

Veckopris (från jul 2026):
- Veckopriset är ett liftkort för en vecka: i första hand 7 dagar eller 6–8 dagar (6 skiddagar inom 8 dagar, en variant många anläggningar använder). Finns inget av dem används det pass som ligger närmast en vecka, och antalet dagar står i `antaldagar_veckopris`. Det gäller till exempel 6 dagar i Hassela och 5 dagar i Grong. Ylläs och Olos har 7-dagarspriset.
- Vuxenpris. Priserna är manuellt kontrollerade, se `Kommentar` och `priskoll_datum`.
- Ett veckopris jämförs med fjolåret bara om passet gäller lika många dagar båda åren (7 mot 7, 6–8 mot 6–8 och så vidare). 7 dagar och 6–8 dagar räknas inte som samma sak. Om antalet dagar har ändrats är `SkillnadPRCVecka`/`SkillnadKrVecka` tomma. Undantag: Idre Fjälls fjolårspris noterades som 6 dagar men gällde 6–8 dagar, så det jämförs.
- Fjolårets antal dagar hämtas ur fjolårets julfil (`Liftkort vinter 2026_1.xlsx`), där "6-8" ofta har blivit ett datum (2025-06-08) och ska läsas som 6–8. För sammanslagna rader gäller områdenas antal (Funäsfjällen: Funäsdalsberget, Vemdalen: Vemdalsskalet/Björnrike). Hemsedal saknar antal dagar i fjol och jämförs inte. Sportlovspriser används inte för veckojämförelsen.
- Anläggningar som har bekräftat stängt i jul (`öppenIJul` = Nej: Riksgränsen, Björkliden och Pallas) räknas inte med i jämförelsen, varken för dags- eller veckopris. De med oklart öppethållande räknas med.
- Jul 2026: 36 veckopriser är jämförbara. 27 har höjts, 6 är oförändrade och 3 har sänkts (Säfsen, Grong och Romme Alpin). Snittökningen är 5,5 % (135 kr) och medianökningen 4,8 % (110 kr). Bland de öppna destinationerna är 24 jämförbara: 20 har höjt, i snitt 6,4 % (173 kr). Mickelbacken och Hemsedal saknar antal dagar och jämförs inte.

### Sportlov
Kör [calculate-distances-sportlov.ipynb](sportlov/calculate-distances-sportlov.ipynb) uppifrån. Cellbeskrivningen nedan gäller den.

– Efter att priserna är inlagda (alla måste inte vara på plats), kör calculate-distances.ipynb. Den använder grundfilen från Google sheet. 
– Cell 4 räknar ut avståndet til närmaste skidbackar inom tio mil från centralorten eller i länet. Vi får också ut kommunsiffror – som vi verkligen borde se över i framtiden då vi hellre jobbar med närmaste backe än den mest relevanta. Det får bli en framtida grej.
- Cell 5 räknar ut prisskillnader från förra året. 
- Cell 6 räknar ut kommun- och länsskillnader. Vi använde inte dem den här säsongen (2025/2026)
– Lite senare skapas listan "Lista_närmaste2025.csv". Den är oviktig. "lista_nära2025.csv" är vad vi använder. Jag ska rensa det här dokumentet någon gång.
– Lista_sportlov och lista_mellandagar är listor med stora destinationer, avklippta från resten.
– Notera att riksdatan körs separat.


## Kom ihåg till säsong 2026/2027
– Skapa prisskillnadskolumn för julpubliceringarna. 
– För sportlovspublicering ska vi i år göra tidsserier där det går. Priserna för dagsturerna är korrekta. Inför säsong 2025/2026 räknade jag om veckopriserna till att fokusera på just vecko-priser, det vill säga antingen sju dagar eller 6-8 som är en specialvariant många använder. Därför är veckopriserna jämförbara först säsong 2026-2027 och en tidsserie är inte möjlig. 
– Bästa bilvägsavstånd finns endast för skidorter och ENDAST i Google sheet. Ingen annan stans. Dessa har tagits fram av Leo. 

