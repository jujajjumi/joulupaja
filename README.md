# Joulupukin lukittu paja

Jouluinen pakohuonepeli 9.-luokkalaisille. Ryhmät liittyvät peliin pelikoodilla, opettaja käynnistää pelin kaikille yhtä aikaa ja seuraa edistymistä tulostaululta.

## Tiedostot

- `index.html` – oppilaiden peli (Chromebookit)
- `host.html` – opettajan näkymä: pelikoodi, aloitus, tulostaulu, lisäaika ja viestit
- `firebase-config.js` – Firebase-projektin asetukset
- `img/`, `aud/` – kuvat ja Väinö-tontun äänet

## Julkaisu GitHub Pagesissa

1. Luo GitHubissa uusi julkinen repo, esim. `joulupaja`.
2. Lataa kaikki tämän kansion tiedostot ja kansiot repoon (Add file → Upload files).
3. Avaa repon Settings → Pages → Source: *Deploy from a branch*, Branch: `main`, kansio `/ (root)` → Save.
4. Odota minuutti. Peli löytyy osoitteesta `https://<käyttäjänimi>.github.io/joulupaja/`.

## Tunnilla

1. Avaa luokan koneella `https://<käyttäjänimi>.github.io/joulupaja/host.html` ja paina **Luo uusi peli**.
2. Näytä pelikoodi ja pelin osoite taululla.
3. Ryhmät avaavat pelin, syöttävät pelikoodin ja ryhmän nimen.
4. Kun kaikki ryhmät näkyvät taululla, paina **Aloita peli kaikille**.
5. Taulu päivittyy automaattisesti. Voit lisätä aikaa (+5 min), lähettää viestin kaikille ja lopettaa pelin.

Pelin sisällä on myös opettajan näkymä (salasana JumJu): ratkaisut ja vihjeet.

## Tietosuoja

Firebaseen tallentuu vain ryhmän itse keksimä nimi ja pelin eteneminen. Ohjeista ryhmiä käyttämään keksittyjä nimiä, ei oppilaiden omia nimiä.
