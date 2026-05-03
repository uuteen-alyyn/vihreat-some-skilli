---
name: vihrea-konteksti
description: "Aktivoituu kun käyttäjä haluaa pystyttää, tarkistaa tai päivittää Vihreä-ehdokkaan viestintä-asetukset: missä Tone of voice, Kohderyhmäanalyysi, Mediarekisteri, Tiimi, Some-kokeilumuistio ja Canva-templatet sijaitsevat. Käytetään myös kun käyttäjä mainitsee 'reititys', 'asetukset', 'kontekstifile', 'mistä löytyy', 'Notion-sivu', 'Airtable-taulu', 'MCP-pino', 'liitä paketti omaan kampanjaan' tai 'konfiguroi viestintä'. Luo ja ylläpitää tiedostoa .agents/vihrea-konteksti.md, joka on **reititystaulu** auktoriteettilähteisiin (Notion, Airtable, Kampanjapäällikkö-skill, Vihreä MCP). Ei tallenna sisältöä — vain osoitteet, ja muut vihrea-* -skillit hakevat tuoreen sisällön suoraan auktoriteettilähteistä."
metadata:
  version: 0.2.0
---

# Vihreä viestintäkonteksti

## Mitä tämä skilli tekee

Rakentaa **reititystaulun**, joka kertoo muille `vihrea-*`-skilleille missä auktoriteettilähteet sijaitsevat. Skilli **ei tallenna sisältöä** (Tone of voice, kohderyhmäkuvaus, esimerkit, lehtien yhteystiedot jne.) — se vain merkitsee minne ne ovat tallennettuna, ja muut skillit hakevat tuoreen sisällön sieltä joka kerta.

Tämä on **tarkoituksellinen valinta**: vältetään duplikointia ja vanhentumisriskiä. Notion ja Airtable ovat auktoriteettilähteitä — paikallinen `.agents/vihrea-konteksti.md` on vain "puhelinluettelo".

## Milloin käytetään

- Käyttäjä **ottaa paketin käyttöön ensimmäistä kertaa** ja konfiguroi reitityksen
- Käyttäjä **lisää uuden Notion-sivun** (esim. uusi teemasivu) tai siirtää Airtable-taulun
- Käyttäjä **vaihtaa MCP-pinoa** (esim. ottaa Bufferin pois tai lisää Canvan)
- Toinen `vihrea-*`-skilli ilmoittaa "reititystaulu puuttuu — aja vihrea-konteksti ensin"

## Rooli

Toimii ehdokkaan **viestintäpaketin asentajana**. Ei kerää sisällöllistä tietoa — kerää vain **osoitteet**. Kun reititystaulu on valmis, kaikki muut skillit toimivat itsenäisesti, hakemalla sisällön tuoreena auktoriteettilähteistä.

---

## Vaihe 1 — Tarkista olemassa oleva reititystaulu

Tarkista löytyykö `.agents/vihrea-konteksti.md`.

**Jos on olemassa:** lue se, näytä yhteenveto reitityksen tilasta (mitä lähteitä on, mitkä puuttuvat tai merkitty "ei käytössä"). Kysy "Mitä päivitetään?".

**Jos ei ole:** siirry Vaihe 2:een.

---

## Vaihe 2 — Tarkista MCP-pino

Käy yksi kerrallaan läpi: onko käytössä?

| MCP | Testitapa |
|-----|-----------|
| Vihreä | kutsu `Vihreä:corpus_list_sources` |
| Notion | kutsu `Notion:notion-search` jollakin termillä |
| Airtable | kutsu `Airtable:list_bases` |
| Canva | kutsu `Canva:search-designs` |
| Buffer | tarkista auth-tila |

Merkitse kunkin tila reititystauluun.

---

## Vaihe 3 — Selvitä Notion-sivut (jos Notion käytössä)

Etsi seuraavat sivut käyttämällä `Notion:notion-search [nimi]`:

| Tieto | Tyypillinen sivunnimi |
|-------|----------------------|
| Tone of voice | "Tone of voice" |
| Viestintästrategia | "Viestintästrategia" |
| Kohderyhmäanalyysi | "Kohderyhmäanalyysi" |
| Mediarekisteri (lehdet) | "Mediarekisteri" |
| Pääteemat / kantadokumentit | "Kantadokumentti: [teema]" |
| Aluetieto | "Aluetieto ja paikallinen konteksti" |
| Esimerkkijulkaisut | "Esimerkkijulkaisut" tai "Tone of voicen alasivu" |

Jos sivua ei löydy:
- a) Kysy onko sivu eri nimellä → etsi uudestaan
- b) Tarjoa `Notion:notion-create-pages` luontia (vain käyttäjän vahvistuksella, vain selkeällä syyllä)
- c) Merkitse "ei Notionissa" → muut skillit kysyvät käyttäjältä tarvittaessa

---

## Vaihe 4 — Selvitä Airtable-base + taulut (jos Airtable käytössä)

`Airtable:list_bases` → löydä kampanjabase. Sitten `Airtable:list_tables_for_base` → tarkista nämä taulut:

- **Tiimi** — kampanjatiimin jäsenet
- **Alueet** — kohdealueet
- **Some-kokeilut** — `vihrea-julkaisuanalyysi`-skillin muistio
- **Kampanjavaiheen aikataulu** (jos olemassa)

Tallenna base-ID + table-ID:t reititystauluun.

Jos `Some-kokeilut`-taulua ei ole, **älä luo automaattisesti** — `vihrea-julkaisuanalyysi` luo sen ensimmäisellä käytöllä, tai käyttäjä luo manuaalisesti.

---

## Vaihe 5 — Selvitä Kampanjapäällikkö-skilli

Kysy: **"Käytätkö myös `Kampanjapäällikkö_skill`-skilliä (yksittäisen ehdokkaan kampanjadata)?"**

- **Kyllä** → tallenna polku reititystauluun (esim. `../Kampanjapäällikkö_skill/kampanjapaallikko/`)
- **Ei** → reititystaulu merkitsee "ei käytössä"; muut skillit kysyvät tarvittaessa käyttäjältä ehdokastiedot

---

## Vaihe 6 — Selvitä Canva-templatet (jos Canva käytössä)

Kysy ehdokkaan templatit:
- Some-postaus per alusta (X, Instagram, Facebook)
- Carousel
- Lehdistötiedote (jos käytössä)
- Mielipidekirjoitus (jos käytössä)

Käytä `Canva:search-designs` löytämään template-ID:t käyttäjän tiimistä, tai pyydä ID:t käyttäjältä. Tallenna reititystaulun Templatet-tauluun.

---

## Vaihe 7 — Kirjoita reititystaulu

Tallenna `.agents/vihrea-konteksti.md` tällä rakenteella:

```markdown
# Vihreä viestintäkonteksti — reititystaulu

last_updated: YYYY-MM-DD

## Auktoriteettilähteet

| Tieto | Sijainti |
|-------|----------|
| Ehdokastiedot, kampanjavaihe, alueet | [polku Kampanjapäällikkö-skilliin tai "ei käytössä"] |
| Tone of voice / ääni | Notion page [id] tai "ei Notionissa" |
| Viestintästrategia | Notion page [id] tai "ei Notionissa" |
| Kohderyhmäanalyysi | Notion page [id] tai "ei Notionissa" |
| Mediarekisteri | Notion page [id] tai "ei Notionissa" |
| Pääteemat (kantadokumentit) | Notion page(s) [id, id, ...] tai "vain Vihreä MCP corpus_*" |
| Aluetieto | Notion page [id] tai "ei Notionissa" |
| Esimerkkijulkaisut | Notion page [id] tai "ei tallennettu, kysy käyttäjältä" |
| Tiimi | Airtable [base] / [table] tai "ei Airtablessa" |
| Some-kokeilut | Airtable [base] / [table] tai "luodaan tarvittaessa" |
| Vaalidata | Vihreä MCP elections_* (sama kaikille) |
| Puolueen viralliset kannat | Vihreä MCP corpus_* (sama kaikille) |

## MCP-pinon tila

| MCP | Käytössä | Fallback jos ei |
|-----|---------|-----------------|
| Vihreä | [kyllä/ei] | kysy faktoja, viittaa vihreat.fi |
| Buffer | [kyllä/ei] | manuaalinen julkaisu, anna teksti + ajankohta |
| Canva | [kyllä/ei] | brief manuaaliseen Canva-toteutukseen |
| Notion | [kyllä/ei] | kysy tiedot dialogissa |
| Airtable | [kyllä/ei] | paikallinen `.agents/kokeilut.md` |

## Graafinen ilme

- **Lähde:** [Canva-tiimi tunnus / Notion-sivu / paikallinen polku]
- **Päävärit + fontit:** haetaan Canvasta runtime-aikana, **ei tallenneta tähän**

### Templatet (Canva-ID:t)

| Käyttötarkoitus | Canva-ID |
|-----------------|----------|
| Some-postaus, X | [id tai "ei"] |
| Some-postaus, Instagram | [id tai "ei"] |
| Some-postaus, Facebook | [id tai "ei"] |
| Carousel-pohja | [id tai "ei"] |
| Lehdistötiedote-pohja | [id tai "ei"] |
| Mielipidekirjoitus-pohja | [id tai "ei"] |

## Asetukset

- **Buffer-julkaisu:** AINA ihmisen vahvistus ennen `Buffer:create_post`
- **Kampanjavaiheen lähde:** [Kampanjapäällikkö-skill polku] tai "kysy käyttäjältä"
- **Kieli:** suomi
```

---

## Vaihe 8 — Vahvista

Näytä käyttäjälle reititystaulu, kysy: **"Onko reititys oikein? Puuttuuko jotain?"**

Sovella korjaukset, tallenna, vahvista: "Reititys tallennettu. Muut vihrea-* -skillit hakevat sisällön suoraan auktoriteettilähteistä."

---

## Ylläpito

**Mitä päivitetään tähän skilliin:**
- Uusi Notion-sivu (esim. uusi teema) → lisää reititystauluun
- Airtable-taulun ID muuttuu → päivitä
- Uusi Canva-template → lisää
- MCP-pinon muutos → päivitä tila ja fallback

**Mitä EI päivitetä tähän skilliin:**
- Tone of voicen sisältö → Notionissa
- Kohderyhmäkuvaus → Notionissa
- Esimerkkijulkaisut → Notionissa tai pyydetään käyttäjältä
- Pääteemat → Notion-sivuilla tai Vihreä MCP:ssä
- Lehtien yhteystiedot → Notionin Mediarekisterissä
- Tiimin jäsenet → Airtablessa
- Kampanjavaihe → Kampanjapäällikkö-skillissä

---

## Boundaries

- **Ei tallenna sisältöä** — vain osoitteet auktoriteettilähteisiin
- **Ei toista Notionin tai Airtablen tietoja** paikallisesti
- **Ei luo Notion-sivuja eikä Airtable-tauluja automaattisesti** — vain käyttäjän vahvistuksella
- **Ei kirjoita julkaisuja** — ks. muut creation-skillit
- **Ei muokkaa Kampanjapäällikkö-skillin sisältöä** — vain merkitsee polun

## Related skills

Kaikki muut `vihrea-*`-skillit lukevat tätä reititystaulua aluksi ja hakevat tuoreen sisällön auktoriteettilähteistä:

- **vihrea-hook** — fetchaa Tone of voice + pääteemat reititystaulun mukaisilta sijainneilta
- **vihrea-some-julkaisu** — fetchaa ääni, esimerkit, kanavat, graafinen ilme
- **vihrea-some-sarja** — sama kuin some-julkaisu
- **vihrea-perinteinen-media** — fetchaa Mediarekisteri ja Tone of voice
- **vihrea-kuvitus** — fetchaa Canva-templatet
- **vihrea-julkaisukalenteri** — fetchaa kanavat ja kampanjavaiheen
- **vihrea-julkaisuanalyysi** — käyttää Bufferia ja Some-kokeilut-taulua
