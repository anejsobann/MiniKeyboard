# MiniKeyboard

Nastavi šest tipk in kolešček na mini tipkovnici **SIDE-KEYBOARD** neposredno prek USB. Aplikacija za Windows 11 prebere aktivni profil in po vsakem zapisu preveri, kaj je tipkovnica shranila.

**[Prenesi MiniKeyboard.exe za Windows 11](https://github.com/anejsobann/MiniKeyboard/releases/latest/download/MiniKeyboard.exe)** · [Izdaje](https://github.com/anejsobann/MiniKeyboard/releases) · [Prijavi težavo](https://github.com/anejsobann/MiniKeyboard/issues)

Program zaženeš neposredno, brez namestitve. Arhivov Source code ne potrebuješ.

![Razpored šestih tipk in koleščka z izbranim preklopom ASUS Aura](docs/overview.png)

**Novo v [v1.1.0](https://github.com/anejsobann/MiniKeyboard/releases/tag/v1.1.0)** · Dvignjene tipke in osvetljen kolešček prikazujejo izbrani ukaz. V temnem meniju Dejanje ima vsaka možnost svojo ikono, kljukica pa označuje trenutno izbiro.

## Prvi zagon

1. Priklopi eno tipkovnico z oznako USB **0816:246F**. Zapri druge konfiguratorje.
2. Zaženi MiniKeyboard.exe. Ko se prikaže **USB povezan**, preveri številko profila.
3. Klikni tipko, smer vrtenja ali pritisk koleščka. Za prvi preizkus izberi **Kalkulator**.
4. Klikni **Zapiši na USB** in pritisni fizično tipko.

**Preizkusi** takoj izvede izbrano dejanje, tudi zaklep Windows. **Povrni tipko** uporabi lokalno kopijo nastavitve pred prvim zapisom za to mesto v profilu. Po ročni menjavi profila klikni **Osveži USB**.

## Kaj deluje po zaprtju aplikacije?

| Dejanje | Kje se izvaja |
| --- | --- |
| Tipka, bližnjica, glasnost, predvajanje in menjava skladbe | Na tipkovnici |
| Odpiranje programa ali spletne strani, kalkulator, beležnica | V aplikaciji |
| Utišanje mikrofona, izklop zaslonov, zaklep Windows | V aplikaciji |
| Preklop osvetlitve ASUS Aura | V aplikaciji z ASUS Aura SDK |

Za dejanja v Windows pusti aplikacijo odprto ali jo minimiraj ob uro. Po želji vključi **Zaženi ob prijavi v Windows**. Aplikacija uporablja globalne bližnjice Ctrl + Alt + Shift + 1 do 9. Ista kombinacija na glavni tipkovnici sproži isto dejanje. Klicaj označuje zasedeno bližnjico.

## Primer uporabe

Za hiter dostop do priljubljene strani izberi **Odpri spletno stran**, vpiši celoten naslov s https:// in shrani. Sliki prikazujeta vzorčni profil.

![Odprt meni Dejanje z izbrano možnostjo Odpri spletno stran na tretji tipki](docs/website.png)

## Združljivost

- Podprta je glavna plast aktivnega profila modela 0816:246F. Podobne tipkovnice imajo lahko drugačen protokol.
- Lokalne nastavitve in varnostne kopije so v uporabniški mapi AppData. Na drugem računalniku ponovno nastavi dejanja za Windows.
- [ASUS Aura SDK](https://www.asus.com/microsite/aurareadydevportal/tutorial_python.html) in LightingService sta potrebna samo za RGB. Preklop vpliva na vse zaznane naprave Aura in ne spreminja BIOS-a. Delovanje je odvisno od krmilnika in še ni potrjeno na ciljni plošči.
- Izdaja je digitalno nepodpisana. Vmesnik je v slovenščini.
