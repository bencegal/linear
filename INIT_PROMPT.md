# Indító prompt a céges kódolóeszközhöz

Másold be az első szövegblokkot a céges projektben. A csomag helyét igazítsd a tényleges útvonalhoz. A második blokk opcionális, a paletta ellenőrzése után használható.

## 1. Paletta beépítése és ellenőrzése

```text
A megnyitott céges alkalmazás meglévő shadcn/ui témáját szeretném frissíteni. A témacsomag a docs/linear-shadcn/ mappában van. Olvasd el a README.md, linear-shadcn.css és linear-contrast.css fájlokat. A reference/ mappa mérési háttéranyag. Az alkalmazás jelenlegi működését és a projekt helyi szabályait őrizd meg.

Először nézd meg a git státuszt, a csomagkezelőt, a package.json-t, a components.json-t, a Tailwind verzióját, az alkalmazás által ténylegesen betöltött globális CSS-t, a színek bekötését, a témakezelőt és egy meglévő Button komponens variánsait. Azonosítsd a felhasználó már meglévő módosításait, azokat ne írd felül. Ne olvass be titkokat, ne küldj projektadatot külső szolgáltatásnak. Ne telepíts új csomagot, ne futtass shadcn init parancsot, ne generáld újra a komponenseket, ne commitolj és ne pusholj.

Ha a projekt teljes CSS-színértékeket használ szemantikus változókkal, építsd be a palettát és utána az opcionális kontrasztkorrekciót. A projekt szerkezetéhez illő legkisebb, könnyen visszavonható változtatást válaszd. A futó alkalmazás ne függjön a docs könyvtártól. Tartsd meg a saját tokeneket, az importokat, a Tailwind-direktívákat, a meglévő radius, destructive és chart értékeket. Kerüld a duplikált importot. Ha a projekt régi hsl(var(...)) formátumot használ vagy nincs szemantikus színkezelése, előbb mutasd meg a szükséges migrációt és annak hatókörét. Ne végezz teljes keretrendszer-frissítést.

A meglévő világos, sötét és rendszerbeállítás mód működjön tovább. Az osztályalapú változatban a Classic Dark ugyanazon a gyökérelemen a dark osztályt és a data-linear-theme="classic-dark" attribútumot használja. Más témakezelésnél illeszd a CSS-szelektorokat a projekthez. Most elég, ha a harmadik paletta a böngésző fejlesztői eszközeiben kipróbálható. Ne építs új témaválasztót.

Ellenőrizd a kitöltött elsődleges gomb hover szabályát. Ha áttetsző bg-primary/90 vagy hasonló érték van bekötve, csak ennél a variánsnál használd a --linear-primary-hover fedőszínt a projektben támogatott szintaxissal. A többi variáns és az üzleti logika maradjon változatlan. Ne alakítsd át a layoutot, méreteket, tipográfiát, route-okat vagy adatkezelést.

Futtasd a projektben elérhető releváns ellenőrzéseket. Ha van helyi előnézet, ellenőrizd mindhárom témát, a fókuszt, a kiválasztást, a menüket és a fehér feliratú elsődleges gomb normál és hover kontrasztját. A komponens valódi számított színeit vizsgáld. Amit nem tudtál tesztelni, azt jelöld. A végén add meg a módosított fájlokat, a teszteredményeket, a kipróbálás és a visszavonás lépéseit. Külön sorold fel a változókat megkerülő, fix színeket használó komponenseket.
```

## 2. A harmadik téma választhatóvá tétele

```text
A kipróbált három színpalettából a Classic Dark opciót is tedd választhatóvá a meglévő témakezelőben. Őrizd meg a Light, Dark és a már támogatott System működését. Használd a meglévő tárolási és inicializálási megoldást. Ne vezess be párhuzamos providert. Ha nincs témaválasztó vagy a beállítás szerveroldali sémamódosítást igényel, előbb írd le a javasolt beavatkozást.

A Classic Dark a sötét Tailwind-variánsokat is aktiválja. Más témára váltáskor távolítsd el a Classic Dark jelölést. Teszteld a váltásokat mindkét irányban, az újratöltést, a rendszerbeállítást, a felugró menüket és SSR esetén a kezdeti renderelést. Ne módosíts üzleti logikát vagy más megjelenési beállítást. Számolj be a fájlokról, az elvégzett tesztekről és az esetleges hiányokról.
```
