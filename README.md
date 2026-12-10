# Shorty – alat za skraćivanje poveznica

Aplikacija za skraćivanje URL-ova izrađena tijekom **stručne prakse u Asseco SEE** (2023.).
Sastoji se od dva Maven modula: konzolne aplikacije za administraciju poveznica i Spring Boot servisa koji preusmjerava skraćene poveznice na originalne.

## Kako radi

1. Administrator u konzolnoj aplikaciji unese originalni URL.
2. Aplikacija generira nasumičnu oznaku od 8 znakova (npr. `a1b2c3d4`) i sprema par *original → kratka oznaka* u Excel datoteku.
3. Posjet adresi `http://127.0.0.1:8081/a1b2c3d4` preusmjerava korisnika na originalni URL.
   Nepoznata oznaka vodi na prilagođenu stranicu s greškom.

## Moduli

| Modul | Opis |
|---|---|
| `admin-console-app` | Konzolni izbornik: pregled, dodavanje (s provjerom duplikata) i brisanje poveznica |
| `shorty-app` | Spring Boot REST servis za preusmjeravanje (`GET /{kratkaOznaka}`) |

## Tehnologije

- Java 17, Maven (multi-module projekt)
- Spring Boot 3 (Spring Web, Thymeleaf)
- Apache POI – čitanje i pisanje Excel (`.xlsx`) datoteka
- Log4j 2 – logiranje u datoteku
- JUnit 5 i Mockito – testovi

## Konfiguracija

Postavke su u `application.yaml` u korijenu projekta:

```yaml
server:
  address: 127.0.0.1
  port: 8081
dataSource: excel
excelFile: shorty_entries.xlsx
```

## Pokretanje

```bash
# izgradnja oba modula
mvn clean install
```

Obje aplikacije najlakše je pokrenuti iz IDE-a (IntelliJ IDEA):
- `Welcome` – konzolna aplikacija
- `ShortyApp` – servis za preusmjeravanje

Obje aplikacije čitaju `application.yaml` i `shorty_entries.xlsx` iz radnog direktorija, pa ih treba pokretati iz korijena projekta.

## Autor

Dominik Krušvar
