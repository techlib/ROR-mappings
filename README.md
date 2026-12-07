# Mapování RORu

## Popis sloupců

- Soubor `data/mapping-2026-09-30.csv` obsahuje přírůstkovou dávku národních organizací ke dni 30. 9. 2026.
- Soubor `data/OCS-mapping-2026-07-12.csv` obsahuje přírůstkovou dávku zahraničních organizací ke dni 7. 12. 2026.

Oba soubory se skládají z následujících sloupců (každý řádek představuje právě jednu organizaci):

| Název sloupce | Popis                                                                                                                                                                                     |
|:--------------|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `name`        | Oficiální název organizace                                                                                                                                                                |
| `ic_id`       | Osmiciferný řetězec IČO                                                                                                                                                                   |
| `ror_id`      | Trvalý odkaz na identifikátor v registru ROR                                                                                                                                              |
| `is_vavai`    | Indikátor; byl nastaven na hodnotu 1, pokud daná organizace v prostředí CEA subjekty v IS VaVaI obsahovala již vyplněný identifikátor ROR. V opačném případě byla hodnota nastavena na 0. |
