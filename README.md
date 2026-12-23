# Paraguay — OpenStreetMap places and cities

The named places and the cities of **Paraguay** (PY), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 84,747 places in 7 part(s) of this repository
- 8,634 cities, towns, villages and hamlets in 1 file(s) under `cities/`
- 3,017 transport stops and 304 route relations under `transport/` (stops `[id, lat, lon, name, kind, mode, routeIds[]]`; routes `[routeId, mode, ref, name, from, to, operator, colour, destinations[], stops[]]`)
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
| Barrio La Amistad | town | -27.3375 | -55.8153 |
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
| Capitán Bado | town | -23.2653 | -55.5373 |
| Capitán Mauricio José Troche | town | -25.6159 | -56.2774 |
| Capitán Meza | town | -26.8303 | -55.3387 |
| Caraguatay | town | -25.2401 | -56.8244 |
| Carapeguá | town | -25.7687 | -57.2467 |
| Carapeguá | town | -25.7676 | -57.2425 |
| Carayaó | town | -25.2003 | -56.3972 |
| Carayaó | town | -25.1995 | -56.3991 |
| Carlos Antonio López | town | -26.3985 | -54.7568 |
| Carmen del Paraná | town | -27.2209 | -56.1479 |
| Cecilio Báez | town | -25.0700 | -56.2431 |
| Cecilio Báez | town | -25.0695 | -56.2429 |
| Cerrito | town | -27.3394 | -57.6398 |
| Cerrito | town | -24.9563 | -57.5477 |
| Choré | town | -24.1859 | -56.5833 |
| Clorinda | town | -25.2900 | -57.7126 |
| Colonia la Fortuna Sub-Urbano | town | -25.2005 | -54.9230 |
| Colonia Menno | town | -22.3821 | -59.8313 |
| Concepción | town | -23.4047 | -57.4355 |
| Concepción - Yby Yau | town | -22.9671 | -56.5437 |
| Concepción - Yby Yau | town | -22.9665 | -56.5448 |
| Corateí | town | -27.4201 | -56.9655 |
| Corateí | town | -27.4186 | -56.9648 |
| Coronel Bogado | town | -27.1625 | -56.2391 |
| Coronel Bogado | town | -27.1605 | -56.2414 |
| Coronel Martínez | town | -25.7604 | -56.6182 |
| Coronel Martínez | town | -25.7592 | -56.6192 |
| Coronel Sapucaia | town | -23.2719 | -55.5288 |
| Corpus Christi | town | -24.0786 | -54.9400 |
| Cruce Guaraní | town | -24.2625 | -54.8763 |
| Cruce Itakyry | town | -25.0947 | -54.9605 |
| Curuguaty | town | -24.4694 | -55.6945 |
| Doctor Botrell | town | -25.6149 | -56.3399 |
| Doctor Juan Eulogio Estigarribia | town | -25.3715 | -55.7045 |
| Doctor Juan León Mallorquín | town | -25.4293 | -55.2525 |
| Doctor Juan Manuel Frutos | town | -25.3860 | -55.8332 |
| Doctor Juan Manuel Frutos | town | -25.3837 | -55.8336 |
| Doctor Moisés Bertoni | town | -26.3560 | -56.4848 |
| Doctor Moisés S. Bertoni | town | -26.3569 | -56.4851 |
| Domingo Martínez de Irala | town | -25.9109 | -54.6295 |
| Domingo Martínez de Irala | town | -25.9105 | -54.6291 |
| Edelira Km. 20 | town | -26.7676 | -55.2781 |
| Edelira Km. 20 | town | -26.7672 | -55.2790 |
| Emboscada | town | -25.1251 | -57.3495 |
| EMILIANORE | town | -25.9900 | -55.7498 |
| Eusebio Ayala | town | -25.3826 | -56.9623 |
| Eusebio Ayala | town | -25.3824 | -56.9604 |
| Filadelfia | town | -22.3606 | -60.0332 |
| Filadelfia | town | -22.3525 | -60.0352 |
| Fuerte Olimpo | town | -21.0385 | -57.8748 |
| Félix Pérez Cardozo | town | -25.7446 | -56.5191 |
| General Artigas | town | -26.9333 | -56.2219 |
| General Artigas | town | -26.9328 | -56.2245 |
| General Bernardino Caballero | town | -25.6914 | -56.8616 |
| General Elizardo Aquino | town | -24.4465 | -56.8994 |
| General Elizardo Aquino | town | -24.4442 | -56.8995 |
| General Eugenio A. Garay | town | -25.9679 | -56.1869 |
| General Francisco Caballero Álvarez | town | -24.1556 | -54.6656 |
| General Higinio Morínigo | town | -26.0273 | -56.0846 |
| General Higinio Morínigo | town | -26.0270 | -56.0851 |
| General Isidoro Resquín | town | -24.0626 | -56.4506 |
| General José Eduvigis Díaz | town | -27.2009 | -58.3667 |
| Guarambaré | town | -25.4989 | -57.4718 |
| Guarambaré | town | -25.4921 | -57.4559 |
| Guarambaré | town | -25.4905 | -57.4555 |
| Guayaibí | town | -24.5311 | -56.4051 |
| Guayaibí | town | -24.5277 | -56.4067 |
| Guaíra | town | -24.0852 | -54.2567 |
| Hernandarias | town | -25.4042 | -54.6320 |
| Hohenau | town | -27.0713 | -55.6400 |
| Horqueta | town | -23.3446 | -57.0514 |
| Horqueta | town | -23.3443 | -57.0519 |
| Hugua Hu | town | -25.3714 | -57.2204 |
| Humaitá | town | -27.0693 | -58.5075 |
| Iruña | town | -26.1118 | -55.0564 |
| Iruña | town | -26.1115 | -55.0571 |
| Isla Pucú | town | -25.3084 | -56.8994 |
| Ita Ybu | town | -25.8589 | -56.4430 |
| Itacurubí de la Cordillera | town | -25.4634 | -56.8519 |
| Itacurubí de la Cordillera | town | -25.4632 | -56.8480 |
| Itacurubí del Rosario | town | -24.5360 | -56.8249 |
| Itacurubí del Rosario | town | -24.5354 | -56.8237 |
| Itakyry | town | -24.9828 | -55.1520 |
| Itanará | town | -23.7520 | -55.4645 |
| Itapé | town | -25.8520 | -56.6147 |
| Itapé | town | -25.8520 | -56.6138 |
| Itapúa Poty | town | -26.6309 | -55.5202 |
| Itapúa Poty | town | -26.6308 | -55.5205 |
| Itauguá | town | -25.3947 | -57.3533 |
| Iturbe | town | -26.0584 | -56.4874 |
| Iturbe | town | -26.0541 | -56.4862 |
| Ituzaingó | town | -27.5896 | -56.6893 |
| Itá | town | -25.5075 | -57.3632 |
| José A. Fassardi | town | -25.9796 | -56.1218 |
| José Domingo Ocampos | town | -25.4128 | -55.4288 |
| José Falcón | town | -25.2159 | -57.7131 |
| Juan de Mena | town | -24.9541 | -56.7628 |
| Juan Emilio O'Leary | town | -25.4210 | -55.3741 |
| Juan León Mallorquín | town | -25.4301 | -55.2550 |
| Juan Sinforiano Bogarín | town | -25.1141 | -56.0526 |
| Juan Sinforiano Bogarín | town | -25.1137 | -56.0560 |
| Julián Augusto Saldívar | town | -25.4493 | -57.4439 |
| Julián Augusto Saldívar | town | -25.4439 | -57.4430 |
| Katueté | town | -24.2485 | -54.7596 |
| La Colmena | town | -25.8856 | -56.8404 |
| La Colmena | town | -25.8839 | -56.8408 |
| La Herencia | town | -23.2373 | -59.1757 |
| La Paloma | town | -24.1319 | -54.6120 |
| La Paloma del Espíritu Santo | town | -24.1324 | -54.6122 |
| La Patria | town | -21.3516 | -61.5232 |
| Laureles | town | -27.2505 | -57.4582 |
| Laureles | town | -27.2499 | -57.4575 |
| Liberación | town | -24.1921 | -56.4350 |
| Lima | town | -23.8837 | -56.4799 |
| Lima | town | -23.8807 | -56.4824 |
| Lolita | town | -23.0275 | -59.6624 |
| Loma Grande | town | -25.1764 | -57.2326 |
| Loma Plata | town | -22.3849 | -59.8382 |
| Loreto | town | -23.2749 | -57.3264 |
| Loreto | town | -23.2746 | -57.3238 |
| Los Cedrales | town | -25.6584 | -54.7205 |
| Los Cedrales | town | -25.6564 | -54.7222 |
| Maciel | town | -26.1825 | -56.4727 |
| Maciel | town | -26.1824 | -56.4721 |
| Mariscal Estigarribia | town | -22.0298 | -60.5984 |
| María Auxiliadora | town | -26.5316 | -55.2591 |
| Mayor José de Jesús Martínez | town | -27.1468 | -58.2297 |
| Mayor José de Jesús Martínez | town | -27.1464 | -58.2292 |
| Mayor Julio Dionisio Otaño | town | -26.3534 | -54.7215 |
| Mayor Julio Dionisio Otaño | town | -26.3528 | -54.7217 |
| Mbaracayú | town | -25.0283 | -54.8241 |
| Mbocayaty del Guairá | town | -25.7148 | -56.4080 |
| Mbocayaty del Yhaguy | town | -25.3429 | -56.7276 |
| Mbocayaty del Yhaguy | town | -25.3418 | -56.7263 |
| Mbuyapey | town | -26.2206 | -56.7572 |
| Minga Guazú | town | -25.4910 | -54.7677 |
| Minga Porá | town | -24.8760 | -54.9353 |
| Montecarlo | town | -26.5674 | -54.7590 |
| Nanawa | town | -25.2830 | -57.7008 |
| Naranjal | town | -25.9740 | -55.1901 |
| Natalicio Talavera | town | -25.6547 | -56.3084 |
| Natalicio Talavera | town | -25.6538 | -56.3088 |
| Neu-Halbstadt (Neuland) | town | -22.6480 | -60.1272 |
| Nueva Asunción | town | -25.2520 | -57.6415 |
| Nueva Esperanza | town | -24.5077 | -54.8571 |
| Nueva Esperanza | town | -24.5060 | -54.8576 |
| Nueva Germania | town | -23.9121 | -56.7011 |
| Nueva Germania | town | -23.9100 | -56.7025 |
| Nueva Italia | town | -25.6110 | -57.4659 |
| Nueva Londres | town | -25.4049 | -56.5498 |
| Nueva Londres | town | -25.4045 | -56.5498 |
| Nueva Mestre | town | -23.1393 | -58.8541 |
| Obligado | town | -27.0553 | -55.6294 |
| Osterwick | town | -22.4126 | -59.8787 |
| Paraguarí | town | -25.6207 | -57.1476 |
| Paraguarí | town | -25.6203 | -57.1505 |
| Paranhos | town | -23.8928 | -55.4287 |
| Paso Barreto | town | -23.0484 | -57.1219 |
| Paso Barreto | town | -23.0472 | -57.1232 |
| Paso de Patria | town | -27.2431 | -58.5499 |
| Paso de Patria | town | -27.2428 | -58.5417 |
| Paso Yobái | town | -25.7184 | -56.0022 |
| Paso Yobái | town | -25.7133 | -56.0016 |
| Pedrozo | town | -25.3742 | -57.2212 |
| Pilar | town | -26.8583 | -58.3034 |
| Pindoty Porá | town | -23.9836 | -55.0402 |
| Pirapó | town | -26.8575 | -55.5438 |
| Pirayú | town | -25.4839 | -57.2364 |
| Pirayú | town | -25.4835 | -57.2372 |
| Piribebuy | town | -25.4644 | -57.0422 |
| Porto Murtinho | town | -21.6981 | -57.8836 |
| Pozo Colorado | town | -23.4923 | -58.7972 |
| Pozo Hondo | town | -22.3708 | -62.5163 |
| Presidente Franco | town | -25.5652 | -54.6156 |
| Primero de Marzo | town | -25.1530 | -56.9280 |
| Puerto Adela | town | -24.4844 | -54.3857 |
| Puerto Carmelo Peralta | town | -21.6811 | -57.9063 |
| Puerto Casado | town | -22.2858 | -57.9431 |
| Puerto Esperanza | town | -26.0210 | -54.6108 |
| Puerto Iguazú | town | -25.6107 | -54.5764 |
| Puerto Pinasco | town | -22.6457 | -57.8405 |
| Puerto Rico | town | -26.8168 | -55.0267 |
| Puerto Triunfo | town | -26.7821 | -55.0382 |
| Puerto Triunfo | town | -26.7816 | -55.0387 |
| Quiindy | town | -25.9758 | -57.2324 |
| Quyquyhó | town | -26.2317 | -56.9889 |
| Quyquyhó | town | -26.2311 | -56.9888 |
| Raúl Arsenio Oviedo | town | -25.1951 | -55.6037 |
| Raúl Arsenio Oviedo | town | -25.1942 | -55.6043 |
| Remansito | town | -25.1608 | -57.5559 |
| Repatriación | town | -25.5366 | -55.9931 |
| Salto del Guairá | town | -24.0617 | -54.3056 |
| San Agustín | town | -25.8456 | -55.8915 |
| San Agustín | town | -25.8439 | -55.8892 |
| San Alberto | town | -24.9765 | -54.9116 |
| San Antonio | town | -25.4115 | -57.5758 |
| San Bernardino | town | -25.3088 | -57.2958 |
| San Carlos | town | -26.1318 | -55.8004 |
| San Carlos del Apa | town | -22.2451 | -57.2874 |
| San Estanislao | town | -24.6665 | -56.4470 |
| San Estanislao | town | -24.6657 | -56.4417 |
| San Francisco | town | -26.3052 | -56.0689 |
| San Ignacio | town | -27.2584 | -55.5392 |
| San Ignacio Guazú | town | -26.8920 | -57.0256 |
| San Ignacio Guazú | town | -26.8883 | -57.0256 |
| San José de los Arroyos | town | -25.5323 | -56.7318 |
| San José Obrero | town | -25.1772 | -56.9143 |
| San Juan Bautista | town | -26.6690 | -57.1456 |
| San Juan Bautista del Ñeembucú | town | -26.6710 | -57.9050 |
| San Juan del Paraná | town | -27.3029 | -55.9639 |
| San Juan Nepomuceno | town | -26.1116 | -55.9360 |
| San Miguel | town | -26.5346 | -57.0392 |
| San Miguel | town | -26.5346 | -57.0388 |
| San Pablo | town | -24.1043 | -56.8649 |
| San Patricio | town | -26.9767 | -56.8273 |
| San Patricio | town | -26.9753 | -56.8272 |
| San Pedro de Ycuamandyyú | town | -24.0914 | -57.0771 |
| San Pedro del Paraná | town | -26.8338 | -56.2091 |
| San Pedro del Paraná | town | -26.8333 | -56.2075 |
| San Roque Gonzáles de Santa Cruz | town | -25.8816 | -57.2903 |
| San Roque González de Santa Cruz | town | -25.9466 | -56.2506 |
| San Roque González de Santa Cruz | town | -25.8814 | -57.2891 |
| San Roque+ | town | -24.4799 | -56.0857 |
| San Salvador | town | -25.9431 | -56.4710 |
| San Salvador, Área Urbana | town | -25.9424 | -56.4721 |
| Santa Elena | town | -25.4145 | -56.7972 |
| Santa Elena | town | -25.4142 | -56.7976 |
| Santa Fé del Paraná | town | -25.2270 | -54.7033 |
| Santa Rita | town | -25.8005 | -55.0934 |
| Santa Rosa de Lima | town | -26.8864 | -56.8493 |
| Santa Rosa del Aguaray | town | -23.8260 | -56.5207 |
| Santa Rosa del Mbutuy | town | -24.9797 | -56.2540 |
| Santa Rosa del Mbutuy | town | -24.9787 | -56.2540 |
| Santa Rosa del Monday | town | -25.8144 | -54.9050 |
| Santiago | town | -27.1407 | -56.7641 |
| Santiago | town | -27.1402 | -56.7634 |
| Sapucaí | town | -25.6682 | -56.9522 |
| Sapucaí | town | -25.6649 | -56.9551 |
| Sete Quedas | town | -23.9788 | -55.0428 |
| Sexta División de Infantería | town | -22.0184 | -60.6192 |
| Simón Bolívar | town | -25.0533 | -56.3270 |
| Simón Bolívar | town | -25.0510 | -56.3264 |
| Tacuati | town | -23.4573 | -56.7385 |
| Tavapy | town | -25.6637 | -54.9959 |
| Tavaí | town | -26.1781 | -55.4976 |
| Tebicuary-mí | town | -25.9151 | -56.6739 |
| Tebicuary-mí | town | -25.7795 | -56.6472 |
| Tebicuary-mí | town | -25.7789 | -56.6472 |
| Tembiaporá | town | -25.3259 | -55.3797 |
| Tembiaporá | town | -25.3244 | -55.3794 |
| Tobatí | town | -25.2602 | -57.0824 |
| Toledo | town | -24.9700 | -55.6210 |
| Tres de Febrero | town | -25.2464 | -55.7762 |
| Tres de Febrero | town | -25.2458 | -55.7753 |
| Trinidad | town | -27.1299 | -55.7045 |
| Unión | town | -24.8076 | -56.5191 |
| Valenzuela | town | -25.5947 | -56.8707 |
| Vallemí | town | -22.1565 | -57.9517 |
| Vallemí | town | -22.1545 | -57.9503 |
| Vaquería | town | -25.0017 | -55.8225 |
| Vaquería | town | -24.9980 | -55.8225 |
| Villa del Rosario | town | -24.4233 | -57.1130 |
| Villa Florida | town | -26.4084 | -57.1252 |
| Villa Hayes | town | -25.0929 | -57.5247 |
| Villa Militar | town | -22.0294 | -60.6097 |
| Villa Oliva | town | -26.0161 | -57.8576 |
| Villa Ygatimí | town | -24.1232 | -55.6435 |
| Villa Ygatimí | town | -24.1229 | -55.6447 |
| Villalbín | town | -27.1387 | -57.9303 |
| Villalbín | town | -27.1381 | -57.9298 |
| Villeta | town | -25.5045 | -57.5694 |
| Wanda | town | -25.9693 | -54.5697 |
| Yaguarón | town | -25.5631 | -57.2857 |
| Yasy Cañy | town | -24.5236 | -55.8829 |
| Yataity del Guairá | town | -25.6891 | -56.4668 |
| Yataity del Guairá | town | -25.6877 | -56.4674 |
| Yataity del Norte | town | -24.8459 | -56.3560 |
| Yatytay | town | -26.6728 | -55.0877 |
| Yby Yaú | town | -22.9664 | -56.5447 |
| Ybycuí | town | -26.0213 | -57.0184 |
| Ybycuí | town | -26.0187 | -57.0178 |
| Ybyrarobaná | town | -24.3097 | -55.0536 |
| Yegros | town | -26.4556 | -56.4036 |
| Yegros | town | -26.4555 | -56.4038 |
| Yguazú | town | -25.4634 | -55.0012 |
| Yhovy | town | -25.2023 | -55.6839 |
| Yhú | town | -25.0570 | -55.9224 |
| Yhú | town | -25.0564 | -55.9224 |
| Ypacaraí | town | -25.4047 | -57.2858 |
| Ypané | town | -25.4574 | -57.5093 |
| Ypejhú | town | -23.8882 | -55.4412 |
| Ypejhú | town | -23.8874 | -55.4422 |
| Yrybucuá | town | -24.4800 | -56.0857 |
| Yuty | town | -26.6141 | -56.2475 |
| Zanja Pytá | town | -22.6311 | -55.6304 |
| Zanja Rugua | town | -27.3195 | -57.5919 |
| Ñacunday | town | -25.9798 | -54.6832 |
| Ñacunday | town | -25.9791 | -54.6835 |
| Ñumí | town | -25.9515 | -56.3284 |
| Ñumí | town | -25.9503 | -56.3295 |

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.
