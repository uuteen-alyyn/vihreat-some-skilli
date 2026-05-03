# vihrea-viestinta

Suomenkieliset viestintä-skillit Vihreiden vaaliehdokkaille. Toimii missä tahansa vaalipiirissä ja kunnassa — ehdokas täyttää kerran kontekstifilen, ja skillit räätälöivät sisällön sen perusteella.

## Sisältö

8 skilliä jaettuna 4 kerrokseen:

### Foundation
- **vihrea-konteksti** — luo ja ylläpitää `.agents/vihrea-konteksti.md`:n, joka on **reititystaulu** auktoriteettilähteisiin (Notion-sivut, Airtable-taulut, Kampanjapäällikkö-skill, MCP-pino). Ei tallenna sisältöä — muut skillit hakevat tuoreen tiedon suoraan auktoriteettilähteistä.

### Creation (sisällöntuotanto)
- **vihrea-hook** — tuottaa 5 alustakohtaista avausvirkettä (hookia). Voi käyttää itsenäisesti tai osana muita skillejä.
- **vihrea-some-julkaisu** — orkestroi yksittäisen some-julkaisun koko polun (idea → hook → runko → kuva → ajastus).
- **vihrea-some-sarja** — thread, carousel ja video-sarjat.
- **vihrea-perinteinen-media** — lehdistötiedotteet ja mielipidekirjoitukset.
- **vihrea-kuvitus** — Canva-templateilla kuvavariaatiot, tarvittaessa uusi grafiikka.

### Strategy
- **vihrea-julkaisukalenteri** — viikko-/kuukausikalenteri, kanavamix, kampanjavaiheen säätö.

### Analysis
- **vihrea-julkaisuanalyysi** — Buffer-data + kokeilumuistio Airtableen, oppii ajan myötä mikä toimii.

## MCP-pino

Skillit toimivat parhaiten kun seuraavat MCP-palvelimet ovat käytettävissä:

| MCP | Tarkoitus | Suositeltu? |
|-----|-----------|-------------|
| Vihreä | Puolueen kannat, vaalidata, tapahtumat | Vahvasti suositeltu |
| Notion | **Datalähde:** Tone of voice, kohderyhmäanalyysi, mediarekisteri, kantadokumentit, esimerkkijulkaisut | Vahvasti suositeltu |
| Airtable | **Datalähde:** tiimi, alueet, some-kokeilumuistio | Vahvasti suositeltu |
| Buffer | Some-julkaisujen ajastus + analytiikka | Suositeltu (some-tilaa varten) |
| Canva | Kuvavariaatiot olemassa olevista templateistä | Suositeltu (kuvitukseen) |

Paketti **luottaa Notioniin ja Airtableen ensisijaisina datalähteinä** — se ei toista niiden tietoja paikallisesti, vaan hakee tuoreen tilan joka kerta. Tämä välttää duplikointia ja vanhentumisriskin. Jos ehdokkaalla ei ole näitä käytössä, paketti toimii fallback-tilassa (kysyy tarvittavat tiedot dialogissa) mutta menettää suuren osan automaation hyödystä.

Yksityiskohtainen työkaluluettelo: [tools/REGISTRY.md](tools/REGISTRY.md).

## Asennus

### Claude Code

Kopioi `vihrea-viestinta/skills/` sisältö Claude Coden skill-kansioon (joko `~/.claude/skills/` tai projektin `.claude/skills/`).

### Plugin marketplace

`vihrea-viestinta/.claude-plugin/marketplace.json` on valmis plugin-jakeluun, kunhan jakelukanava päätetään.

## Käyttöönotto ehdokkaalle

1. **Kopioi paketti** omaan repoosi tai Claude Code -kansioon
2. **Varmista auktoriteettilähteet** — paketti olettaa että nämä löytyvät:
   - **Notionissa:** Tone of voice, Kohderyhmäanalyysi, Mediarekisteri (lehdet), kantadokumentit pääteemoista, mahdollisesti esimerkkijulkaisut
   - **Airtablessa:** Tiimi, Alueet (`Some-kokeilut`-taulun voi luoda myöhemmin)
   - **Canvassa:** templatet some-kanaviin (vähintään 1 per käytössä oleva alusta)
   - **Mahdollisesti:** Kampanjapäällikkö-skilli ehdokaskohtaiselle datalle
3. **Aja `vihrea-konteksti`-skilli** — se kysyy MCP-pinon, etsii Notion-sivut ja Airtable-taulut, ja **kerää osoitteet** (page-ID:t, table-ID:t) `.agents/vihrea-konteksti.md`-reititystauluun. **Ei** kerää sisältöä — sisältö pysyy Notionissa/Airtablessa.
4. **Käytä paketin skillejä** — ne aktivoituvat triggereistä luonnollisesti ("kirjoita twiitti", "tee mielipidekirjoitus", "miten viime kuun postaukset toimivat?") ja hakevat tuoreet tiedot auktoriteettilähteistä joka kerta.

## Konventiot

- Kuvaukset suomeksi, kolmannessa persoonassa, sisältävät triggerifraaseja
- Skillin `name` kebab-case latinalaisilla merkeillä (ä → a, ö → o)
- Body-teksti suomeksi
- MCP-työkalujen nimet alkuperäisinä (esim. `Buffer:create_post`)
- Tarkat merkkirajat alustoittain — kunkin skillin checklist varmistaa ennen julkaisua

## Tietoturva

Aktiivinen julkaisu (Buffer) **AINA ihmisen hyväksynnän kautta**. Skill ei autopostata ehdokkaan tilille — maineriski on liian suuri.

## Lisenssi

Tämä paketti on tarkoitettu jaeltavaksi Vihreä-puolueen ehdokkaiden kesken. Lisenssistä päätetään myöhemmin (todennäköisesti MIT tai vastaava avoin lisenssi).
