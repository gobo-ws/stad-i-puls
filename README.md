# Stad i puls

Ett ljuskonstverk som hämtar öppen data om staden och gör om den till ljus. Tio Astera Nyx styrs via DMX från Node-RED, och ljuset följer besökare, parkeringar och tåg i Linköping.

Projektet har fått stöd av Bertil och Britt Svenssons Stiftelse för Belysningsteknik och är anpassat för Vinterljus i Linköping, som pågår klockan 16 till 22.

Här ligger flödena jag har byggt längs vägen. Jag har försökt göra dem så att man kan ta ett exempel, byta ut mina ljuseffekter mot sina egna och komma igång.

## Innehåll

**flows/** innehåller delarna som används i installationen. Varje fil är ett eget flöde som hämtar data och går att använda för sig. Koppla en egen utnod (till exempel OLA) där det står "Koppla in DMX-logik här" eller "KOPPLA HÄR".

| Fil | Datakälla | Det behövs |
| --- | --- | --- |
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

### DMX via OLA

Parkeringsflödena skickar till OLA på `http://localhost:9090/set_dmx`, universum 4. Ändra adress och universum i funktionsnoderna om din uppsättning ser annorlunda ut. Färgerna är gjorda för Astera Nyx i RGBW-läge: kanal 1 är dimmer, 2 röd, 3 grön, 4 blå och 5 vit.

## Om datakällorna

Öppen data fungerar inte alltid som dokumentationen säger. Det här är det jag stötte på:

- **Rörelsemönster:** Av fem mätpunkter gav bara en (343, Trädgårdsföreningen) användbar data, och den saknade data vissa dagar. Flödet går mot en lugn grundhastighet när data uteblir.
- **Parkering:** Dukaten uppdaterar ungefär var 125:e sekund, och bara 9 av 562 parkeringar rapporterar antal lediga platser (november 2026).
- **Trafikverket:** Bra dokumentation och stabilt, men det tar en stund att komma in i frågespråket.

## Licens

MIT, se [LICENSE](LICENSE).

Johan Nilsson, [gobo.ws](https://gobo.ws)
