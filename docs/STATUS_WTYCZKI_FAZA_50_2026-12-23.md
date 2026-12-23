# Faza 50: wtyczki metadanych, stan na 2026-12-23

Gałąź `faza-50-wtyczki` w `LisekMovie-app` i w 10 repozytoriach `LisekMovie-plugin-*`. Nic nie jest scalone z `main`.

## RĘCZNIE DO ZROBIENIA

1. **Sprawdzić wtyczki z prawdziwymi usługami.** Potrzebne są Twoje klucze, u siebie na komputerze:
   `read -rs LISEK_LIVE_TMDB_KEY && export LISEK_LIVE_TMDB_KEY`, potem `tools/live_check.sh | tee live_check.txt`.
   Pozostałe zmienne są opisane na początku skryptu. Klucze są w wyniku zamazane.
2. **Scalać w kolejności: najpierw `LisekMovie-app`, zaraz po nim 10 wtyczek.** Wtyczki używają nowych części
   `lisek-plugin-api`, a serwer nowych wtyczek. Połowa scalona się nie skompiluje.
3. **Migracja 0056.** Jeśli Faza 49 doda do `main` własną 0056, przed scaleniem zmienić numer tej
   (`0056_external_metadata.sql`) na pierwszy wolny. Jest w osobnym commicie.
4. **Po wdrożeniu:** panel → Wtyczki → „Testuj połączenie" przy każdej włączonej wtyczce, potem „Odśwież metadane".
   Pierwsze odświeżenie pobierze plakaty sezonów dla istniejących seriali.
5. **Decyzje:** czy zostawić wtyczkę IMDb (źródło nieoficjalne); czy włączyć dodatkowe obrazy TMDB; czy napisać do
   aniSearch (api@anisearch.com) o dostęp.
6. Jeśli stare logi serwera były komuś wysyłane, wymienić klucze TMDB i OMDb (PSEC-001).

## Czy Lisek pobiera osobną okładkę dla każdego sezonu?

**Przed tą fazą: tylko z TMDB, i nie zawsze. Teraz: tak, z każdego dostawcy, który ma takie okładki.**

| Dostawca | Przed | Teraz | Dowód |
|---|---|---|---|
| TMDB | tak, ale jedna domyślna, bez wyboru; brakująca nie była uzupełniana | tak: Twój język, potem angielski, potem bez napisów, w grupie według głosów | testy wtyczki TMDB |
| TheTVDB | nie | tak, oficjalna kolejność sezonów | testy wtyczki TheTVDB |
| AniList | nie | tak: sezon N to N-ty wpis serii telewizyjnej, z własną okładką | testy wtyczki AniList |
| aniDB | nie | tak: jak wyżej, przez relację Sequel (tylko po ID aniDB) | `seasons_follow_the_sequels_with_their_own_picture_and_episodes` |
| OMDb, IMDb, IMVDb | nie | nie: dostawca nie ma takich danych | |
| aniSearch, VGMdb, TheAudioDB | nie | nie: wtyczki jeszcze nic nie pobierają | |

Test na prawdziwej bazie, od wtyczki do obrazka wysłanego klientowi
(`faza50_tests.rs`, `every_season_shows_its_own_poster_and_a_chosen_one_stays`):

- trzy sezony, dwa z własnymi okładkami, trzeci bez: pokazuje okładkę serialu;
- okładka ustawiona ręcznie zostaje po skanie, odświeżeniu i „Popraw dopasowanie";
- awaria dostawcy niczego nie kasuje;
- „Popraw dopasowanie" usuwa okładki i nazwy sezonów poprzedniego tytułu.

Nowe w edytorze sezonu: przycisk **„Wybierz z wtyczek"** pokazuje okładki wszystkich włączonych dostawców.

Aplikacje Desktop, Android i iOS nie wymagają zmian: adres `/api/media/{id}/seasons/{sezon}/poster` jest ten sam.

## Wtyczki przed i po

Pełna tabela: `docs/WTYCZKI_STAN.md`.

| Wtyczka | Zmiana | Oznaczenie w panelu |
|---|---|---|
| TMDB | wybór okładek sezonów, klucz w nagłówku, dane dodatkowe | pełna |
| TheTVDB | napisana od nowa: sezony, odcinki, gatunki, ID, języki, klucz z PIN-em | pełna |
| OMDb | odcinki sezonu, rozpoznanie dziennego limitu, dane dodatkowe | podstawowa |
| AniList | sezony i okładki z powiązań, tytuł w wybranym języku | podstawowa |
| aniDB | odcinki, sezony, pamięć 7 dni; nadal bez szukania po tytule | eksperymentalna |
| IMVDb | tolerancja roku, dane dodatkowe | podstawowa |
| IMDb | wspólne zasady bezpieczeństwa, bez nowych funkcji | eksperymentalna |
| aniSearch, VGMdb, TheAudioDB | bez zmian w działaniu | wkrótce |

**Ryzyko regulaminowe:** IMDb (automatyczne czytanie bez zgody jest zabronione; wtyczka domyślnie wyłączona), aniSearch
(dostęp tylko po umowie), VGMdb (brak oficjalnego API). TMDB, TheTVDB i JustWatch wymagają podpisu.

## Błędy

Wszystkie naprawione.

| ID | Błąd |
|---|---|
| BUG-W001 | Brak okładek sezonów nie był powodem, żeby zapytać kolejną wtyczkę |
| BUG-W002 | Sezony i odcinki brane tylko z pierwszej wtyczki, także gdy ich nie miała |
| BUG-W003 | TMDB: okładka sezonu bez wyboru języka i głosów |
| BUG-W004 | „Popraw dopasowanie" zostawiało nazwy, okładki i kadry sezonów poprzedniego serialu |
| BUG-W005 | Skrócone zapytanie brało pierwszy wynik, choć tytuł się nie zgadzał |
| BUG-W006 | TheTVDB: jeden wynik bez nazwy psuł całe wyszukiwanie |
| BUG-W007 | Limit rozpoznawany po liczbie „429" gdziekolwiek w tekście |
| BUG-W008 | Klucz API w treści błędu (to samo co PSEC-001) |
| BUG-W009 | Wszystkie tytuły pobierane od nowa co 6 godzin; groziło blokadą aniDB i zużyciem limitu OMDb. Teraz raz na 3 dni |
| BUG-W010 | Po awarii odświeżania kolejne nie ruszało do restartu serwera |
| BUG-W011 | Ręcznie wybrana okładka sezonu znikała po „Popraw dopasowanie" |
| BUG-W012 | Nowa okładka mogła się nie pokazać, bo zegar plików spóźnia się o kilka milisekund |
| BUG-W013 | AniList: limit zapytań kończył się utratą danych, `Retry-After` pomijany |
| BUG-W014 | TheTVDB: brak gatunków, ID i sezonów, pomijany język, logowanie przy każdym zapytaniu |
| BUG-W015 | Jedno pole innego typu odrzucało całą odpowiedź (TMDB, OMDb, IMVDb) |
| BUG-W016 | AniList: tytuł zawsze w tym samym języku |
| BUG-W017 | IMVDb: rok różny o 1 uniemożliwiał dopasowanie |
| BUG-W018 | OMDb: wyczerpany dzienny limit pokazywany jako zły klucz |
| BUG-W019 | OMDb: pierwszy wynik brany bez sprawdzenia tytułu |

## Bezpieczeństwo

`docs/audit/AUDYT_WTYCZEK_2026-12-23.md`: 12 pozycji, 9 naprawionych, 3 opisane jako przyjęte ryzyko. Krytycznych i
wysokich nie znaleziono. Pełny opis z dowodami jest przekazany osobno.

## Co jeszcze da się wyciągnąć

Pełna tabela: `docs/WTYCZKI_DANE_DO_WYKORZYSTANIA.md`.

| Stan | Dane |
|---|---|
| Zapisywane od teraz, bez dodatkowych zapytań | zwiastuny, tytuły w innych językach, polecane, powiązania anime, postacie, ekipa, gdzie obejrzeć, oceny Rotten Tomatoes i Metacritic, następny odcinek, linki |
| Do włączenia w panelu | wszystkie obrazy tytułu z TMDB (jedno zapytanie na tytuł) |
| Na później | muzyka z TheAudioDB i VGMdb, szukanie po tytule w aniDB, aniSearch po umowie |

Podgląd: edytor metadanych → „Dane z wtyczek".

## Wyniki testów

| Co | Wynik |
|---|---|
| `cargo test`, 10 wtyczek | 97 testów zaliczonych, kod wyjścia 0 (anidb 7, anilist 8, anisearch 1, audiodb 1, imdb 5, imvdb 4, omdb 7, thetvdb 16, tmdb 47, vgmdb 1) |
| `clippy -D warnings`, `fmt --check`, `audit`, `deny`, 10 wtyczek | kod 0 |
| Serwer: `cargo test --workspace` | **kod niezerowy: 669 zaliczonych, 1 niezaliczony** (niżej). Pozostałe części uruchomione osobno: `lisek-telemetry` 18, `lisek-tv` 63, testy z dokumentacji, kod 0 |
| Serwer: `clippy --workspace --all-targets -D warnings` | kod 0 |
| Serwer: `cargo audit`, `cargo deny` | kod 0; 3 ostrzeżenia o nierozwijanych paczkach (`chrono`, `chrono-tz`, `paste`) |
| Panel: `vitest` | 599 zaliczonych, 1 pominięty, kod 0 |
| Panel: `svelte-check`, `eslint`, `build` | kod 0 |
| `tools/gates.sh smoke` i `audit` (cały serwer, sztuczni dostawcy) | kod 0 |

Niezaliczony test to `upgrade_tests::every_get_endpoint_survives_an_upgrade_from_older_data`. Porównuje kolejność wpisów
dziennika, które serwer zapisuje w tle, więc pod obciążeniem kolejność może się zmienić. To wniosek z czytania kodu.
Uruchomiony osobno przeszedł 2 razy na 2. Faza 50 nie zmienia tego testu ani dziennika.

## Decyzje podjęte samodzielnie

| Decyzja | Dlaczego | Alternatywa |
|---|---|---|
| Kolejność łączenia wtyczek bez zmian, sezony uzupełnia następna wtyczka ze znanym ID | nie zmienia działania istniejących bibliotek | jeden stały dostawca sezonów |
| Odświeżanie w tle pomija tytuły dopasowane w ostatnich 3 dniach (odcinki bez tytułu: 20 godzin) | limity i zakaz powtarzania zapytań w aniDB | krócej, kosztem limitów |
| AniList: jedno zapytanie na 2 s | API bywa ograniczone do 30 na minutę | szybciej, z ryzykiem blokady |
| Obsada tylko z TMDB; z innych wtyczek jako dane dodatkowe | te same osoby miałyby po dwa wpisy | łączenie osób po ID |
| „Part 2" i „Cour 2" w AniList nie liczą się jako nowy sezon | na dysku to zwykle ten sam sezon | ręczny wybór |
| Szukanie po tytule w aniDB niezrobione | wymaga spisu tytułów pobieranego codziennie | osobne zadanie |
| Pełny audyt poza repozytorium | repozytorium jest publiczne, a poprawki niescalone | wpisać po scaleniu |
| Dane dodatkowe serialu przy pierwszym odcinku | tabela z zadania wskazuje na pozycję, nie na serial | osobna kolumna `series_id` |
| Testy sieciowe wymagają prawdziwych obrazków (`tools/fixmatch_smoke.py`, `phase21_smoke.py`) | serwer nie przyjmuje już udawanych plików JPEG | |

## Zmiany niezamówione

- CI serwera i wtyczek najpierw szuka gałęzi o tej samej nazwie w drugim repozytorium. Bez tego powiązane zmiany nigdy
  nie przeszłyby testów przed scaleniem.
- TheTVDB przyjmuje klucz z PIN-em (`klucz:PIN`).
- README wszystkich wtyczek napisane od nowa, z warunkami dostawców.

## Czego nie sprawdzono

- Prawdziwych usług: nie mam kluczy. Kształt odpowiedzi pochodzi z dokumentacji; niepewne miejsca są wypisane na końcu
  `docs/WTYCZKI_STAN.md`.
- Limitów dostawców w praktyce i odświeżania dużej biblioteki.
- Wyglądu nowych części panelu w przeglądarce; sprawdzone są testami komponentów.
- `cargo fmt`: wtyczki i nowe pliki serwera są sformatowane. Reszta serwera nie była sformatowana już wcześniej i nie
  została ruszona, żeby nie robić konfliktów z Fazą 49.

## Jak sprawdzić ręcznie

1. Serial z kilkoma sezonami: strona serialu powinna pokazać różne okładki sezonów.
2. Edytor sezonu → „Wybierz z wtyczek" → wybrać okładkę → odświeżyć metadane → okładka zostaje.
3. Panel → Wtyczki → ustawienia TMDB → „Testuj połączenie", także z błędnym kluczem.
4. Edytor metadanych → „Dane z wtyczek".

## Co dalej

1. Oceny z OMDb i „Polecane, które masz" na stronie tytułu.
2. Następny odcinek na stronie serialu.
3. Szukanie po tytule w aniDB.
4. Muzyka: rodzaje wykonawca i album w `lisek-plugin-api`, potem TheAudioDB.
