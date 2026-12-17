# Bommibeli: Pikkelssimeisselin metsästys

Klassinen 2D-sokkelopommipeli, toteutettu Godot 4.7:llä (GDScript).

## Pelaa ja lataa

- **Pelaa selaimessa (PC, Mac, Linux, Android, iPad):** https://thsolutions13.github.io/Bommibeli-play/
- **Lataa Windows- ja Linux-versiot (GitHub Releases):** https://github.com/THsolutions13/Bommibeli-play/releases/latest
  - **Windows:** pura `Bommibeli_Windows.zip` ja käynnistä `Bommibeli.exe`
  - **Linux:** pura `Bommibeli_Linux.zip`, anna suoritusoikeus `chmod +x Bommibeli.x86_64` ja käynnistä `./Bommibeli.x86_64`

## Tila

Valmis testattavaksi — Aloitusvalikko + näppäinasettelu (Setup), 2 valmista maailmaa (`1-1`–`1-5` ja `2-1`–`2-7` Käpypeikko) + 3. maan testikenttä `3-1` (16-bit grafiikkaparannus!), luutalentomaali sekä Web (PC + Android/iPad), Windows ja Linux -tuki.

## Ominaisuudet

- **Aloitusvalikko & Setup (`KeybindSettings`):** Pelin käynnistyessä avautuu aloitusvalikko (*Aloita peli*, *Setup*, *Lopeta peli*). Setup-valikosta (myös taukovalikosta kesken pelin!) voi vaihtaa ja tallentaa kaikki pelinäppäimet sekä palauttaa oletukset.
- **Pelaaja:** Pinkkipukuinen prinsessa (taikasauva ja luuta), ruutu ruudulta -liikkuminen 16×16 pikselin ruudukossa (alkunopeus `50 px/s`, kasvatettavissa nopeus-power-upilla `+5 px/s` aina `75 px/s` asti). Kun kentän viimeinen vihollinen tai pomo kaatuu, **prinsessa nousee luudalleen** ja lentää vapaasti seinien yli kentän vastapuolella olevaan maaliruutuun!
- **1. Maa (`1-1` – `1-5`, Harjoitusmaailma – Niitty & Linna):**
  - Vihreä shakkilattia, harmaat kivipilarit, ruskeat tiiliseinät, ei aikarajaa, rauhallinen progressio (`1-1` ja `1-2` vain Sammakoita & Pupuja, Kissat mukaan `1-3`:sta alkaen)
  - `1-1` (3 vihollista) → `1-5` (9 vihollista), oma taustamusiikki jokaiseen kenttään
- **2. Maa (`2-1` – `2-6` + `2-7` Loppuvastus, Jää- ja kristallimaailma):**
  - Uudet jää- ja lumigrafiikat (`assets/world2/`) sekä talviteemaiset taustamusiikit
  - **Ketjuuntuvat pommit:** räjähdyksen liekki laukaisee toiset kattilat ketjureaktiona (normaali sytytysaika `3 s`)
  - **Tuhoutuvat power-upit:** myöhempi räjähdys tuhoaa kentälle jätetyt power-upit mennessään
  - **250 sekunnin aikaraja** joka kentässä (muuttuu punaiseksi alle 30 s kohdalla)
  - `2-1` (4 vihollista) → `2-6` (10 vihollista)
  - **`2-7` Loppuvastusareena (Käpypeikko):** avoin jääareena ilman muita vihollisia, oma pomotaistelumusiikki! Pörröinen Käpypeikko kestää **5 pommin osumaa** (HP-palkki pään päällä), kiihtyy osumista, heittelee lentäviä käpyjä (pilarit toimivat suojana; 2 HP:lla heittää kaksi käpyä kerrallaan!) ja pelottelee heittojen välissä (`"BÖÖÖ!"`, `"PÖÖ!"`, `"MURRR!"`).
  - **Progressiivinen grafiikkaparannus:** 1. ja 2. Maa pelataan klassisella 8-bit-ilmeellä; 2. maan Käpypeikon voittamisen jälkeen **3. maassa (`3-1` testikenttä)** grafiikka paranee automaattisesti **16-bit-tasolle**!
- **3. Maa (`3-1` Testimaa – Lumottu Ametistilinna, 16-bit grafiikkaparannus):**
  - 16-bit-tyyliset varjostetut ja koristellut tiilet (`assets/world3/`) ja oma taikametsä-taustamusiikki (`world3_1_bgm.wav`)
  - Pehmeät maavarjot hahmoilla/pommeilla/power-upeilla, kultaiset tulikärpäset, kattilan taikakuplat, räjähdys- ja poimintakipinät, leijailevat power-upit sekä pehmeä valohehku & reunavinjetti (3. maassa voi vertailla `16-BIT` ↔ `8-BIT` myös Setup-valikosta!).
- **Viholliset (3 eri tasoa eläimen koon mukaan, kiinteä pohja `20 px/s` kaikissa kentissä):**
  - **Taso 1 – Sammakko (pienin):** `1,05×` (`21,0 px/s`), kulkee suoraviivaisesti ja kääntyy vain päädyistä/esteistä
  - **Taso 2 – Pupu (keskikoko):** `1,15×` (`23,0 px/s`), kääntyy satunnaisesti myös poikkisuuntaan risteyksissä ennen päätyä
  - **Taso 3 – Kissa (isoin):** `1,22×` (`24,4 px/s`), kääntyy risteyksissä ja hakeutuu pelaajaa kohti (`1-3`:sta alkaen)
- **Elämät (×3), Continue ja power-upien säilyvyys:**
  - Pelaajalla on 3 elämää (`EL:3`). Saman kentän uudelleenyrityksessä elämän menetyksen jälkeen ei ilmesty uusia power-upeja.
  - **Nopeus (Siivekkäät saappaat)** säilyy läpi koko pelin (myös Continuessa!) ja nollautuu vasta uuden pelin alussa.
  - **Pommin laukaisu (ajastuspommi)** häviää heti kuolemasta.
  - **Liekki ja kattilat** säilyvät elämien yli, mutta häviävät Continuessa (kun elämät loppuvat). Loppuvastuksessa (`2-7`) häviäminen palauttaa edelliseen kenttään (`2-6`).
- **Power-upit:** Piilotettu satunnaisten tuhoutuvien seinien alle (poiminnasta näkyy ilmoitus alareunassa):
  - **Vihreä liekki (+1 kantama):** kasvattaa räjähdyksen pituutta yhdellä ruudulla joka suuntaan
  - **Noidan kattila (+1 pommi):** kasvattaa yhtäaikaisten pommien määrää yhdellä
  - **Siivekkäät saappaat (+5 nopeus, parilliset kentät `1-2`, `1-4`, `2-2`, `2-4`, `2-6`):** kasvattaa pelaajan liikkumisnopeutta `+5 px/s` (alku `50` → maksimi `75`)
  - **Pommin laukaisu (Kentät 1-3–1-5 ja 2-3–2-7):** räjäyttää asetetut kattilat halutulla hetkellä oletuksena `Ctrl`-näppäimellä (vaihdettavissa Setup-valikosta!)

## Oletusohjaus *(vaihdettavissa Setup-valikosta)*

| Näppäin (oletus) | Kosketusnäyttö (Android / iPad) | Toiminto |
| --- | --- | --- |
| Nuolinäppäimet / `WASD` | Vasemman alakulman nuoliohjain | Liikkuminen / luudalla lentäminen |
| `Välilyönti` (Space) | Oikean alakulman kattilanappi | Aseta pommi (noidan kattila) |
| `Ctrl` *(vaihdettavissa Setupissa)* | Oikean alakulman laukaisunappi | Pommin laukaisu (kun power-up on kerätty) |
| `P` / `Esc` | Oikean yläkulman taukonappi | Pysäytä / jatka peliä (taukovalikosta: Jatka, Setup, Päävalikko) |
| `Enter` / `Space` / `R` | Valikon painikkeet ruudulla | Valikon valinta (nuolet + Enter/Space), seuraava kenttä / jatka / uusi peli |

## Käynnistys

Avaa projekti Godot 4.7:llä ja paina `F5`.

## Grafiikat, äänet ja lisenssit

Kaikki pelin pixel art -grafiikat (prinsessa, lentävä prinsessa luudalla, 3 pehmoeläinvihollista, 32×32 Käpypeikko-loppuvastus ja lentävä käpy, noidan kattila, neonliekit, power-up-ikonit, maaliporaali, 1. ja 2. maan seinät ja lattiat, kosketusnapit ja sovellusikoni) sekä kaikki ääniefektit ja 13 taustamusiikkikappaletta on tuotettu tätä projektia varten alusta alkaen ilman kolmannen osapuolen lisenssoitua materiaalia.

Peli käyttää Godot Engineä (MIT-lisenssi). Kolmannen osapuolen lisenssi-ilmoitukset löytyvät tiedostosta `THIRD_PARTY_LICENSES.txt`.
