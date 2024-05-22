# SUSA testaus

Huomaathan, että testaamisessa käytetään vain sellaista materiaalia, mitä soisi myös asiakkaan näkevän.

Tämä tarkoittaa, että sivuilla näkyvinä teksteinä käytetään todenmukaista materiaalia sekä mediakirjastoon ladataan "tuotantokelpoisia" kuvia.

#### Testauksen valmistelu
- [ ] Luodaan uusi kysely
- [ ] `Palaa alkunäyttöön` asetetaan lyhyt aika, esim. 10s
- [ ] Lisätään kyselyyn kolme sivua
     - [ ] Ensimmäisellä sivulla on `Valinta` tyyppinen kysymys
         - [ ] Kysymyksellä on useampi vastausvaihtoehto, joista osassa on rivinvaihto ja osassa ei
         - [ ] `Näytä painike` on pois päältä
     - [ ] Toisella sivulla on `Monivalinta` tyyppinen kysymys
         - [ ] Kysymyksellä on useampi vastausvaihtoehto, joista osassa on rivinvaihto ja osassa ei
         - [ ] `Näytä painike` on päällä
     - [ ] Kolmannella sivulla ei ole kyselyä
         - [ ] `Näytä painike` on päällä
- [ ] Yhdelle sivulle valitaan taustakuva
- [ ] Yhdelle sivulle valitaan taustaksi `Vihreä`
- [ ] Yhdelle sivulle valitaan taustaksi `Valkoinen`
- [ ] Mediakirjastoon ladataan uusi kuvatiedosto
- [ ] Kysely julkaistaan testilaitteelle

#### Testaus
- [ ] Varmistetaan, että kysely näkyy laitteella samoin, kuin hallintaportaalissa
- [ ] Varmistetaan, että uudella kyselyllä ei ole vastauksia
    - [ ] Tietokannassa
    - [ ] Hallintaportaalissa
- [ ] Vastataan kyselyyn 1. kerran
    - [ ] Ensimmäisellä sivulla
        - [ ] Valitaan jokin vastausvaihtoehto
    - [ ] Toisella sivulla
        - [ ] Valitaan yksi vastausvaihtoehto
    - [ ] Kolmannella sivulla
        - [ ] Varmistetaan, että kysely palautuu automaattisesti määrätyn ajan mukaan alkunäyttöön
- [ ] Tarkastetaan, että vastatukset näkyvät oikein ja niitä on oikea määrä
    - [ ] Tietokannassa (vastauksen luomishetki `createdat` tulee olla vastaushetki, `answerkey` tulee olla `NULL`)
    - [ ] Hallintaportaalissa 
- **Vastauskertojen välillä on hyvä odottaa pieni hetki, jotta vastaushetkien tarkastelu on kätevämpää**
- [ ] Vastataan kyselyyn 2. kerran
    - [ ] Ensimmäisellä sivulla
        - [ ] Valitaan jokin vastausvaihtoehto
    - [ ] Toisella sivulla
        - [ ] Valitaan useampi vastausvaihtoehto
    - [ ] Kolmannella sivulla
        - [ ] Varmistetaan, että laite palaa alkunäyttöön painiketta painamalla
- [ ] Tarkastetaan, että vastatukset näkyvät oikein ja niitä on oikea määrä
    - [ ] Tietokannassa (vastauksen luomishetki `createdat` tulee olla vastaushetki, `answerkey` tulee olla `NULL`)
    - [ ] Hallintaportaalissa 
- **Vastauskertojen välillä on hyvä odottaa pieni hetki, jotta vastaushetkien tarkastelu on kätevämpää**
- [ ] Laite poistetaan verkosta
    - Navigoi laitteen asetuksiin kaukosäätimellä ja poista WiFi käytöstä
    - Halutessasi voit tarkastella verkkopiuhan avulla laitteen lokitietoja (kts. )
- [ ] Vastataan kyselyyn 3. kerran
    - [ ] Ensimmäisellä sivulla
        - [ ] Valitaan jokin vastausvaihtoehto
    - [ ] Toisella sivulla
        - [ ] Valitaan jokin vastausvaihtoehto
    - [ ] Kolmannella sivulla
        - [ ] Varmistetaan, että laite palaa alkunäyttöön painiketta painamalla
- [ ] Vastataan kyselyyn 4. kerran
    - [ ] Ensimmäisellä sivulla
        - [ ] Valitaan jokin vastausvaihtoehto
    - [ ] Toisella sivulla
        - [ ] Valitaan useampi vastausvaihtoehto
    - [ ] Kolmannella sivulla
        - [ ] Varmistetaan, että laite palaa alkunäyttöön painiketta painamalla
- [ ] Laite kytketään takaisin verkkoon
- **Laite pyrkii taustalla lähettämään vastaukset palvelimelle**
- [ ] Tarkastetaan, että vastatukset näkyvät oikein ja niitä on oikea määrä
    - [ ] Tietokannassa (vastauksen luomishetki `createdat` tulee olla vastaushetki, `answerkey` tulee olla `laitteen_id-sivun_id-vastauksen_id_laitteen_tietokannassa`)
    - [ ] Hallintaportaalissa
    
    
```sql
-- Lasketaan vastauksien määrä tietokannassa kyselylle
-- Korvaa kyselyn_id oikealla kyselyn ID:llä
select pageanswer.createdat, pageanswer.answerkey
from pageanswer
join page on page.id = pageanswer.page_id
join survey on page.survey_id = survey.id
where survey.id = uuid_to_bin('kyselyn_id');
```