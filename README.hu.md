<img src="icon.png" width="96" alt="">

# Game-dev-team

[English](README.md)

[Claude Code](https://claude.com/claude-code) ügynökökből álló csapat, amely veled együtt fejleszti a játékodat, Windowson. Te a csapatvezetővel beszélsz; ő felosztja a munkát, és kiadja a fejlesztőknek, akik **egyszerre dolgoznak, mindegyik a saját git branchén**. A kész brancheket az összefésülő nézi át és olvasztja össze.

**[Game-dev-team.exe letöltése](https://github.com/KallosLaszlo/game-dev-team/releases/latest/download/Game-dev-team.exe)** · [összes verzió](https://github.com/KallosLaszlo/game-dev-team/releases)

![A Game-dev-team.exe ablaka](window-en.png)

## Mi kell hozzá

- Windows 10 vagy 11 (WSL nem kell)
- saját Claude előfizetés; egyszerre több session fut, ezért a keret gyorsabban fogy, mint eggyel
- szabad lemezhely: minden saját branchen dolgozó csapattagnak teljes másolata van a projektről

Bármilyen motorral működik (Unreal, Unity, Godot, saját...): a „Beállítások” oldalon adod meg.

## Első lépések

1. Indítsd el az exét. A Windows SmartScreen figyelmeztet, mert a fájl nincs aláírva: „További információ” → „Futtatás mindenképpen”.
2. Válaszd ki a játékod mappáját. Ha még nem git repó, a program rákérdez, és csinál belőle egyet.
3. A „Csapat” oldalon pipáld ki, kire van szükséged, és válassz modelleket.
4. Nyomd meg a „Mentés és indítás” gombot. Ami hiányzik, azt telepíti: Git for Windows, jq, Claude Code, uv, Herdr. Ha még nem vagy bejelentkezve a Claude-ba, megnyílik hozzá egy ablak.
5. A csapat a Herdr appban nyílik meg. Írd meg a csapatvezetőnek, mit szeretnél.

Legközelebb elég a projekt mappájában a `team-start.cmd` vagy az asztali parancsikon. A `team-stop.cmd` leállítja a csapatot; a munka megmarad.

## A csapat

| Csapattag | Feladata |
|---|---|
| Csapatvezető | veled beszél, tervez, kiosztja és ellenőrzi a munkát |
| Fejlesztők | játékmenet, AI, UI, eszközök; többen párhuzamosan, a csapatvezető újat is kérhet |
| Backend | szerver oldal, hálózat, adatbázis |
| Összefésülő | átnézi és összevonja a kész brancheket, javítja a konfliktusokat |
| Blender | 3D modelleket szerkeszt a futó Blenderben |
| Tripo | új 3D modelleket generál a Tripo Studio fiókoddal |
| Dokumentáló | a kész munkákból írja a projekt dokumentációját |
| Tesztelő, történetíró, játéktervező | a háttérben futnak, amikor a csapatvezetőnek kellenek |
| Kódkereső, webkereső | gyors keresések a többieknek |

Csak a csapatvezető és a két kereső kötelező, bárki mást kihagyhatsz. Az „+ Új csapattag...” gombbal sajátot is kitalálhatsz, például egy story line felelőst: megadod a nevét és egy-két mondatban a feladatát, a részletes leírást pedig megírja a Claude Code.

A modellek listája az ablak minden megnyitásakor frissül. A „legújabb” mindig a család legújabb modellje: ha kijön egy új, nyisd meg újra az exét, és ments.

## Hasznos parancsok

PowerShellben, a projekt mappájában:

| Parancs | Mit csinál |
|---|---|
| `.\team.cmd up` | elindítja a csapatot, vagy pótolja, aki hiányzik |
| `.\team.cmd down` | leállítja a csapatot; a branchek és a kész munka megmarad |
| `.\team.cmd status` | ki min dolgozik |
| `.\team.cmd wt` | a branchek állapota |
| `.\team.cmd add` | még egy fejlesztő |
| `.\team.cmd restart blender` | egy csapattag újraindítása (a nyitott feladatát eldobja) |

## 3D modellek

- **Blender:** a Blenderben Preferences → Get Extensions → Repositories, add hozzá a `https://lab.blender.org/` címet, majd telepítsd és kapcsold be az MCP add-ont. A Blendernek futnia kell, amikor a Blender csapattag feladatot kap.
- **Tripo:** pipáld ki a „Csapat” oldalon. Megnyílik egy ablak, ahol bejelentkezel a Tripo Studióba; API kulcs nem kell. A modellek generálása a Tripo kreditjeidet fogyasztja.

## Jó tudni

- **Engedélyek:** a csapattagok a Claude Code auto módjában dolgoznak, tehát nem kérdeznek rá minden fájl szerkesztésére és minden parancsra. Olyan projekten használd, ami verziókezelés alatt van.
- **A munkád a gépeden marad:** a branchek nem kerülnek fel a GitHubra, hacsak be nem kapcsolod.
- **Bináris fájlokat** (.blend, .uasset, képek) nem lehet összefésülni: egy ilyen fájlt egyszerre csak egy csapattag kapjon.
- **Frissítés:** az exe szól, ha van új verzió, és egy gombra lecseréli magát. Egy meglévő projekt akkor kapja meg az újat, amikor újra elmented.
- **Beállítások:** minden a projekted `.claude/team/team.conf` fájljában van.
- **Valami nem működik?** A napló: `%LOCALAPPDATA%\claude-herder-team\setup.log`. [Nyiss egy issue-t](https://github.com/KallosLaszlo/game-dev-team/issues), és írd le, mi történt; mielőtt csatolod a naplót, nézd át, mert a géped mappanevei benne vannak.

Ebben a repóban csak a kész exék vannak, a forrás nem. Nem hivatalos Anthropic termék.

---

Készítette: Kallós László · Ha tetszik, támogathatsz: [Ko-fi](https://ko-fi.com/laszlokallos) · [GitHub Sponsors](https://github.com/sponsors/KallosLaszlo)
