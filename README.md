# ORBIT IPTV PRO WEB

Web verzija ORBIT IPTV PRO playera.

## Pokretanje

Najbolje je pokrenuti preko lokalnog servera:

```bash
python -m http.server 8080
```

Zatim otvoriti:

```text
http://localhost:8080
```

## Uključeno

- Login na fiksni Xtream server
- Više spremljenih profila
- Uređivanje i brisanje profila
- Live TV kategorije i kanali
- Jedan klik: mali preview
- Dvoklik: fullscreen
- Movies s posterima
- Series, sezone i epizode
- Catch Up filtriranje
- Jezici aplikacije
- Favorites, Search, Profiles i Settings
- ORBIT logo kao back dugme
- Fudbalska slika za Live TV
- Filmska slika za Movies
- Serijska slika za Series

## Važno

Neki IPTV serveri blokiraju direktan pristup iz web preglednika zbog CORS pravila. Ako login ili liste ne rade u browseru, potreban je mali backend proxy. Android verzija nema isto browser CORS ograničenje.


## V2 – više playera

Dodani su:

- HLS.js za `.m3u8`
- mpegts.js za raw `.ts` Live TV streamove
- HTML5 player za `.mp4`
- automatski izbor playera
- ručni izbor player enginea u fullscreen prikazu
- automatski recovery za HLS mrežne i media greške

### Važno

Ako kanal i dalje ne radi, najčešći razlog je CORS ili provider koji blokira browser zahtjeve. Tada je potreban backend proxy na istoj domeni kao web player.


## V3 – Movies i Series popravljeni

- Vraćene funkcije koje su nedostajale u V2.
- Film:
  - klik otvara detalje
  - mali player u detaljima
  - dvoklik ili dugme otvara fullscreen
  - poster, backdrop, opis, godina, ocjena i trajanje
- Serije:
  - učitavanje `get_series_info`
  - sezone i epizode
  - mali player za epizodu
  - fullscreen za epizodu
- Favorites sada čuva filmove i serije u browseru.
- Sve koristi AUTO/HLS.js/MPEGTS.js/HTML5 player engine.
