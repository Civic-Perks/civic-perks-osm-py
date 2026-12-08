# Paraguay — OpenStreetMap places and cities

The named places and the cities of **Paraguay** (PY), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 84,672 places in 7 part(s) of this repository
- 8,634 cities, towns, villages and hamlets in 1 file(s) under `cities/`
- source: OpenStreetMap, Geofabrik extract
- licence: ODbL-1.0 — data © OpenStreetMap contributors

`index.json` lists every part with its count, its size and the latitude band it covers
(`south`/`north`), so a reader picks the band a street falls in. The dataset is built from the
country's OpenStreetMap extract by `mirror/country_jobs/` in the Civic Perks repository.

## Cities

The cities and towns this repository names — **23 cities**, **337 towns** and 8,274 smaller settlements, 8,634 rows in all:

| City | Kind | Latitude | Longitude |
| --- | --- | ---: | ---: |
| Asunción | city | -25.2800 | -57.6344 |
| Caaguazú | city | -25.4662 | -56.0182 |
| Capiatá | city | -25.3548 | -57.4427 |
| Ciudad del Este | city | -25.5169 | -54.6169 |
| Concepción | city | -23.4068 | -57.4428 |
| Coronel Oviedo | city | -25.4501 | -56.4407 |
| Encarnación | city | -27.3376 | -55.8670 |
| Fernando de la Mora | city | -25.3282 | -57.5521 |
| Formosa | city | -26.1853 | -58.1745 |
| Foz do Iguaçu | city | -25.5304 | -54.5831 |
| Lambaré | city | -25.3455 | -57.6262 |
| Limpio | city | -25.1729 | -57.4778 |
| Luque | city | -25.2665 | -57.4927 |
| Mariano Roque Alonso | city | -25.2118 | -57.5346 |
| Pedro Juan Caballero | city | -22.5498 | -55.7384 |
| Piribebuy | city | -25.4651 | -57.0432 |
| Ponta Porã | city | -22.5287 | -55.7234 |
| Posadas | city | -27.3665 | -55.8943 |
| Salto del Guaira | city | -24.0580 | -54.3470 |
| San Lorenzo | city | -25.3425 | -57.5094 |
| Villa Elisa | city | -25.3715 | -57.5898 |
| Villarrica | city | -25.7810 | -56.4479 |
| Ñemby | city | -25.3925 | -57.5471 |
| 25 de Diciembre | town | -24.8132 | -56.7268 |
| Abaí | town | -26.0409 | -55.9442 |
| Abaí | town | -26.0387 | -55.9467 |
| Acahay | town | -25.9140 | -57.1142 |
| Acahay | town | -25.9134 | -57.1131 |
| Alberdi | town | -26.1854 | -58.1425 |
| Altos | town | -25.2637 | -57.2505 |
| Altos | town | -25.2617 | -57.2493 |
| Antequera | town | -24.0857 | -57.2003 |
| Aral Moreira | town | -22.9511 | -55.6268 |
| Areguá | town | -25.3129 | -57.3847 |
| Arroyito | town | -23.1737 | -56.7749 |
| Arroyos y Esteros | town | -25.0563 | -57.0960 |
| Arroyos y Esteros | town | -25.0542 | -57.0971 |
| Atyrá | town | -25.2806 | -57.1729 |
| Atyrá | town | -25.2796 | -57.1708 |
| Ayolas | town | -27.3899 | -56.8447 |
| Bahía Negra | town | -20.2309 | -58.1691 |
| Barrio La Amistad | town | -27.3378 | -55.8150 |
| Bela Vista | town | -22.1073 | -56.5317 |
| Bella Vista | town | -27.0422 | -55.5771 |
| Bella Vista | town | -22.1232 | -56.5133 |
| Belén | town | -23.4699 | -57.2636 |
| Belén | town | -23.4691 | -57.2622 |
| Benjamín Aceval | town | -24.9947 | -57.5524 |
| Boquerón | town | -26.2543 | -56.2432 |
| Boquerón | town | -26.2536 | -56.2436 |
| Borja | town | -25.9510 | -56.4956 |
| Borja | town | -25.9507 | -56.4962 |
| Buena Vista | town | -26.1839 | -56.0828 |
| Caacupé | town | -25.3857 | -57.1405 |
| Caapucú | town | -26.2336 | -57.1821 |
| Caazapá | town | -26.1973 | -56.3666 |
| Cambyretá | town | -27.3590 | -55.7614 |
| Campo Aceval | town | -23.2011 | -59.7670 |
| Candelaria | town | -27.4612 | -55.7441 |
| Capiibary | town | -24.7261 | -56.0162 |

The other 300 towns are in the same files, in name order within their part.

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.
