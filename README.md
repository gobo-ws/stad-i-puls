<img src="bilder/stad_i_puls.svg" alt="Stad i puls" width="400">

Stad i puls är ett ljusverk som visar vad som händer i Linköping just nu. Tio Astera NYX styrs från [Node-RED](https://nodered.org) av öppen data. Ljuset följer hur många som går förbi i Trädgårdsföreningen, hur parkeringarna fylls och töms och när tågen rullar in.

<img src="bilder/stad_i_puls_installation.jpg" alt="Tio Astera NYX på en ljusslinga med en lila våg, inomhusdemo" width="100%">

*Inomhusdemo av verket med de tio armaturerna och den lila vågen.*

[![Stad i puls, inomhusdemo på Vimeo](bilder/stad_i_puls_demo.jpg)](https://vimeo.com/1254974256)

*Film från inomhusdemon på Vimeo, 23 sekunder.*

Projektet har fått stöd från [Bertil och Britt Svenssons Stiftelse för Belysningsteknik](https://www.belysningsstiftelsen.se/).

Projektrapporten med bakgrund, metoder och slutsatser finns som [PDF](rapport/stad_i_puls_projektrapport.pdf).

Här ligger flödena som byggts under projektet. Ta gärna ett och byt ut effekterna mot egna.

## Vad som finns här

I `flows/` ligger det som körs i installationen. `stad-i-puls.json` är hela verket. De andra filerna är delarna var för sig och fungerar även fristående. Alla tre hämtar data och skickar ut resultatet från en nod som heter "Ut". Där kopplar du in din egen ljuslogik. Meddelandena har samma format som ljusmotorn i hela verket tar emot.

| Fil | Datakälla | Ut |
| --- | --- | --- |
| `stad-i-puls.json` | Besökare, parkering och tåg ihop | Tio NYX via OLA |
| `rorelsemonster.json` | [Rörelsemönster](https://www.linkoping.se/open/details?esc_entry=74&esc_context=1), Linköpings kommun | `besokare`: pulshastighet och senaste mätning |
| `parkering-linkoping-dukaten.json` | Parkering via [Dukaten](https://dukaten.parkknowit.com/docs/api/parkings#get-apiparkingsexternal) | `parking`: förändring i lediga platser |
| `trafikverket-tagankomst.json` | [Trafikverkets](https://data.trafikverket.se/documentation) tåg via Server-Sent Events | `train_arrival`: ett tåg har ankommit |

Exakt vad som finns i varje meddelande står i flikens beskrivning.

I `examples/` ligger andra datakällor som testats men inte används i verket.

| Fil | Datakälla |
| --- | --- |
| `malarbron-broexempel.json` | Broöppningar på Mälarbron, Södertälje kommun |
| `smhi-temp.json` | Lufttemperatur från SMHI |
| `parkering-linkoping-old.json` | Det gamla parkerings-API:et. Fungerar inte längre men får ligga kvar |

## Kom igång

Importera en fil i Node-RED (**Import** i menyn), läs texten på fliken och tryck **Deploy**. I fliktexten står vad flödet gör och vad som behövs.

### Trafikverket

Du behöver en egen API-nyckel från [data.trafikverket.se](https://data.trafikverket.se/documentation). Installera också [`@parasaurolophus/node-red-eventsource`](https://flows.nodered.org/node/@parasaurolophus/node-red-eventsource) via **Manage palette** innan du importerar. Saknas paketet startar inga flöden alls.

Nyckel och station lägger du som miljövariabler på fliken (dubbelklicka på fliken, **Edit flow**, **Environment Variables**):

- `trafikverket_authkey`, din API-nyckel
- `trafikverket_station`, platssignaturen, till exempel `Lp` för Linköping C

## Hela verket

Basen är en lila våg. Ju fler som går förbi i Trädgårdsföreningen, desto snabbare går den. En ledig parkeringsplats skickar en grön pixel genom raden, en upptagen skickar en röd. När ett tåg rullar in blinkar alla lampor rött i 30 sekunder.

Allt räknas ihop till en DMX-bild som skickas till OLA 30 gånger i sekunden.

Det mesta ställs in som miljövariabler på fliken: `OLA_HOST`, `OLA_PORT`, `OLA_UNIVERSE`, `FPS`, `START_HOUR` och `END_HOUR`, plus Trafikverkets nyckel och station. Som standard är ljuset tänt från 16 till 22. Längst ned finns knappar för att testa pixlar och tåg och för att styra vågen för hand. Hur besöksantalet blir hastighet står i kommentaren vid besöksdelen.

Flödet skriver också lite status till globala variabler (`stadipuls_*`). De används för en separat visning. Ljuset behöver dem inte.

## DMX

I installationen sitter en USB-dongel för CRMX i Raspberry Pi:n och [OLA](https://www.openlighting.org/ola/) sköter den. Flödet skickar DMX-bilden till OLA via HTTP (`set_dmx`) på universum 4 och i OLA är dongeln utgång på samma universum. Bara de 50 kanaler som används skickas.

En tidigare version skickade sACN med npm-modulen `sacn`. Den modulen skickar alltid alla 512 kanaler i varje paket. OLA skickade då hela universumet vidare till dongeln 30 gånger i sekunden och det klarade den inte. Loggen fylldes av "Resource temporarily unavailable" och lamporna fastnade. Med HTTP blir det en tiondel så mycket data och allt flyter. Hackar ljuset ändå kan du sänka `FPS`.

Mätningar visar att CRMX Nova USB TX tar emot ungefär 8 kB/s via USB, oavsett vilken hastighet porten öppnas med. Det räcker till cirka 280 kanaler vid 30 bilder per sekund, eller ett fullt universum vid cirka 15. Därför skickar flödet bara de kanaler som används.

NYX körs i RGBW-läge: kanal 1 dimmer, 2 röd, 3 grön, 4 blå och 5 vit.

## Om datakällorna

Rörelsemönster har fem mätpunkter men bara en gav användbar data: 343 i Trädgårdsföreningen. Vissa dagar kom ingen data därifrån heller. Då går vågen ner mot en lugn grundtakt i stället för att stanna.

Dukaten uppdaterar ungefär var 125:e sekund. I november 2026 var det bara 9 av 562 parkeringar som rapporterade lediga platser.

Trafikverket är stabilt och väldokumenterat, men det tar en stund att komma in i hur XML-frågorna byggs upp.

## Licens

Koden är MIT-licensierad, se [LICENSE](LICENSE). Fotot och texten i projektrapporten får delas med angivande av källa ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.sv)).

Johan Nilsson, [gobo.ws](https://gobo.ws)
