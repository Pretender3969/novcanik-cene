# Cene za Kućni Trošak

Dnevni paket zvaničnih cenovnika trgovaca u Srbiji ([data.gov.rs](https://data.gov.rs)), po formatu prodavnice.
Pravi ga aplikacija Dobra Cena posle svakog osvežavanja. Čuva se samo poslednje stanje, bez istorije.

- `index.json`: spisak formata, broj artikala, datum cenovnika i kada je pročitan.
- `f/<format>.json`: `[ključ, naziv, barkod, pakovanje, jedinica, cena danas (pare), redovna ako je sniženo, 1 = starije]`.
