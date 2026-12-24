<img src="icon.png" width="96" alt="">

# Game-dev-team: Claude Code csapat játékfejlesztéshez

[English](README.md)

[Claude Code](https://claude.com/claude-code) ügynökökből álló csapat, amely veled együtt fejleszti a játékodat, Windowson, Unreal Engine-ben, Unityben, Godotban vagy bármilyen más motorral. Te a saját szavaiddal leírod, mit szeretnél; a csapatvezető felosztja a munkát az egyszerre dolgozó fejlesztők között, és a kész részeket összerakja a játékodban.

A kezdéshez nem kell programozni tudnod, és GitHub-fiók sem kell: egy varázsló mindent beállít, egyszerre egy kérdéssel.

**[Game-dev-team.exe letöltése](https://github.com/KallosLaszlo/game-dev-team/releases/latest/download/Game-dev-team.exe)** · [összes verzió](https://github.com/KallosLaszlo/game-dev-team/releases)

![A kezdőlap: új játék, csapat egy meglévő játékhoz, vagy egy projekt megnyitása](images/hu/start.png)

**Ezen az oldalon:** [Mi kell hozzá](#mi-kell-hozzá) · [Első indítás](#első-indítás-lépésről-lépésre) · [Beszélgetés a csapattal](#beszélgetés-a-csapattal) · [Mindennapi használat](#mindennapi-használat-a-projekt-lapja) · [A kódod térképe](#a-kódod-térképe) · [Visszaállás](#valami-elromlott-állj-vissza) · [A csapat](#a-csapat) · [Haladóknak](#haladóknak) · [Kérdések](#kérdések)

## Mi kell hozzá

- Windows 10 vagy 11
- saját **fizetős Claude előfizetés** (Pro, Max vagy Ultra; az ingyenessel nem működik). Egyszerre több ügynök dolgozik, ezért a keret gyorsabban fogy, mint csevegéskor.
- szabad lemezhely: minden fejlesztő a projekt egy másolatán dolgozik
- egy játékmotor. Ha még nincs, a csapatvezető segít választani, és megmondja, honnan töltsd le.

Minden mást (Git, Claude Code és néhány kisebb program) a varázsló telepít.

## Első indítás, lépésről lépésre

### 1. Töltsd le és nyisd meg az exét

Első alkalommal a Windows egy kék figyelmeztető ablakot mutat. Kattints a **További információ**, majd a **Futtatás mindenképpen** gombra. [Miért figyelmeztet?](#miért-figyelmeztet-a-windows)

### 2. Mondd meg, mit szeretnél

- **Új játékot kezdek:** beírsz egy nevet, és a program készít neki egy mappát.
- **Van már játékom, csapatot kérek hozzá:** kiválasztod azt a mappát, amelyet a játékmotor megnyit.
- **Meglévő projektem csapatát nyitom meg:** későbbre, amikor már be van állítva a csapat.

### 3. Válassz játékmotort

![A játékmotor kiválasztása](images/hu/engine.png)

Meglévő játéknál a program magától felismeri a motort. Ha még nem döntöttél, válaszd a „Még nem tudom” lehetőséget: a csapatvezető megkérdezi, milyen játékot szeretnél, és segít dönteni.

### 4. Válassz modellt

![A modell kiválasztása: mindegyik mellett ott van, mennyit fogyaszt a Sonnethez képest](images/hu/model.png)

A program megkérdezi, milyen Claude előfizetésed van, aztán azt, hogy melyik modellel dolgozzon a csapat. Az okosabb modell gyorsabban fogyasztja a keretedet:

| Modell | Fogyasztás a Sonnethez képest | Mire jó |
|---|---|---|
| **Sonnet** | 1× | A legtöbb feladathoz elég |
| **Opus** | 2× | Nehéz hibák, nagy átalakítások |
| **Fable** | 4× | A legnehezebb feladatok. Pro előfizetésnél külön kell fizetni érte, Max és Ultra előfizetésnél a heti keret legfeljebb feléig használható |

Az arányok az Anthropic árlistájából valók (2026. december), a program mindig a friss listát olvassa. A kódkereső és a webkereső mindig Haiku marad: a kereséshez az is elég, és sokkal kevesebbet fogyaszt.

**Ha Sonnetet választasz, a csapatvezetőt akkor is érdemes Opusra tenni.** Ő érti meg, mit szeretnél, ő bontja feladatokra, és ő ellenőrzi a kész munkát. Ha ő téved, a többiek is rossz irányba dolgoznak. Az oldalon egyetlen pipa, és csak az ő fogyasztása nő.

### 5. Válaszd ki a csapat méretét

![A csapat méretének kiválasztása](images/hu/size.png)

A program az előfizetésedhez ajánl egy méretet. A kis csapat ugyanazt tudja, mint a nagy, csak kevesebb dolgon dolgozik egyszerre. Bármikor módosíthatod.

### 6. Mondd meg, mi kell még

![Kiegészítők: kezdő mód, rövid válaszok, Remote Control, kódtérkép, történet, online rész, dokumentáció, 3D modellek, hangok, asztali ikon](images/hu/extras.png)

Ha most ismerkedsz ezzel, hagyd bepipálva a **Kezdő vagyok** sort: a csapatvezető így szakszavak nélkül beszél, egyszerre egy dolgot kérdez, és elmondja, hogyan próbálhatod ki, ami elkészült.

- **Rövid, tömör válaszok a csapatvezetőtől:** a lényeget mondja, hosszú magyarázat nélkül.
- **A kód térképe:** a csapat gyorsabban eligazodik a játékodban, te pedig csillagrendszerként nézheted a kódot, lásd [lent](#a-kódod-térképe).

Külön pipával a csapatvezetőt a Claude appból is eléred, lásd [lent](#a-claude-appból-is). A Blendert a program telepíti és köti össze a csapattal, lásd [lent](#blender-a-program-telepíti-és-összeköti). Ha azt szeretnéd, hogy a szereplőid megszólaljanak, pipáld be a **Beszéd és hangeffektek (ElevenLabs)** sort: a következő lap végigvezet rajta, lásd [lent](#beszéd-és-hangeffektek-elevenlabs).

### 7. Telepítés és indítás

![Az utolsó oldal az indítás előtt: mit telepít, és mi fog történni](images/hu/summary.png)

Ez az oldal pontosan leírja, mi fog történni. A telepítés néhány perc. Ha még nem vagy bejelentkezve a Claude-ba, megnyílik hozzá egy ablak.

## Beszélgetés a csapattal

![Most mit csináljak: hova írj, és kimásolható mondatok](images/hu/now.png)

A csapat egy Herdr nevű program ablakában dolgozik. **A bal felső részbe írj**, ott van a csapatvezető. A többi részben a többiek munkáját látod, nekik nem kell írnod.

Úgy írj, mintha egy embernek írnál. Néhány első mondat:

- „Csináljunk egy egyszerű platformjátékot: egy figura fut, ugrik, és érméket gyűjt.”
- „Szeretnék egy játékot, de még nem tudom, milyet. Kérdezz, és adj három ötletet!”
- „Nézd át a játékomat, és mondd el röviden, mi van benne kész, és mi hiányzik.”

A jó kérés kicsi, és azt írja le, mit szeretnél látni: „az ellenfél álljon meg, ha falhoz ér” jobban működik, mint „legyenek jobbak az ellenfelek”.

### A Claude appból is

Ha bekapcsolod a Remote Controlt (a varázslóban vagy a részletes beállításokban), a csapatvezetővel a Claude appban is beszélhetsz, a gépeden és a telefonodon, nem csak a Herdr ablakában. Nyisd meg az app Code részét, vagy böngészőben a [claude.ai/code](https://claude.ai/code) oldalt, és a listában válaszd a játékod nevét, amely `-lead` végződésű. A pontos nevet a program is kiírja.

Claude előfizetés kell hozzá, API-kulccsal nem működik. A csapat a te gépeden dolgozik, ezért annak bekapcsolva kell maradnia.

### Hívd fel a csapatodat

A Claude asztali appban élőszóban is beszélgethetsz a csapattal:

1. Indítsd el a csapatot, ahogy szoktad.
2. A Claude asztali app **Code** részében nyiss egy új beszélgetést **a játékod mappájában**.
3. Indíts benne hívást, és mondd el, mit szeretnél. Például: „Hogy áll a csapat?” vagy „Mondd meg a csapatvezetőnek, hogy legyen dupla ugrás is.”

Ez a beszélgetés átadja a kérésedet a csapatvezetőnek, és elmondja a válaszát. A feladatokat továbbra is a csapatvezető osztja ki, így nem akad össze semmi. Amit nem lehet visszacsinálni, azt a csapatvezető a saját ablakában kéri tőled jóváhagyásra. Az első alkalommal a Claude megkérdezi, használhatja-e a `game-team` skillt: engedélyezd. Írásban ugyanígy működik.

A hívás a Claude app saját funkciója, még próbaváltozat, ezért nem biztos, hogy nálad már elérhető. Meglévő projektnél előbb nyomd meg a **Csapat frissítése** gombot.

## Mindennapi használat: a projekt lapja

![Egy projekt lapja: indítás és leállítás, ki min dolgozik, hol tart a Claude-keret, mi indul a csapattal, jobb oldalt pedig a kód élő térképe](images/hu/project.png)

Nyisd meg az exét, válaszd a „Meglévő projektem csapatát nyitom meg” lehetőséget, aztán a játékodat. Itt:

- **elindíthatod és leállíthatod** a csapatot. A munka megmarad, legközelebb onnan folytatjátok.
- látod, **ki min dolgozik**
- látod, **melyik csapattag mennyit fogyasztott**, és hol tart a Claude-kereted, lásd [lent](#mennyit-fogyasztott-a-csapat)
- bepipálhatod, **mi induljon a csapattal együtt**: a játékmotor, a Blender vagy bármi más
- jobb oldalt nézheted **a kód térképét**, miközben a csapat dolgozik, lásd [lent](#a-kódod-térképe)
- **mentést** készíthetsz a játékról, vagy **visszaállhatsz** egy korábbi állapotra
- **összekötheted a Blendert** a csapattal
- **hangokat adhatsz** a csapathoz, lásd [lent](#beszéd-és-hangeffektek-elevenlabs)
- megnyithatod a **részletes beállításokat**
- **hibajelentést** készíthetsz, ha segítség kell

Az asztali ikon közvetlenül a csapatot indítja.

## Mennyit fogyasztott a csapat?

A projekt lapján a **Fogyasztás** résznél látod:

- **5 órás keret** és **heti keret:** mennyit használtál el a Claude-előfizetésedből, és mikor újul meg. Ebbe minden Claude-használatod beleszámít, nem csak a csapaté. Napi keret a Claude-nál nincs.
- **A csapattagok részesedése** a csapat mai fogyasztásából: látod, ki használja a legtöbbet.
- **Memória:** mennyit tart éppen fejben egy csapattag. Új feladatnál kiürül.

A számok a csapat első válasza után jelennek meg. A keretet a Claude csak előfizetésnél adja meg, API kulcsnál nem.

## A kódod térképe

A projekt lapjának jobb oldala csillagrendszerként mutatja a játékodat. Minden csillag egy fájl, egy osztály vagy egy függvény, a vonalak pedig azt mutatják, mi mihez tartozik. Ha a csapat módosít valamit, a kép kicsivel később magától újrarajzolódik. Egérrel forgathatod és nagyíthatod. Ha egy csillagra kattintasz, csak az a része látszik a kódnak; a **Vissza a teljes térképre** gomb (vagy az Esc billentyű) visszavisz.

A térkép a kész, összefésült kódot mutatja. Amin egy fejlesztő éppen dolgozik, az összefésülés után kerül rá. A térkép fölött látod, mikor változott utoljára a kész kód, és kinek a munkája nincs még rajta.

Nem csak nézni való: a csapatvezető és a csapattagok ugyanezt a térképet kérdezik meg, mielőtt keresni kezdenek. Megmondja nekik, hol van egy függvény, és mi hívja, így kevesebb fájlt olvasnak el, és látják, mi mást érint egy módosítás.

Neked nincs vele teendőd. Meglévő játéknál a program magától feltérképezi a kódot, amikor legközelebb mentesz vagy elindítod a csapatot. Első alkalommal ehhez letölt még egy programot (kb. 47 MB). Nagy projektnél ez néhány perc is lehet, a csapat közben már dolgozhat.

Ha nem kéred, vedd ki a pipát **A kód térképe** sorból a részletes beállításokban.

## Valami elromlott? Állj vissza

A program a csapat minden indításakor elmenti a játékod állapotát, és akkor is, amikor megnyomod a **Mentés most** gombot. Ha valami félresikerült:

1. Zárd be a játékmotort.
2. Válassz egy mentést a listából, például a tegnap estit.
3. Nyomd meg a **Visszaállás a kijelölt mentésre** gombot.

A mostani állapotot a program előbb elmenti, így ezt is vissza tudod csinálni. Minden mentés a gépeden marad. Amit a játékmotor magától újra elkészít (gyorsítótárak, buildek), az nincs benne.

## A csapat

| Csapattag | Feladata | Kicsi | Közepes | Teljes |
|---|---|:-:|:-:|:-:|
| Csapatvezető | veled beszél, tervez, kiosztja és ellenőrzi a munkát | ✓ | ✓ | ✓ |
| Fejlesztők | játékmenet, AI, UI, eszközök; egyszerre dolgoznak | 1 | 2 | 2 |
| Összefésülő | összerakja a kész részeket, javítja az ütközéseket | | ✓ | ✓ |
| Tesztelő, játéktervező | a háttérben dolgoznak, amikor a csapatvezetőnek kellenek | | ✓ | ✓ |
| Történetíró | világ, küldetések, párbeszédek | | | ✓ |
| Backend | szerver oldal, hálózat, adatbázis | | | ✓ |
| Dokumentáló | leírja, hogyan működik a játék | | | ✓ |
| Tripo | új 3D modelleket generál a Tripo Studio fiókoddal | külön | külön | külön |
| Blender | 3D modelleket szerkeszt a Blenderben | külön | külön | külön |
| Hangmérnök | beszéd a párbeszédekhez és hangeffektek az ElevenLabs-fiókoddal | külön | külön | külön |

A kis csapatban a csapatvezető rakja össze a kész részeket. Két segéd mindig van, ők gyorsan keresnek a kódban és a weben.

### A csapat módosítása

![Részletes beállítások: csapattagok, modellek, fejlesztők száma](images/hu/settings.png)

A **részletes beállításokban** kipipálod, kire van szükséged, és kiválasztod a modelleket meg a fejlesztők számát. Az „+ Új csapattag...” gombbal sajátot is kitalálhatsz, például egy story line felelőst: megadod a nevét és egy-két mondatban a feladatát, a részletes leírást pedig megírja a Claude Code.

A „legújabb” mindig a család legújabb modellje: ha kijön egy új, nyisd meg újra a részletes beállításokat, és ments.

**Minden új feladat tiszta lappal indul.** Mielőtt egy csapattag olyan feladatot kap, amelynek nincs köze az előzőhöz, a program kiüríti a beszélgetését, így a régi munka nem zavarja meg, és a keretedet sem fogyasztja. Ha a csapatvezető ugyanahhoz a munkához küldi vissza, megmarad, amit tud.

**Akkor is módosíthatsz, amikor a csapat fut.** A „Mentés és indítás” gomb után csak azok a csapattagok indulnak újra, akiket a változás érint. Aki épp dolgozik, befejezi a feladatát, és a következőnél vált át. A csapatvezető akkor vált át, amikor senkinek nincs feladata, és a beszélgetésed megmarad. Ha rá várni kell, a projekt lapján egy üzenet és egy gomb jelzi.

### 3D modellek

- **Tripo:** megnyílik egy ablak, ahol bejelentkezel a Tripo Studióba; API kulcs nem kell. A modellek generálása a Tripo kreditjeidet fogyasztja.
- **Blender:** ingyenes program, amelyben a Blender csapattag a modelleket szerkeszti. Nem kell ismerned és beállítanod, lásd lent.

### Blender: a program telepíti és összeköti

Pipáld be a varázslóban a **3D modellek szerkesztése (Blender)** sort. Ha már van csapatod, nyisd meg a projekt lapját, és nyomd meg a **Blender összekötése** gombot.

![A projekt lapja: a Blender rész megmutatja, hogy él-e a kapcsolat](images/hu/blender.png)

A program ezeket csinálja meg helyetted, és kihagyja, ami már kész:

1. Telepíti a Blendert, ha még nincs a gépeden (néhány száz MB; a Windows engedélyt kérhet, ott válaszd az Igent). Legalább 5.1-es Blender kell.
2. Telepíti a Blender Lab hivatalos **MCP** kiegészítőjét. Ezen át dolgozik a csapattag a Blenderben.
3. Bekapcsolja a Blenderben az internetelérést (**Allow Online Access**). Enélkül a kiegészítő nem működik, és a Blender ezt nem is jelzi.
4. Megnyitja a Blendert, és megnézi, hogy él-e a kapcsolat.

Ha a Blender nyitva van, előbb mentsd el benne a munkádat, és zárd be. Később a csapattag magától megnyitja a Blendert, amikor dolga van vele. Hagyd nyitva, amíg dolgozik.

<details>
<summary><b>Kézzel szeretném beállítani, vagy a gomb nem segített</b></summary>

1. Töltsd le a Blendert innen: https://www.blender.org/download/ , és telepítsd az alapbeállításokkal.
2. Nyisd meg, és válaszd az **Edit → Preferences** menüt.
3. A **System** lap **Network** részében pipáld be az **Allow Online Access** sort.
4. A **Get Extensions** lapon, jobbra fent: **Repositories → + → Add Remote Repository**. A címhez ezt írd: `https://lab.blender.org/`, majd **Create**.
5. Keress rá erre: `MCP` (a készítője a Blender Lab), és nyomd meg az **Install** gombot.
6. Indítsd újra a Blendert, aztán a projekt lapján nyomd meg a **Blender összekötése** gombot. Ha minden rendben, ezt írja: „Összekötve: a Blender nyitva van, és válaszol”.

Fájlt nem kell szerkesztened.

</details>

### Beszéd és hangeffektek: ElevenLabs

A hangmérnök a játékod párbeszédeiből beszédet készít, és hangeffekteket is csinál. Az [ElevenLabs](https://elevenlabs.io) nevű külön szolgáltatással dolgozik. Nem kell ismerned: a varázsló egyik lapja végigvezet rajta.

![A varázsló ElevenLabs-lapja: van-e fiókod, melyik csomaggal kezdesz, hogyan működik az összekötés](images/hu/voice.png)

1. **Fiók:** ha még nincs, egy gomb megnyitja az ElevenLabs regisztrációs oldalát.
2. **Csomag:** a lap leírja, melyik mire elég. Van ingyenes is, kezdésnek jó, de az így készült hanggal nem kereshetsz pénzt. Előfizetni csak az ElevenLabs oldalán tudsz.
3. **Összekötés:** megnyílik a böngésződ, bejelentkezel, és az **Authorize** gombra kattintasz. Kulcsot nem kell másolnod, a jelszavadat és a kártyaszámodat a program soha nem látja.

**Már van csapatod?** Nyisd meg a projekt lapját, és nyomd meg a **Hangok hozzáadása a csapathoz** gombot. A futó csapatot nem kell hozzá leállítanod.

Ezután írd meg a csapatvezetőnek, ki szólaljon meg, például: „Adj hangot az öreg bányásznak!”

- Szereplőnként két-három mintát kapsz, és te választasz. A mintákat és a kész mondatokat a projekt lapján a **Hangok meghallgatása** gombbal hallgathatod meg.
- Csak az új és a megváltozott mondatokat veszi fel, a készek nem kerülnek újra pénzbe.
- Nagyobb adag előtt (2000 karakter fölött) a csapat megmondja, mennyi kell hozzá, és megvárja, hogy rábólints.
- Valódi embereket és más művek szereplőit nem utánozza.

Ez a rész új. Ha a te fiókoddal vagy csomagoddal nem működik, [írj egy issue-t](https://github.com/KallosLaszlo/game-dev-team/issues/new).

## Haladóknak

Minden fejlesztő a saját git branchén, saját worktree-ben dolgozik; a kész brancheket az összefésülő (vagy a csapatvezető) olvasztja be a tiédbe. A GitHubra semmi nem kerül fel, hacsak be nem kapcsolod. Minden beállítás a projekted `.claude/team/team.conf` fájljában van.

PowerShellben, a projekt mappájában:

| Parancs | Mit csinál |
|---|---|
| `.\team.cmd up` | elindítja a csapatot, vagy pótolja, aki hiányzik |
| `.\team.cmd down` | leállítja a csapatot; a branchek és a kész munka megmarad |
| `.\team.cmd status` | ki min dolgozik |
| `.\team.cmd wt` | a branchek állapota |
| `.\team.cmd add` | még egy fejlesztő |
| `.\team.cmd restart blender` | egy csapattag újraindítása (a nyitott feladatát eldobja) |
| `.\team.cmd save "a nagy változás előtt"` | elmenti a projekt állapotát |
| `.\team.cmd saves` / `.\team.cmd restore <azonosító>` | kilistázza a mentéseket / visszaáll az egyikre (leállított csapatnál) |

A mentések git commitok a `refs/team-save/` alatt, a branchekben nem látszanak. A visszaállás új commitot készít, így az előzményekből semmi nem vész el.

## Kérdések

### Miért figyelmeztet a Windows?

Mert az exe nincs digitálisan aláírva. A Windows által ismert aláíráshoz fizetős tanúsítvány kell, ez pedig egy ingyenes program. A figyelmeztetés nem azt jelenti, hogy bármit talált a fájlban.

Ellenőrizheted, hogy az eredeti fájl van-e nálad: a [kiadások oldalán](https://github.com/KallosLaszlo/game-dev-team/releases) minden fájl mellett ott van az SHA-256 ellenőrző összege. PowerShellben, a letöltött fájl mappájában:

```powershell
Get-FileHash .\Game-dev-team.exe
```

A két értéknek egyeznie kell. Csak erről az oldalról töltsd le az exét. Amikor a program frissíti magát, ezt az ellenőrzést magától elvégzi.

### Mit tehet a csapat a gépemen?

A csapattagok a projekted mappájában fájlokat módosítanak és parancsokat futtatnak anélkül, hogy mindegyiknél megkérdeznének (ez a Claude Code auto módja). A játéknak adj saját mappát, és ami fontos, abból tarts máshol is másolatot.

### Felkerül valahova a játékom?

Maga a program semmit nem tölt fel. Az ügynökök Claude Code sessionök, tehát amit a projektedből elolvasnak, az eljut az Anthropichoz, mint a Claude Code bármilyen használatakor. Ha használod a hangmérnököt, a felolvasandó mondatok és a hangok leírásai az ElevenLabshez kerülnek; a Tripónál a modellek leírásai és képei a Tripóhoz.

### Milyen program készíti a kód térképét?

A [codebase-memory-mcp](https://github.com/DeusData/codebase-memory-mcp), egy ingyenes, nyílt forrású program (MIT). A te gépeden fut, és a térkép is ott marad. A helye: `%LOCALAPPDATA%\claude-herder-team\codemap`; ha a Windows ott nem engedi tárolni az adatait, akkor `C:\claude-herder-team`.

Ha a kép nem jelenik meg az ablakban, a gombbal a böngészőben nyithatod meg. A csapat mindkét esetben tudja használni a térképet.

### Azt írja, hogy elfogyott a keret

Várd meg, amíg megújul, vagy dolgozz kisebb csapattal. A projekted lapja megmutatja, [mikor újul meg a keret](#mennyit-fogyasztott-a-csapat).

### Hogyan kapom meg az új verziót?

Az exe szól, ha van új, és egy gombra lecseréli magát. A projekt lapján ezután felajánlja a csapat fájljainak frissítését is. A futó csapatot ehhez nem kell leállítanod.

### Egy csapattag elakadt

Nem kell semmit leállítanod. Ha egy parancs beragad egy csapattagnál, a csapat magától megkéri, hogy nézze meg és állítsa le, és ha ez sem segít, szól a csapatvezetőnek. Régebbi projektnél ehhez nyomd meg a projekt lapján a **Csapat frissítése** gombot.

### Valami nem működik

Nyisd meg a projekted lapját, és nyomd meg a **Hibajelentés készítése** gombot. Egy szövegfájlt tesz az asztalodra a verziókkal, a beállításokkal és a napló végével. Nem küldi el sehova; a Windows-felhasználóneved, az e-mail címek és a jelszónak látszó részek helyén jelölés van, de nézd át, mielőtt megosztod. Utána [nyiss egy issue-t](https://github.com/KallosLaszlo/game-dev-team/issues/new), és húzd bele a fájlt.

---

Ebben a repóban csak a kész exék vannak, a forrás nem. Nem hivatalos Anthropic termék.

Készítette: Kallós László · Ha tetszik, támogathatsz: [Ko-fi](https://ko-fi.com/laszlokallos) · [GitHub Sponsors](https://github.com/sponsors/KallosLaszlo)
