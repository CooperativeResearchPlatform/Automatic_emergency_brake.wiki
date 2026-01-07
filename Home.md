# Modern Autóipari Szoftverfejlesztés

Bevezetés – automatizált vezetési rendszerek architektúrája, alapfogalmak – 90 perc (információ feldolgozási lánc, szenzoroktól az aktuátorokig, rendszerszintű fogalmak)

## Tartalom

- [Modern Autóipari Szoftverfejlesztés](#modern-autóipari-szoftverfejlesztés)
	- [Tartalom](#tartalom)
	- [Bevezetés és Alapfogalmak](#bevezetés-és-alapfogalmak)
		- [Mi az az automatizált vezetési rendszer (ADAS)?](#mi-az-az-automatizált-vezetési-rendszer-adas)
	- [Az információfeldolgozási lánc: A szenzortól az aktuátorig](#az-információfeldolgozási-lánc-a-szenzortól-az-aktuátorig)
		- [Az Érzékelési Réteg: Szenzortechnológiák (kb. 35 perc)](#az-érzékelési-réteg-szenzortechnológiák-kb-35-perc)
			- [Főbb szenzortípusok](#főbb-szenzortípusok)

## Bevezetés és Alapfogalmak

### Mi az az automatizált vezetési rendszer (ADAS)?

A fejlett vezetéstámogató rendszerek (Advanced Driver-Assistance Systems - ADAS) olyan elektronikus rendszerek, amelyek segítik a járművezetőt a vezetés során. Céljuk a biztonság növelése és a vezetési komfort javítása. Ahogy a technológia fejlődik, ezek a rendszerek egyre több feladatot vesznek át a vezetőtől, elvezetve minket a teljesen automatizált vezetés felé.

## Az információfeldolgozási lánc: A szenzortól az aktuátorig

Az automatizált vezetési rendszerek működése egy logikai lánc mentén írható le, amely a környezet érzékelésétől a jármű fizikai beavatkozásáig tart.

1. **Érzékelés (Sensing):** A rendszer szenzorok (kamera, radar, lidar, ultrahang stb.) segítségével gyűjt nyers adatokat a jármű környezetéről.
2. **Észlelés és Modellalkotás (Perception & Modelling):** A szenzoradatok feldolgozásával a rendszer felépít egy digitális modellt a környezetről, a saját (ego) járműről és a vezetőről. Ez a modell tartalmazza a releváns objektumokat (más járművek, gyalogosok, sávok, akadályok, stb.), azok tulajdonságait (pozíció, sebesség, mozgásirány, stb.), a saját jármű tulajdonságait (sebesség, gyorsulás, kormányszög, stb.) és a vezető jellemzőit (figyelem, éberség, stb.).
3.
4. **Döntéshozatal (Decision Making / Path Planning):** A környezeti modell alapján a rendszer megtervezi a jármű optimális viselkedését és útvonalát (pl. sávtartás, fékezés, kikerülés).
5. **Beavatkozás (Actuation):** A rendszer utasításokat küld a jármű aktuátorainak (fékrendszer, kormányzás, motorvezérlés), hogy végrehajtsák a megtervezett manővert.

### Az Érzékelési Réteg: Szenzortechnológiák (kb. 35 perc)

A precíz környezeti modell megalkotásához elengedhetetlen a környezet minél pontosabb érzékelése. Mivel **egyetlen szenzortípus sem képes önállóan az összes, vezetés közben fellépő hatás detektálására**, a rendszerek általában több, különböző elven működő szenzor kombinációját (szenzorfúzió) alkalmazzák.

#### Főbb szenzortípusok

*   **Kamera:** Vizuális információt szolgáltat, kiválóan alkalmas sávok, közlekedési táblák, gyalogosok és más járművek alakjának felismerésére. A modern rendszerek alapvető érzékelője.
*   **Radar:** Rádióhullámok segítségével méri a tárgyak távolságát és relatív sebességét. Előnye, hogy rossz látási viszonyok (köd, eső, sötétség) között is megbízhatóan működik.
*   **Lidar (Light Detection and Ranging):** Lézerimpulzusok segítségével készít egy rendkívül részletes, 3D pontfelhőt a környezetről. Várhatóan a jövőben a kamera és radar mellett az automatizált vezetés egyik alapvető érzékelőjévé válik.
*   **Ultrahang:** Hanghullámok segítségével érzékeli a közeli tárgyakat. Tipikusan parkolást segítő rendszerekben használják. A jármű teljes lefedettsége érdekében több érzékelőt használnak, melyek jellemzően az első és hátsó lökhárítóba vannak integrálva. A képen a Bosch 6. generációs ultrahang szenzora látható.