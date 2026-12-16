# Lumen V12 — UI/UX implementációs referencia

## Cél és források

A Lumen egy emberi jóváhagyással működő, agentes Jira Service Desk alkalmazás. Az agent segít a jegyek megválaszolásában és megfelelő megoldócsoporthoz irányításában.

A vizuális és interakciós referencia a `Lumen-Helpdesk-v12.html`. Az általános stílusokat a `DESIGN.md`, `COMPONENTS.md`, a design tokenek és a shadcn CSS határozzák meg. Ez a dokumentum a konkrét Lumen-oldalak célját és UX-döntéseit egészíti ki.

A meglévő React/shadcn alkalmazás komponenseit, routingját és API-integrációit használd. A prototípus adatai, időzítői, mintatokenjei és helyi állapotmodellje csak a felület bemutatására szolgálnak. A tényleges API-szerződés, jogosultságok és üzleti szabályok a céges alkalmazásból származnak.

## Közös alkalmazásváz

- Állandó keskeny, ikonos bal oldali navigáció minden oldalon. Beérkező jegyek, Előzmények, Tudásbázis; alul Beállítások, súgó és felhasználói avatar.
- Az aktív főmenü sötét témában sárga ikont és bal oldali sárga csíkot kap. Világos témában ezek sötét előtérszínűek. Az aktív listaelem semleges szürke hátterű.
- Kompakt tipográfia, finom elválasztók, kevés szín. A márkaszín `#FEE600`. Light, Dark és Classic Dark ugyanazt a komponensrendszert használja.
- A munkaterület és a másodlagos navigáció igazodjon a közös fejléchez. Keskeny képernyőn a részletek külön nézetként is használhatók.
- Az animációk a művelet vagy állapot változását jelezzék; a csökkentett mozgás beállítását is vedd figyelembe.

## 1. Jegykezelés (Beérkező jegyek és Előzmények)

A cél a gyors jegyáttekintés és az ember által ellenőrzött agentes feldolgozás.

### Elrendezés

- Bal oldalon a JQL alapján lekért, Helpdeskhez rendelt Jira-jegyek. A fejlécben darabszám és frissítés; alatta kereső és kompakt szűrő/rendező gomb.
- A listaelemekben típusikon, jegyszám, frissítési idő és summary szerepel. Az incidens ikon piros, a service request külön ikont kap. Bejelentő, prioritás, külön státuszjelvény és frissítési lábléc nem szükséges itt. Így gyorsan áttekinthető marad a lista.
- A részletpanel fejléce balra igazított jegyszám és Jira external-link ikon; jobb oldalt az elemzési műveletek. A jegyszám és a lista fejléce közös magassági rendszerhez igazodik.
- A summary alatt státusz, prioritás és típus, majd közvetlenül a description. A leírás külön címsora elhagyható. Mellékletek és hozzászólások jól elkülönített szekcióban, alul kézi kommentírás.
- Jobb oldalon a jegy adatai: reporter, assignee, assigned group, létrehozás és módosítás ideje. Státusz, prioritás és típus a summary alatt található. Használd a mellékelt ikonokat; a folyamatban lévő státusz kék, a lezárt (Done) állapot is rendelkezésre áll.
- Az Előzmények ugyanazt a lista–részlet elrendezést használja. A konkrét találati feltételeket a meglévő alkalmazás kezelje.

### Elemzés és jóváhagyás

1. **Elemzés.** A jobb felső gomb indítja. A teljes jegyrészlet-konténer körül animált sárga fény jelenik meg, a tartalom enyhén elmosódik. Középen az aktuális lépés és a folyamat látható, a backend SSE-eseményei alapján. Háttérbe helyezés és megszakítás támogatott, ha azt a backend lehetővé teszi. A többi jegy navigációja használható.
2. **Van tudásbázisbeli megoldás.** Az előtérben automatikusan megnyílik a választervezet, ha az adott jegy még aktív és nincs másik folyamatban lévő szerkesztés. Háttérben futó elemzés befejezését értesítés jelzi. Görgethető, nagyítható modal, szerkeszthető szöveg, forráscikk, beágyazott képek. Hosszú (akár 4000+ karakteres) válaszok esetén is jól használható. Így a tervezet nem tolja le a jobb oldali jegyadatokat.
3. **Nincs biztos válasz.** Megoldócsoport-választó modal nyílik meg, jellemzően legfeljebb három, növekvő bizonyosság szerint rendezett ajánlással, valamint kézi csoportmegadással. Csak tényleges backend-adatból jeleníts meg bizonyossági értéket.
4. **Bezárás.** Az el nem küldött tervezet vagy csoportválasztás jegyenként megmarad. Piszkozat/Csoportválasztás gombbal újranyitható, Új elemzés gombbal ismét futtatható. Sikertelen vagy megszakított újraelemzés esetén maradjon meg az előző használható eredmény.
5. **Közzététel / Továbbítás.** Emberi döntés és ellenőrzés után történik a valódi Jira-művelet. Csak sikeres API-válasz után jelenjen meg a sikeres állapot. Hiba esetén maradjon meg a szerkesztett válasz.

## 2. Tudásbázis

A cél, hogy átlátható legyen, mely Confluence-dokumentumok állnak az agent rendelkezésére, és éppen hogyan halad az új beolvasás.

- A felső forráspanel a Confluence-tér nevét/kulcsát, állapotát és utolsó sikeres beolvasását mutatja. Itt található a Teljes beolvasás gomb.
- Alatta a kereshető, rendezhető dokumentumtáblázat. Oszlopok: Dokumentum (cím és kategória), Mellékletek száma, Karakterek száma, Módosítva (Confluence), Beolvasva (utolsó sikeres import). A két dátum különböző jelentésű. A dokumentumra kattintva megnyitható a beolvasott szöveg és mellékletlista.
- Indításkor a backend worker végzi a scrape-elést és indexelést. A frontend **két másodpercenként pollinggal** kér állapotot. Az animált felső panel a Felmérés → Oldalak beolvasása → Indexelés lépéseket, aktuális oldalcímet, darabszámot és ismert százalékos haladást mutatja.
- A dokumentumlista futás közben is használható. Másik oldalra navigálva a worker tovább futhat; a menüikon jelzi az aktív folyamatot. A beolvasási napló a futások eredményét és idejét teszi áttekinthetővé.
- A prototípus szándéka szerint az előző sikeres index marad használható az új feldolgozás alatt. Sikeres befejezés után frissül a lista. A tényleges indexcsere és megszakítás a backend lehetőségeihez igazodjon; részleges vagy hibás futást ne jelölj sikeresnek.

## 3. Beállítások

Az összes konfiguráció egyetlen főmenüpontból elérhető.

Az állandó ikonsáv mellett másodlagos oldalsáv jelenik meg Beállítások fejléccel, keresővel, csoportcímek nélküli aloldallistával. Sorrend és alapértelmezés: **Profil**, Alkalmazás, Tudásbázis. A tartalmi oszlop középre rendezett, kb. 640 px széles; kompakt csoportok, finom elválasztók, balra címke és magyarázat, jobbra vezérlő.

| Aloldal | Mezők és működés |
| --- | --- |
| **Profil** | Téma (Világos / Sötét / Klasszikus sötét), kis színmintás választóval és azonnali váltással. Jira-token maszkolt állapota, hozzáadás, felülírás, törlés. A token kezeléséhez a meglévő biztonságos backend-folyamatot használd, a prototípus csak mintatokent kezel. |
| **Alkalmazás** | Alapértelmezett JQL; Jira-publikálás, előzményalapú jegybesorolás és nyers JQL naplózása kapcsolók. A publikálás kikapcsolása megakadályozza a Jira felé történő írási műveletet, a piszkozat megmarad. Besorolás kikapcsolásakor maradjon kézi csoportválasztás. |
| **Tudásbázis** | Confluence-tér kulcsa; oldalak kérésenként; mellékletek oldalanként; maximális szöveghossz karakterben; próbálkozások száma; várakozás próbálkozások között másodpercben; OCR engedélyezése; képek oldalanként; várakozás OCR-hívások között másodpercben. |

Az Alkalmazás és Tudásbázis módosításai aloldalanként menthetők vagy elvethetők. A mentetlen módosítások aloldalváltáskor megmaradnak, jelzéssel a navigációban. OCR kikapcsolásakor a két függő mező inaktív, de az értékük megmarad. A mentett beolvasási konfiguráció a következő worker-futástól érvényesüljön. A kereső közvetlenül a megfelelő beállításhoz vezessen.

## Átvételi ellenőrzés

Nyisd meg a V12 HTML-t, járd be az oldalakat és teszteld az interakciókat. A demóban az SD-2481 választervezetet, az SD-2480 csoportjavaslatot, az SD-2479 hosszú, képes tervezetet mutat. Próbáld ki a teljes beolvasást, az OCR mezők függőségét, a három témát és a fő navigációt is. Az új React UI-n ellenőrizd a loading, empty, error, disabled és success állapotokat, a billentyűzetes használatot, a hosszú tartalmakat és az eredeti API-működés megőrzését. A céges alkalmazás és a demó közötti szükséges eltéréseket dokumentáld.
