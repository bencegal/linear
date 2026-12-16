# Linear-paletta meglévő shadcn/ui projekthez

A csomag három színtémát ad a bemásolt, teljes OKLCH-színeket használó shadcn-változókhoz. A futáshoz elég a [linear-shadcn.css](linear-shadcn.css) tartalma. Céges alkalmazáshoz javasolt utána a [linear-contrast.css](linear-contrast.css) is. A második fájl a fő gombok színeit módosítja. A témaválasztót a projekt meglévő megoldásához kell illeszteni.

| Fájl | Mire szolgál? | Szükséges a futáshoz? |
|---|---|---|
| [linear-shadcn.css](linear-shadcn.css) | A három paletta, 25 meglévő és 15 további színváltozó témánként | Igen, a tartalma |
| [linear-contrast.css](linear-contrast.css) | Opcionális felülírás fehér gombfelirathoz | Csak ha használod |
| [INIT_PROMPT.md](INIT_PROMPT.md) | Beilleszthető feladatleírás a céges AI-kódoló eszköznek | Nem |
| [reference/DESIGN.md](reference/DESIGN.md) | Tipográfia, elrendezés, témák, méretek | Nem |
| [reference/COMPONENTS.md](reference/COMPONENTS.md) | Mért komponensváltozatok és állapotok | Nem |
| [reference/design-tokens.json](reference/design-tokens.json) | Eredeti színértékek és mérési adatok | Nem |
| README.md | Beépítés és megfeleltetés | Nem |

## 1. Átvitel a céges gépre

1. Csomagold ki a ZIP-et. A saját gépeden hozz létre egy üres privát repót a céges szabályok szerint engedélyezett Git-szolgáltatásban. A GitHub webes feltöltésénél csak a kicsomagolt `linear-shadcn` könyvtár **tartalmát** válaszd ki. A repo gyökerében legyen a két CSS és a két Markdown-fájl, a `reference` pedig maradjon almappa.
2. A céges gépen a projekt melletti külön könyvtárba klónozd a témát. Az alábbi példában cseréld a címet a tényleges repócímre.

```sh
git clone https://github.com/FELHASZNALO/REPO.git linear-shadcn
```

3. A céges projektben nézd meg a `git status` eredményét. Készíts külön munkágat a csapatod szokásai szerint, például `git switch -c design/linear-theme`. A már meglévő helyi módosításokat őrizd meg.
4. Kézi beépítéshez elég a két CSS-t megnyitni a külön könyvtárban. AI-os beépítéshez másold a csomag fájljait a céges projekt `docs/linear-shadcn/` mappájába, a klónozott repo rejtett `.git` könyvtára nélkül. Az indító prompt erre az útvonalra számít. A dokumentációt nem szükséges commitolni.
5. A céges forráskód, belső konfiguráció, hozzáférési adatok és a korábbi képernyőképek maradjanak ki az átviteli repóból. Ha a cég nem engedélyezi a személyes GitHub használatát, ugyanezek a fájlok belső Git-tárhelyről vagy engedélyezett fájlmegosztással is átvihetők.

## 2. Beépítés meglévő projektben

**Válassz egy utat.** AI használatakor másold be az [indító promptot](INIT_PROMPT.md) a céges projektben megnyitott, engedélyezett kódolóeszközbe. Kézi beépítéskor kövesd az alábbi lépéseket. Ugyanazt a CSS-t csak egyszer add hozzá.

1. Nézd meg a `components.json` fájlban a `tailwind.css` útvonalat és a `tailwind.cssVariables` értéket. Ellenőrizd a ténylegesen betöltött globális stíluslapot is. Gyakori hely az `app/globals.css`, a `src/app/globals.css` vagy a `src/index.css`. A fájlnév projektenként változhat.
2. Ellenőrizd, hogy a komponensek szemantikus osztályokat használnak-e, például `bg-background`, `text-foreground`, `bg-primary`. Tailwind v4-ben keresd az `@theme inline` blokkon belül a `--color-primary: var(--primary)` típusú hozzárendeléseket. Ha ismeretlen a verzió, nézd meg a csomagfüggőségeket. Régi `hsl(var(--primary))` környezetben a teljes `oklch(...)` kifejezés nem használható változtatás nélkül. Ilyenkor előbb a színváltozók bekötését kell áttekinteni. A `cssVariables` utólagos bekapcsolása önmagában nem alakítja át a meglévő komponenseket.
3. **A legegyszerűbb próba** a globális CSS végére, a meglévő szabályok után, minden blokkon kívül másolni a `linear-shadcn.css` tartalmát, majd alá a `linear-contrast.css` tartalmát. A meglévő importokat, Tailwind-direktívákat, tipográfiát, többi változót és alapszabályokat hagyd meg. Így a próba egyetlen fájlban visszavonható. A régi `:root` és `.dark` blokkokat egyben törölni nem szabad, mert olyan értékeket is tartalmaznak, amelyeket a csomag nem ad meg.
4. Ha külön fájlokat szeretnél, a projekt belépési pontján töltsd be a stíluslapokat a globális CSS után, először a palettát, majd az opcionális korrekciót. Ezt csak akkor használd, ha a keretrendszer megtartja a sorrendet. A CSS `@import` szabály a fájl elejére való. A végére írt import érvénytelen lehet, a fájl elején importált palettát pedig a későbbi szabályok felülírhatják.
5. Indítsd el a projektet a saját dokumentált parancsával. A böngésző fejlesztői eszközeiben ellenőrizd a gyökérelem számított változóit, majd egy tényleges gomb, menü és mező kiszámított színeit. A változók megjelenése még nem igazolja, hogy a komponens használja őket.

A beépítés nem igényel új shadcn-inicializálást vagy komponensek újragenerálását. A beállítás a meglévő `--radius`, `--destructive` és `--chart-1`…`--chart-5` értékeket érintetlenül hagyja.

## 3. Témaválasztás

A mintában a teljes dokumentumot az `html` elem vezérli. A táblázat csak a témához tartozó attribútumokat mutatja. Más osztályokat és attribútumokat őrizz meg.

| Téma | Elvárt állapot az html elemen | Ellenőrző érték, --background |
|---|---|---|
| Light | Nincs `dark` osztály és nincs `data-linear-theme` | `oklch(0.982332 0.0013209 282.7336881)` |
| Dark | `class="dark"`, nincs `data-linear-theme` | `oklch(0.1828907 0.0013319 271.266606)` |
| Classic Dark | `class="dark" data-linear-theme="classic-dark"` | `oklch(0.243716 0.005873 271.1705171)` |

A harmadik témához mindkét jelölés ugyanarra az elemre kerüljön. A `.dark` osztály fenntartja az osztályalapú Tailwind `dark:` szabályokat. A plusz attribútum kiválasztja a Classic Dark palettát. A CSS önmagában nem ad új menüpontot. Gyors próbához a böngésző Elements paneljén ideiglenesen add hozzá a két jelölést.

Ha a projekt más attribútumot használ vagy a rendszerbeállítást követi, illeszd a szelektorokat a meglévő témakezelőhöz. Tailwind v4-ben már meglévő osztályalapú szabály lehet például `@custom-variant dark (&:where(.dark, .dark *));`. Kerüld a második, párhuzamos témakezelőt. Mindkét sötét módban legyen aktív a projekt sötét variánsa. Classic Dark elhagyásakor töröld az extra attribútumot. Ellenőrizd az újratöltést, a rendszerbeállítást és a dokumentum törzsébe renderelt menüket is.

## 4. Kontraszt és komponensek

A következő arányok a paletta fedőszíneiből számított közelítések. A háttér és az előtér tényleges rétegeit, az áttetszőséget és a projekt saját szabályait ellenőrizni kell.

| Téma | Szöveg / háttér | Halvány szöveg / háttér | Oldalsáv | Fő gomb | Fő gomb hover |
|---|---|---|---|---|---|
| Light | 16.36 | 6.33 | 6.10 | 3.94 | 4.88 |
| Dark | 18.71 | 6.27 | 6.40 | 4.70 | 4.00 |
| Classic Dark | 16.29 | 6.04 | 6.22 | 4.70 | 3.93 |

Az opcionális korrekció két mért árnyalat szerepét módosítja. Light módban a mért világos téma hover színe kerül alapállapotba, a sötét téma alapszíne pedig hoverre. A sötét témákban a sorrend fordított. Fehér felirattal a számított kontraszt így 4,70:1 vagy 4,88:1 a két fedőszínen. Ez a saját megfeleltetésem. A mért eredeti színpárokat a mellékelt JSON őrzi.

**Fontos a gomboknál.** A `hover:bg-primary/90` a színt áttetszővé teszi. A mért vagy korrigált hover árnyalathoz a kitöltött elsődleges gomb megfelelő variánsában például `hover:bg-[var(--linear-primary-hover)]` használható a korábbi hover-háttér helyén. Ellenőrizd, hogy más osztály nem írja felül. A többi gombváltozat hover szabályát hagyd meg. Az új változók csak akkor hatnak, ha hivatkozik rájuk egy stílus.

A paletta magában nem változtatja meg a betűtípust, a sormagasságot, az oldalsáv szélességét, az ikonméretet, az árnyékokat vagy a lekerekítést. Az alkalmazás megjelenésének finomhangolásához külön munkafázisban használd a referenciafájlokat. A Linearban mért 13 px-es listasor-szöveg, 44 px-es sormagasság és 28 px-es eszköztárgomb jó összehasonlítási alap. A saját alkalmazás célja és felhasználói igényei alapján dönts a méretekről.

## 5. Ellenőrzés és visszavonás

- Nézd meg mindhárom témában a gombokat, az űrlapokat, a fókuszjelzést, a kijelölt sorokat, az oldalsávot és a felugró menüket. Külön ellenőrizd a letiltott és hover állapotokat.
- Ha egy elem változatlan, vizsgáld meg a beégetett színosztályokat, például a `bg-white`, `text-zinc-900` és `dark:bg-black` szabályokat, az inline stílusokat és a későbbi felülírásokat.
- Futtasd a projekt saját ellenőrzéseit és nézd át a `git diff` eredményét. A normál méretű aktív gombszövegnél cél a legalább 4,5:1 kontraszt. A mellékelt számítás nem helyettesít egy teljes akadálymentességi vizsgálatot.
- Visszavonáshoz távolítsd el a hozzáadott két blokkot vagy importot, és vond vissza a külön témaválasztó-módosítást, ha készült. Más helyi változtatásokat ne törölj.

## 6. Megfeleltetés és eredet

A bal oldali nevek shadcn- vagy saját CSS-változók. A jobb oldali útvonal a `reference/design-tokens.json` fájl `themes.<azonosító>.color` ága alatt értendő. A párosítás tervezési döntés. Például a kártya a csoportfelület színét, az oldalsáv szövege az inaktív navigációs ikon színét kapta. A `--input` a keret szerepét tölti be. A `--accent` egy visszafogott hover-felület.

Az átalakítás CIE LCH → Lab → XYZ D50 → Bradford D65 → OKLab → OKLCH útvonalat használ. A HEX és RGB bemeneteket sRGB-ként kezeli. A CSS-ben ábrázolható 1-es OKLCH világosságot átlépő, közel fehér előtér, illetve a Light tab és ikongomb fehérre lett normalizálva. Az eredeti színek változatlanul elérhetők a referenciafájlban.

| CSS-változó | Mért vagy deklarált forrásszerep |
|---|---|
| `--background` | `surface.main` |
| `--foreground` | `text.primary` |
| `--card` | `surface.group` |
| `--card-foreground` | `text.primary` |
| `--popover` | `surface.menu` |
| `--popover-foreground` | `text.menu` |
| `--primary` | `action.primary` |
| `--primary-foreground` | `action.onPrimary` |
| `--secondary` | `surface.secondary` |
| `--secondary-foreground` | `text.secondary` |
| `--muted` | `surface.group` |
| `--muted-foreground` | `text.muted` |
| `--accent` | `selection.rowHover` |
| `--accent-foreground` | `text.primary` |
| `--border` | `border.frame` |
| `--input` | `border.tertiary` |
| `--ring` | `action.focusRingDeclared` |
| `--sidebar` | `surface.sidebar` |
| `--sidebar-foreground` | `text.navIconInactive` |
| `--sidebar-primary` | `action.primary` |
| `--sidebar-primary-foreground` | `action.onPrimary` |
| `--sidebar-accent` | `selection.navigation` |
| `--sidebar-accent-foreground` | `text.primary` |
| `--sidebar-border` | `border.frame` |
| `--sidebar-ring` | `action.focusRingDeclared` |
| `--linear-primary-hover` | `action.primaryHover` |
| `--linear-row-selected` | `selection.rowChecked` |
| `--linear-tab` | `selection.tabRest` |
| `--linear-tab-selected` | `selection.tab` |
| `--linear-text-secondary` | `text.secondary` |
| `--linear-menu-border` | `border.menu` |
| `--linear-icon-button` | `action.iconButton` |
| `--linear-switch-on` | `action.switchOn` |
| `--linear-switch-off` | `action.switchOff` |
| `--linear-status-backlog` | `issueStatus.backlog` |
| `--linear-status-todo` | `issueStatus.todo` |
| `--linear-status-in-progress` | `issueStatus.inProgress` |
| `--linear-status-done` | `issueStatus.done` |
| `--linear-status-canceled` | `issueStatus.canceled` |
| `--linear-status-duplicate` | `issueStatus.duplicate` |

### Technikai források

[shadcn/ui témázás](https://ui.shadcn.com/docs/theming) · [shadcn/ui és Tailwind v4](https://ui.shadcn.com/docs/tailwind-v4) · [Tailwind sötét mód](https://tailwindcss.com/docs/dark-mode) · [W3C CSS Color 4](https://www.w3.org/TR/css-color-4/) · [W3C kontraszt](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html)
