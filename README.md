# Gramy va banque

Domowy teleturniej dla 2–8 osób: 600 pytań w 30 kategoriach, ukryte premie i finał ze stawką.

**Zagraj:** https://kubakilian11-bot.github.io/va-banque/

## Jak się gra

- **Każdy na swoim telefonie.** Jedna osoba tworzy grę i wysyła link. Reszta wpisuje imię i spotyka się w poczekalni. Pytania są dla wszystkich te same i w tej samej chwili, a po każdym widać punkty wszystkich.
- **Na jednym ekranie.** Tablica kategorii i stawek od 100 do 500 na telewizorze, laptopie albo jednym telefonie.

Bez logowania i bez instalowania.

## Jak to działa

Cała gra to jeden plik `index.html`. Pytania i kolejność każdy telefon układa sam na podstawie kodu gry.

Między telefonami krążą tylko imiona, punkty i znak startu. Idą przez publiczne serwery wiadomości [ntfy](https://ntfy.sh) (`ntfy.hostux.net`, `ntfy.adminforge.de`, w rezerwie `ntfy.sh`), zaszyfrowane kluczem z kodu gry. Kod jest w linku po znaku `#`, więc przeglądarka nie wysyła go żadnemu serwerowi.
