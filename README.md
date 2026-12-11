# Stad i puls

Ett ljuskonstverk som hämtar öppen data om staden och gör om den till ljus. Tio Astera Nyx styrs via DMX från Node-RED, och ljuset följer besökare, parkeringar och tåg i Linköping.

Projektet har fått stöd av Bertil och Britt Svenssons Stiftelse för Belysningsteknik och är anpassat för Vinterljus i Linköping, som pågår klockan 16 till 22.

Här ligger flödena jag har byggt längs vägen. Jag har försökt göra dem så att man kan ta ett exempel, byta ut mina ljuseffekter mot sina egna och komma igång.

## Innehåll

**flows/** innehåller det som används i installationen. `stad-i-puls.json` är hela verket, ihopsatt från de andra filerna. De övriga är delarna var för sig och går att använda för sig. Koppla en egen utnod (till exempel OLA) där det står "Koppla in DMX-logik här" eller "KOPPLA HÄR".

| Fil | Datakälla | Det behövs |
| --- | --- | --- |
| `stad-i-puls.json` | Alla tre ihop: besökare, parkering och tåg styr tio Nyx via sACN | allt nedan, plus OLA eller annan sACN-mottagare |
| `trafikverket-tagankomst.json` | Trafikverkets tåg, via Server-Sent Events | API-nyckel och paketet `@parasaurolophus/node-red-eventsource` |
| `rorelsemonster.json` | Rörelsemönster, Linköpings kommun | inget |
| `parkering-linkoping-dukaten.json` | Parkering via Dukaten. Skickar grön puls när fler platser blir lediga, röd när färre, till OLA. | inget |

**examples/** innehåller andra datakällor jag har provat men som inte används i installationen.

| Fil | Datakälla |
| --- | --- |
| `malarbron-broexempel.json` | Broöppningar på Mälarbron, Södertälje kommun |
| `smhi-temp.json` | Lufttemperatur från SMHI |
| `parkering-linkoping-old.json` | Det gamla parkerings-API:et. Fungerar inte längre, ligger kvar som exempel. |

## Komma igång

1. Öppna Node-RED och välj Import i menyn. Välj en av filerna.
2. Läs texten i flikens egenskaper. Där står vad flödet gör och vad det kräver.
3. Tryck på Deploy.

### Trafikverket

Registrera dig på [data.trafikverket.se](https://data.trafikverket.se/documentation) och hämta en API-nyckel. Installera paketet `@parasaurolophus/node-red-eventsource` under Hantera paletter. Utan paketet startar inga flöden alls, så installera det innan du importerar.

Nyckeln och stationen anges som miljövariabler i flikens egenskaper (Redigera flik, Miljövariabler):

- `trafikverket_authkey`: din API-nyckel
- `trafikverket_station`: platssignatur, till exempel `Lp` för Linköping C

### Flödet Stad i puls

En lila våg är bas, och hastigheten följer antalet besökare i Trädgårdsföreningen. Ovanpå vandrar en grön pixel när fler parkeringsplatser blir lediga och en röd när färre blir det. När ett tåg ankommer blinkar alla armaturer rött i 30 sekunder. Allt skickas som en enda DMX-bild med sACN, 30 gånger per sekund, så att delarna inte skriver över varandra.

Inställningar ligger som miljövariabler i flikens egenskaper (SACN_HOST, SACN_UNIVERSE, START_HOUR, END_HOUR). Trafikverkets nyckel och station läggs till där också. Ljuset är tänt klockan 16 till 22. Vågens hastighet och testknappar för pixlar och tåg finns som injektnoder längst ned i flödet. Hur besöksantalet blir vågens hastighet står i kommentaren vid besöksdelen.

Ljusmotorn använder npm-modulen `sacn`. Node-RED installerar den själv vid deploy om `functionExternalModules` är på i `settings.js`, vilket är standard.

Flödet skriver också status till några globala variabler (`stadipuls_*`). De är till för en separat statusvisning och behövs inte för ljuset.

### DMX via OLA

I installationen sitter en USB-sändare för CRMX på samma Raspberry Pi. OLA är drivrutin för den. `stad-i-puls.json` skickar sACN till `127.0.0.1`, universum 4, och i OLA har universum 4 en E1.31-ingång och USB-enheten som utgång. Tar OLA inte emot på 127.0.0.1, sätt `SACN_HOST` till datorns egen IP-adress. Har du en sändare som tar emot sACN över nätverket kan du skicka direkt till den och hoppa över OLA.

Parkeringsflödena skickar till OLA på `http://localhost:9090/set_dmx`, universum 4. Ändra adress och universum i funktionsnoderna om din uppsättning ser annorlunda ut. Färgerna är gjorda för Astera Nyx i RGBW-läge: kanal 1 är dimmer, 2 röd, 3 grön, 4 blå och 5 vit.

## Om datakällorna

Öppen data fungerar inte alltid som dokumentationen säger. Det här är det jag stötte på:

- **Rörelsemönster:** Av fem mätpunkter gav bara en (343, Trädgårdsföreningen) användbar data, och den saknade data vissa dagar. Flödet går mot en lugn grundhastighet när data uteblir.
- **Parkering:** Dukaten uppdaterar ungefär var 125:e sekund, och bara 9 av 562 parkeringar rapporterar antal lediga platser (november 2026).
- **Trafikverket:** Bra dokumentation och stabilt, men det tar en stund att komma in i frågespråket.

## Licens

MIT, se [LICENSE](LICENSE).

Johan Nilsson, [gobo.ws](https://gobo.ws)
