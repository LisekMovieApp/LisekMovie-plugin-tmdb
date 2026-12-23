# Wtyczki metadanych: stan i możliwości (Faza 50)

Stan „przed" to `main` z 2026-12-22 (serwer f4a95e2). Zmiany z tej fazy są opisane w kolumnie „po" i w
`STATUS_WTYCZKI_FAZA_50_2026-12-23.md`.

## Jak działają wtyczki

- **Ładowanie:** wtyczka to zwykły crate Rust (`LisekMovie-plugin-*`), zależność ścieżkowa w
  `LisekMovie-Backend/Cargo.toml`, wkompilowana w `lisek-server`. Nie ma ładowania `.dll`/`.so`.
- **Umowa:** trait `MetadataProvider` w `lisek-plugin-api`.
- **Rejestr:** `lisek-server/src/provider_registry.rs` (`new_provider`), po jednej gałęzi na wtyczkę. Każda wtyczka
  jest opakowana w limiter (`provider_limits.rs`).
- **Włączanie:** tabela `provider_config` (`enabled`, `priority`), czytana przy każdym użyciu. Kolejność może nadpisać
  biblioteka (`library_provider_config`). Lista z opisem: `lisek-metadata/src/lib.rs` (`PROVIDERS`), panel: Wtyczki.
- **Klucze API:** `provider_config.api_key_sealed`, zaszyfrowane kluczem głównym serwera (`lisek-auth::secrets`), z nazwą
  wtyczki jako kontekstem. API panelu zwraca tylko `key_stored`/`is_configured`, nigdy klucza.
- **Kolejność i łączenie:** pierwsza wtyczka, która coś znajdzie, jest podstawą. Kolejne tylko uzupełniają braki
  (`metadata_cascade.rs`), i tylko gdy to ten sam tytuł (zgodne ID, rok różny najwyżej o 1).

MusicBrainz, OpenSubtitles i IGDB **nie istnieją** w kodzie Liska (sprawdzone w `Cargo.toml` i `PROVIDERS`).

## Lista wtyczek

Wszystkie mają wersję `1.0.0-beta`.

| Wtyczka | Klucz | Źródło danych | Klucz API | Stan przed | Stan po |
|---|---|---|---|---|---|
| TMDB | `tmdb` | oficjalne API v3 | wymagany | pełna | pełna |
| TheTVDB | `tvdb` | oficjalne API v4 | wymagany | częściowa: bez sezonów, odcinków, gatunków | pełna dla filmów i seriali |
| IMDb | `imdb` | **nieoficjalny** adres podpowiedzi wyszukiwarki | brak | częściowa | bez rozszerzeń, oznaczona „eksperymentalna" |
| OMDb | `omdb` | oficjalne API | wymagany | częściowa: bez odcinków | odcinki (tytuł, data, ocena); dane tylko po angielsku |
| AniList | `anilist` | oficjalne API GraphQL | brak | częściowa: bez relacji i sezonów | sezony z relacji SEQUEL |
| aniDB | `anidb` | oficjalne API HTTP (XML) | nazwa klienta | częściowa: tylko po ID | odcinki i sezony z relacji Sequel; nadal tylko po ID, oznaczona „eksperymentalna" |
| aniSearch | `anisearch` | brak kodu pobierającego | | szkielet | szkielet, w panelu „Wkrótce" |
| IMVDb | `imvdb` | oficjalne API | wymagany | częściowa | częściowa |
| VGMdb | `vgmdb` | brak kodu pobierającego | | szkielet | szkielet, w panelu „Wkrótce" |
| TheAudioDB | `audiodb` | brak kodu pobierającego | | szkielet | szkielet, w panelu „Wkrótce" |

## Macierz możliwości

`P` = wtyczka pobiera, `Z` = Lisek zapisuje, `W` = Lisek pokazuje. `(P)` = tylko w danych dodatkowych
(`item_external_metadata`). `+` = dodane w tej fazie. Puste = brak.

### Filmy i seriale

| Pole | TMDB | TheTVDB | IMDb | OMDb | AniList | aniDB | IMVDb |
|---|---|---|---|---|---|---|---|
| Rodzaj | film, serial | film, serial | film, serial | film, serial | anime | anime | wideoklip |
| Tytuł | PZW | PZW | PZW | PZW | PZW | PZW | PZW |
| Opis | PZW | PZW | | PZW | PZW | PZW | |
| Rok | PZW | PZW | PZW | PZW | PZW | PZW | PZW |
| Gatunki | PZW | PZW+ | | PZW | PZW | PZW | |
| Ocena | PZW | | | PZW | PZW | PZW | |
| Kategoria wiekowa | PZW | | | PZW | | | |
| Obsada, ekipa | PZW | (P)+ | | (P)+ | (P)+ | (P)+ | (P)+ |
| Plakat | PZW | PZW | PZW | PZW | PZW | PZW | PZW |
| Tło | PZW | PZW+ | | | PZW | | |
| Logo | PZW | PZW+ | | | | | |
| Baner | brak w API | | | | | | |
| Zewnętrzne ID | PZW | PZW+ | PZW | PZW | PZW | PZW | PZW |
| Polskie tłumaczenia | PZW | PZW | | | | tytuły | |

### Sezony i odcinki

| Pole | TMDB | TheTVDB | AniList | aniDB | inne |
|---|---|---|---|---|---|
| Plakat sezonu | PZW | PZW+ | PZW+ (okładka wpisu) | PZW+ (okładka wpisu) | |
| Tytuł, rok sezonu | PZW | PZW+ | PZW+ | PZW+ | |
| Opis sezonu | PZW | | PZW+ | PZW+ | |
| Odcinek: tytuł, data, czas | PZW | PZW+ | | PZW+ | OMDb: tytuł, data (PZW+) |
| Odcinek: opis | PZW | PZW+ | | PZW+ | |
| Odcinek: ocena | PZW | | | PZW+ | OMDb: PZW+ |
| Odcinek: miniatura | PZW | PZW+ | | | |

### Pozostałe rodzaje

- **Muzyka (artysta, album, utwór), książki, gry:** żadna wtyczka ich nie obsługuje. Biblioteki muzyki i książek
  korzystają ze znaczników w plikach.
- **Osoba:** tylko TMDB (biografia, daty, miejsce urodzenia, zdjęcie); zapis w `people`, widok na stronie osoby.
- **Wideoklip:** IMVDb.

## Wynik przeszukania kodu

Szukane: `TODO`, `FIXME`, `unimplemented!`, `todo!`, `#[allow(dead_code)]` w 10 repozytoriach wtyczek i w modułach
wzbogacania.

| Miejsce | Co | Stan |
|---|---|---|
| aniSearch `src/lib.rs` | TODO: pobieranie danych, `allow(dead_code)` na kluczu | zostaje: API tylko po umowie (api@anisearch.com) |
| TheAudioDB, VGMdb `src/lib.rs` | TODO: pobieranie danych | zostaje: serwer nie zna rodzajów muzycznych we wtyczkach |
| aniDB `src/lib.rs` | TODO: szukanie po tytule | zostaje: wymaga lokalnego spisu tytułów pobieranego raz dziennie |

Innych śladów nie ma. Szkielety zwracają pusty wynik i nie wykonują żadnych zapytań.

## Czego macierz nie gwarantuje

Kształt odpowiedzi sprawdzono z dokumentacją i na serwerach zastępczych, nie z prawdziwymi usługami (brak kluczy).
Niepewne: numery typów obrazów TheTVDB, części `sources`, `countries`, `popularity` w IMVDb, komunikat OMDb o
wyczerpanym limicie. Sprawdza to `tools/live_check.sh`.
