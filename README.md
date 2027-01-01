# search

Biblioteka w języku [Sowa](https://github.com/sowalang/sowa): wyszukuje w tekstach. Zna polską odmianę, poprawia literówki i układa wyniki od najtrafniejszego.

**Wersje 0.x są próbne.** Funkcje i typy mogą się zmienić w każdej wersji.

```sh
sowa add https://github.com/sowalang/search
```

```
articles = [
  search.Document(id: "koty", title: "Koty", text: "Kot śpi cały dzień, a w nocy poluje na myszy."),
  search.Document(id: "psy", title: "Psy", text: "Pies pilnuje domu i goni kota sąsiada.")]
index = search.build(articles)

search.find(index, "kotami", 10)                 // ["koty", "psy"]
search.find(index, "\"kota sąsiada\" -mysz", 10)  // ["psy"]
```

Wszystko, co biblioteka udostępnia, stoi w [src/search.sowa](src/search.sowa). Reszta plików to kod ([impl/](impl/)) i testy ([tests/](tests/)).

- `build` czyta wszystkie dokumenty i robi z nich indeks.
- `find` zwraca `id` pasujących dokumentów, od najtrafniejszego.
- `excerpt` wybiera fragment tekstu do pokazania pod wynikiem i mówi, które słowa zaznaczyć.

Biblioteka ma same czyste funkcje. Nie czyta plików i nie łączy się z siecią.

## Jak szuka

- **Najpierw dokumenty ze wszystkimi słowami**, potem z częścią. Rzadkie słowo znaczy więcej niż częste, a słowo w tytule więcej niż w treści. Najwyżej są dokumenty, które mają w tytule wszystkie szukane słowa.
- **Odmiana, wielkość liter i polskie znaki nie mają znaczenia.** „Żółwia” i „zolw” znajdują to samo.
- **Literówka.** Gdy słowa nie ma w żadnym dokumencie, biblioteka szuka najczęstszego słowa, które różni się jedną literą: dodaną, brakującą, inną albo zamienioną z sąsiednią. Słów krótszych niż 4 litery i liczb nie poprawia.
- **Cudzysłów** szuka słów obok siebie: `"teoria względności"`. Może być też polski: `„teoria względności”`.
- **Minus** wyklucza słowo albo całą frazę: `wojna -światowa`, `fizyka -"teoria względności"`.
- Słowa takie jak „w” i „na” liczą się tylko w cudzysłowie albo gdy w zapytaniu nie ma innych.

## W serwerze

Indeks buduje się raz, przed `web.serve`:

```
fn main(web: Server)
  index = search.build(articles())
  web.serve(req => answer(index, req))
```

Indeksu nie da się zmienić. Gdy zmienią się dokumenty, trzeba zbudować go od nowa, czyli uruchomić serwer ponownie.

## Szybkość i trafność

Zmierzone na 67 970 artykułach z polskiej Wikipedii (415 MB) i komputerze Apple M3 Ultra. Biblioteka używa jednego rdzenia.

| | |
|---|---|
| Budowa indeksu | ok. 10 s |
| Pamięć programu razem z artykułami | 2,8 GB |
| Jedno zapytanie, średnio | 0,02 ms |
| Jedno zapytanie z samych częstych słów, średnio | 0,17 ms |
| Jedno zapytanie z literówką, średnio | 0,21 ms |

Trafność: zapytania to 1000 losowych tytułów artykułów, po 2–5 słów, a dobry wynik to ten artykuł.

| Zapytanie | Pierwszy wynik | Pierwsza dziesiątka |
|---|---|---|
| tytuł | 97,3% | 98,7% |
| tytuł w innej formie gramatycznej | 83,8% | 92,6% |
| tytuł z literówką | 84,3% | 91,0% |

## Ograniczenia

- Dokumenty i indeks są w pamięci. Na każdy 1 MB tekstu potrzeba jej ok. 7 MB.
- Najwyżej 16 milionów dokumentów i 16 milionów różnych słów. W zapytaniu liczą się 64 pierwsze słowa.
- Odmianę zna tylko polską. Słowa w innych językach trzeba wpisać w tej samej formie, choć czasem pasuje też inna.
- Tekst bez odstępów, np. chiński albo japoński, to dla niej jedno długie słowo.
- Nie zna synonimów: „auto” nie znajdzie „samochodu”.

## Skąd są reguły odmiany

Końcówki i wyjątki w [impl/search.impl.sowa](impl/search.impl.sowa) są wyliczone ze słownika odmian [sjp.pl](https://sjp.pl) (licencja [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.pl)) i z częstości słów w polskiej Wikipedii.

## Zmiany w bibliotece

```sh
sowa check
sowa test
sowa review --base main
```

Wynik tych poleceń wklej do opisu PR. Resztę opisu, czyli co ma przejrzeć człowiek, tłumaczy [Opis PR w Sowie](https://github.com/sowalang/sowa/blob/main/docs/pull-requests.md).

Wersja to tag `vX.Y.Z`. Wydanego tagu się nie przesuwa: programy mają w `sowa.toml` hash plików i odrzucą inną treść. Poprawka to zawsze nowa wersja.

## Licencja

[MIT](LICENSE)
