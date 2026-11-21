# Da li pobede prodaju dresove?

ETL pipeline koji spaja podatke prodavnice Northern Star Shop sa rezultatima lige NSL
i odgovara na pitanje da li rezultati na terenu utiču na prodaju opreme klubova.

## Šta pipeline radi

### Extract

Preuzima podatke iz četiri izvora i čuva ih bez izmena u `data/raw`:

- **porudžbine:** API, JSON, 38 strana (pipeline prati `next` linkove do poslednje strane)
- **proizvodi:** `products.csv`
- **timovi:** `teams.csv`
- **utakmice:** `matches.parquet`

### Transform

- **Proizvodi:** uklanja duplikate po `product_id`, sređuje šifru tima i kategoriju,
  pretvara cenu iz tri različita zapisa (`'1490.00'`, `'1490 RSD'`, `'1490,00'`) u broj,
  a kolonu `active` u `True`/`False`.
- **Porudžbine:** uklanja razmake, ujednačava velika i mala slova, upisuje `Unknown`
  za grad koji nedostaje i izbacuje duplikate.
- **Validacija:** svaka porudžbina se proverava redom (`order_id`, količina, cena, proizvod).
  Neispravne se odbijaju uz razlog u koloni `reason`.
- **Rezultati timova:** svaka odigrana utakmica postaje dva reda, jedan za domaćina
  i jedan za gosta, sa golovima, rezultatom (`W`, `D`, `L`) i bodovima.
- **Tabela lige:** bodovi, gol-razlika i dati golovi za svih 20 timova.
- **Prodaja posle rezultata:** za svaki tim i svaki dan proverava da li je dan
  u prozoru od 3 dana posle utakmice tog tima i kakav je bio rezultat, pa poredi
  prosečan dnevni promet.

### Load

Sve rezultate upisuje u `data/processed`.

## Rezime rezultata

| Metrika | Vrednost |
| --- | --- |
| Ukupno porudžbina | 1852 |
| Duplikati | 12 |
| Ispravne porudžbine | 1800 |
| Odbijene porudžbine | 52 (40 neispravnih i 12 duplikata) |
| Ukupan promet | 10.045.400,00 RSD |
| Upisanih fajlova | 8 |

Prvo mesto u ligi zauzima **FWR** sa 26 bodova, a drugo **BMC** sa 23.

### Da li pobede prodaju dresove?

| Rezultat | Dana | Promet (RSD) | Prosečan dnevni promet (RSD) |
| --- | --- | --- | --- |
| Pobeda (W) | 339 | 2.999.230,00 | 8.847,29 |
| Nerešeno (D) | 228 | 1.180.180,00 | 5.176,23 |
| Bez utakmice (none) | 954 | 4.427.150,00 | 4.640,62 |
| Poraz (L) | 339 | 1.012.330,00 | 2.986,22 |

![Prosečan dnevni promet posle rezultata](data/processed/sales_after_results.png)

**Zaključak: da.** U tri dana posle pobede tim u proseku zaradi skoro 3 puta više
nego posle poraza i skoro duplo više nego u danima bez utakmice.
Posle poraza prodaja je niža čak i od dana bez utakmice.

## Izlazni fajlovi (`data/processed`)

| Fajl | Sadržaj |
| --- | --- |
| `clean_orders.parquet` | ispravne porudžbine sa ukupnom cenom, proizvodom, timom i kategorijom |
| `rejected_orders.csv` | odbijene porudžbine sa razlogom (`reason`) |
| `products.csv` | očišćen katalog proizvoda |
| `league_table.csv` | tabela lige |
| `revenue_by_team.csv` | promet po timu |
| `revenue_by_category.csv` | promet po kategoriji |
| `sales_after_results.csv` | prodaja posle rezultata |
| `sales_after_results.png` | grafikon prodaje posle rezultata |
| `summary.csv` | rezime |
| `pipeline.log` | log pokretanja |

## Pokretanje

Otvoriti `pipeline.ipynb` i pokrenuti **Run All**. Pipeline sam pravi foldere
`data/raw` i `data/processed`.