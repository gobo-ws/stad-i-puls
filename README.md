# Stad i puls

Stad i puls är ett ljusverk som visar vad som händer i Linköping just nu. Tio Astera NYX styrs från [Node-RED](https://nodered.org) av öppen data.  
Hur många som går förbi i Trädgårdsföreningen, hur parkeringarna fylls och töms och när tågen kommer in.

Projektet har fått stöd från [Bertil och Britt Svenssons Stiftelse för Belysningsteknik](https://www.belysningsstiftelsen.se/).

Här ligger flödena som byggts under projektet. Ta gärna ett och byt ut effekterna mot egna.

## Vad som finns här

I `flows/` ligger det som körs i installationen. `stad-i-puls.json` är hela verket. De andra filerna är delarna var för sig och fungerar även fristående. De är byggda på samma sätt, att data hämtas, bearbetas och skickas ut från en nod som heter "Ut". Där kopplar du in din egen ljuslogik. Meddelandena har samma format som ljusmotorn i hela verket tar emot.

| Fil | Datakälla | Ut | Behöver |
| --- | --- | --- | --- |
| `stad-i-puls.json` | Besökare, parkering och tåg ihop | Tio NYX via sACN | Allt nedan, plus OLA eller annan sACN-mottagare |
| `rorelsemonster.json` | [Rörelsemönster](https://www.linkoping.se/open/details?esc_entry=74&esc_context=1), Linköpings kommun | `besokare`: pulshastighet och senaste mätning | Inget |
| `parkering-linkoping-dukaten.json` | Parkering via [Dukaten](https://dukaten.parkknowit.com/docs/api/parkings#get-apiparkingsexternal) | `parking`: förändring i lediga platser | Inget |
| `trafikverket-tagankomst.json` | [Trafikverkets](https://data.trafikverket.se/documentation) tåg via Server-Sent Events | `train_arrival`: ett tåg har ankommit | API-nyckel och `@parasaurolophus/node-red-eventsource` |

Exakt vad som finns i varje meddelande står i flikens beskrivning.

I `examples/` ligger andra datakällor som testats men inte används i verket.

| Fil | Datakälla |
| --- | --- |
| `malarbron-broexempel.json` | Broöppningar på Mälarbron, Södertälje kommun |
| `smhi-temp.json` | Lufttemperatur från SMHI |
| `parkering-linkoping-old.json` | Det gamla parkerings-API:et. Fungerar inte längre men får ligga kvar |

## Kom igång

Importera en fil i Node-RED (Import i menyn), läs texten på fliken och tryck Deploy. I fliktexten står vad flödet gör och vad som behövs.

### Trafikverket

Du behöver en egen API-nyckel från [data.trafikverket.se](https://data.trafikverket.se/documentation). Installera också [`@parasaurolophus/node-red-eventsource`](https://flows.nodered.org/node/@parasaurolophus/node-red-eventsource) under Hantera paletter innan du importerar. Saknas paketet startar inga flöden alls.

Nyckel och station lägger du som miljövariabler på fliken (Redigera flik, Miljövariabler):

- `trafikverket_authkey`, din API-nyckel
- `trafikverket_station`, platssignaturen, till exempel `Lp` för Linköping C

### Hela verket

Basen är en lila våg. Ju fler som går förbi i Trädgårdsföreningen, desto snabbare går den. Blir en parkeringsplats ledig vandrar en grön pixel genom raden. Blir en upptagen kommer en röd. När ett tåg rullar in blinkar alla lampor rött i 30 sekunder.

Allt räknas ihop till en DMX-bild som går ut som sACN 30 gånger i sekunden.

Det mesta ställs in som miljövariabler på fliken: `SACN_HOST`, `SACN_UNIVERSE`, `START_HOUR` och `END_HOUR`, plus Trafikverkets nyckel och station. Som standard är ljuset tänt från 16 till 22. Längst ned finns knappar för att testa pixlar och tåg och för att styra vågen för hand. Hur besöksantalet blir hastighet står i kommentaren vid besöksdelen.

Ljusmotorn använder npm-modulen `sacn`. Node-RED hämtar den själv vid deploy, så länge `functionExternalModules` är på i `settings.js`. Det är den från start.

Flödet skriver också lite status till globala variabler (`stadipuls_*`). De används för en separat visning. Ljuset behöver dem inte.

### DMX

I installationen sitter en USB-dongel för CRMX i Raspberry Pi:n och [OLA](https://www.openlighting.org/ola/) sköter den. Flödet skickar sACN till `127.0.0.1` på universum 4. I OLA har universum 4 en E1.31-ingång och dongeln som utgång. Kommer inget fram kan du prova med Pi:ns egen IP i `SACN_HOST`. Har du en sändare som tar emot sACN över nätverket kan du skicka direkt dit och skippa OLA.

NYX körs i RGBW-läge: kanal 1 dimmer, 2 röd, 3 grön, 4 blå och 5 vit.

## Om datakällorna

Öppen data gör inte alltid som dokumentationen lovar.

Rörelsemönster har fem mätpunkter men bara en gav användbar data: 343 i Trädgårdsföreningen. Vissa dagar kom ingen data därifrån heller. Då går vågen ner mot en lugn grundtakt i stället för att stanna.

Dukaten uppdaterar ungefär var 125:e sekund. I november 2026 var det bara 9 av 562 parkeringar som rapporterade lediga platser.

Trafikverket är stabilt och väldokumenterat, men det tar en stund att komma in i hur XML-frågorna byggs upp.

## Licens

MIT, se [LICENSE](LICENSE).

Johan Nilsson, [gobo.ws](https://gobo.ws)
