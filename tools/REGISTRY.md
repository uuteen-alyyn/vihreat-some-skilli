# MCP-työkalurekisteri

Tämä dokumentti listaa MCP-työkalut joita `vihrea-viestinta`-paketin skillit käyttävät. Käytä **fully qualified** -nimiä (`Palvelin:tool_name`) skillien sisällä, jotta Claude löytää oikean palvelimen.

## Auktoriteettilähteet vs. työkalut

Paketin arkkitehtuurissa MCP:t jakautuvat kahteen rooliin:

- **Datalähteet** — Notion ja Airtable. Tone of voice, kohderyhmäanalyysi, mediarekisteri, tiimi, alueet, kokeilumuistio elävät niissä. Skillit hakevat sisällön **tuoreena joka kerta**, eivät tallenna kopiota paketin sisälle.
- **Toiminnalliset työkalut** — Buffer (julkaisu), Canva (kuvitus), Vihreä (kannat, vaalidata).

Tämä erottelu on tarkoituksellinen: paikallinen `.agents/vihrea-konteksti.md` on vain reititystaulu, ei sisältövarasto.

---

## Vihreä MCP

Puolueen kantadokumentit, vaalidata ja tapahtumat. Ei vaadi autentikointia luettavalle datalle.

### Korpus (kantadokumentit)

| Työkalu | Käyttötarkoitus |
|---------|----------------|
| `Vihreä:corpus_search_chunks` | Hae puolueen kantoja teemasta (esim. ilmasto, koulutus, tasa-arvo) |
| `Vihreä:corpus_get_document` | Lue kokonainen kantadokumentti |
| `Vihreä:corpus_list_sources` | Listaa saatavilla olevat kantadokumentit |

### Vaalit (Tilastokeskuksen data)

| Työkalu | Käyttötarkoitus |
|---------|----------------|
| `Vihreä:elections_get_area_results` | Alueen vaalitulokset eri vaaleissa |
| `Vihreä:elections_find_strongholds` | Alueet joissa Vihreät on vahva |
| `Vihreä:elections_get_party_results` | Puolueen tulokset |
| `Vihreä:elections_resolve_area` | Tarkista alueen tunniste (kunta, vaalipiiri, hyvinvointialue) |
| `Vihreä:elections_resolve_party` | Tarkista puolueen tunniste |

### Tapahtumat

| Työkalu | Käyttötarkoitus |
|---------|----------------|
| `Vihreä:events_get_upcoming_events` | Tulevat Vihreät-tapahtumat |
| `Vihreä:events_search_events` | Etsi tapahtumia kunnan / järjestäjän mukaan |

---

## Buffer MCP

Some-julkaisujen ajastus ja analytiikka. Vaatii Buffer-tilin auth.

| Työkalu | Käyttötarkoitus |
|---------|----------------|
| `Buffer:authenticate` | Auth-prosessi (kerran) |
| `Buffer:create_post` | Luo ja ajasta julkaisu |
| `Buffer:list_posts` | Listaa olemassa olevat julkaisut |
| `Buffer:get_post_analytics` | Hae julkaisun metriikat |

> **Sääntö:** Buffer-julkaisu vaatii AINA käyttäjän eksplisiittisen "ok julkaise" -hyväksynnän ennen `create_post`-kutsua. Ei autopostia.

---

## Canva MCP

Kuvitusten luonti olemassa olevista templateistä tai uusi grafiikka.

| Työkalu | Käyttötarkoitus |
|---------|----------------|
| `Canva:search-designs` | Etsi olemassa olevat templatet |
| `Canva:get-design` | Lue olemassa olevan suunnitelman tila |
| `Canva:start-editing-transaction` | Aloita muokkaus |
| `Canva:perform-editing-operations` | Vaihda tekstit / elementit |
| `Canva:commit-editing-transaction` | Vahvista muokkaus |
| `Canva:export-design` | Vie kuva jaettavaksi tiedostoksi |
| `Canva:generate-design` | Uusi grafiikka briefistä (Tila 2) |

---

## Notion MCP

Olemassa olevat strategiadokumentit, Tone of voice, kohderyhmäanalyysit.

| Työkalu | Käyttötarkoitus |
|---------|----------------|
| `Notion:notion-search` | Etsi sivuja |
| `Notion:notion-fetch` | Lue sivun sisältö |
| `Notion:notion-create-pages` | Luo uusi sivu (esim. kokousmuistio) |

---

## Airtable MCP

Kokeilumuistio, tehtäväseuranta, kohdealueet.

| Työkalu | Käyttötarkoitus |
|---------|----------------|
| `Airtable:list_records_for_table` | Lue kokeilut, tehtävät |
| `Airtable:create_records_for_table` | Tallenna uusi kokeilu / tehtävä |
| `Airtable:update_records_for_table` | Päivitä tila |
| `Airtable:get_table_schema` | Tarkista taulun rakenne |
| `Airtable:search_records` | Hae aiempia kokeiluja |

---

## Fallback-säännöt

Jos jokin MCP ei ole käytössä, skill toimii **advisory-tilassa**:

| Puuttuva MCP | Fallback |
|--------------|---------|
| Buffer | Skill antaa valmiin tekstin + suositellut ajat → käyttäjä julkaisee manuaalisesti |
| Canva | Skill antaa briefin (otsikko, alaotsikko, värit, asettelu) → käyttäjä toteuttaa Canvassa käsin |
| Vihreä | Skill kysyy käyttäjältä faktoja tai kehottaa tarkistamaan vihreat.fi:stä |
| Notion | Skill kysyy tarvittavat tiedot dialogissa |
| Airtable | Skill ehdottaa että kokeilumuistio kirjoitetaan paikalliseen tiedostoon `.agents/kokeilut.md` |

Skillin pitää AINA ilmoittaa selvästi kun se toimii fallback-tilassa, jotta käyttäjä tietää mitä manuaaleita tarvitsee.
