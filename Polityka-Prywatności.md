# Polityka prywatności – Słownik jako Wygaszacz Ekranu

Obowiązuje od 10 listopada 2026 r.

## W skrócie

- Wtyczka **nie zbiera danych osobowych**: nie zna Twojego imienia, adresu e-mail, lokalizacji ani niczego, co pozwalałoby Cię rozpoznać.
- Wtyczka **niczego nie wysyła do internetu**. Nie ma własnego serwera, nie używa statystyk, reklam ani narzędzi śledzących.
- Wszystko, co wtyczka zapisuje, zostaje **w Twojej przeglądarce**.
- Wtyczka **nie jest przedsięwzięciem komercyjnym**. Nikomu niczego nie sprzedaje ani nie przekazuje.

## Co wtyczka sprawdza

Żeby wiedzieć, kiedy pokazać wygaszacz, wtyczka sprawdza, **czy korzystasz z przeglądarki**: czy klikasz, przewijasz stronę, naciskasz klawisz albo poruszasz myszą. Sprawdza też, czy na karcie gra film i czy strona jest na pełnym ekranie, żeby wtedy nie przeszkadzać.

Wtyczka **nie zapisuje**, gdzie kliknąłeś, co napisałeś ani jakie klawisze nacisnąłeś. Zapamiętuje tylko **chwilę ostatniej aktywności**, i to wyłącznie do czasu zamknięcia przeglądarki.

Wtyczka **nie czyta treści stron**, które oglądasz: tekstów, zdjęć, formularzy ani haseł. Nie zapisuje też, jakie strony odwiedzasz. Na stronach jedynie wyświetla wygaszacz, gdy przyjdzie na niego czas.

## Co wtyczka zapisuje w przeglądarce

| Co | Po co |
|---|---|
| Twoje ustawienia, np. po ilu minutach pokazać wygaszacz, styl, liczba słów dziennie | żeby wtyczka działała tak, jak ją ustawiłeś |
| Dzisiejsze słowa, słowa już pokazane i archiwum słów z ostatniego roku | żeby to samo słowo nie wracało w kolejnych dniach |
| Chwilę ostatniej aktywności | żeby odmierzać czas do pokazania wygaszacza |

Jeśli w przeglądarce masz włączoną synchronizację (np. zalogowane konto Google w Chrome albo konto Firefox), przeglądarka może przenosić **same ustawienia wtyczki** między Twoimi komputerami. Robi to mechanizm synchronizacji przeglądarki, a nie wtyczka. Ustawienia nie zawierają żadnych danych osobowych.

## Linki do słowników w internecie

Gdy szukanego słowa nie ma w słowniku wtyczki, wyszukiwarka podpowiada linki do słowników w internecie (SJP PWN, Wikisłownik, Wiktionary). Jeśli w któryś klikniesz, otworzy się zwykła strona tego słownika z wpisanym słowem. Od tej chwili obowiązują zasady prywatności tamtej strony. Bez Twojego kliknięcia wtyczka nie łączy się z żadną stroną.

## Uprawnienia, o które prosi wtyczka

- **Dostęp do stron**: żeby rozpoznać, czy korzystasz z przeglądarki, i pokazać wygaszacz na karcie, której używasz.
- **Zapisywanie danych**: na ustawienia i słowa opisane wyżej.
- **Uruchamianie na otwartych kartach**: żeby wygaszacz działał od razu po instalacji także w kartach otwartych wcześniej.
- **Informacja o przejściu na nową stronę**: wpisanie adresu albo odświeżenie strony liczy się jako aktywność. Wtyczka sprawdza wtedy tylko, że takie przejście nastąpiło, i nie zapisuje adresu strony.

## Jak usunąć dane

Odinstaluj wtyczkę. Przeglądarka usunie wtedy wszystko, co wtyczka w niej zapisała. Same słowa możesz też wylosować od nowa w ustawieniach wtyczki, na karcie **Słownik**.

## Zmiany tej polityki

Jeśli wtyczka zacznie działać inaczej, niż tu opisano, zaktualizuję tę stronę i zmienię datę na górze.

## Kontakt

Pytania możesz zadać w [repozytorium wtyczki na GitHubie](https://github.com/TRVLD/Slownik-jako-Wygaszacz-MV3/issues).

---

## Oprogramowanie

Rozszerzenie powstało na podstawie wtyczki GNOME we współpracy z Claude (Claude Opus 5.5, Anthropic), asystentem AI, który napisał kod. Pomysł, wymagania i decyzje projektowe pochodzą od autora.

## Bez gwarancji

Rozszerzenie jest udostępniane „tak jak jest”, bez gwarancji. Autor nie odpowiada za błędy ani szkody wynikłe z jego użycia. Słownik polski zawiera 101 761 słów, a angielski 67 483. Część słów uznawanych za wulgarne w języku polskim została odfiltrowana. Niestety nie wszystkie. Mimo starań niektóre słowa mogły też wymknąć się z objęć reformy ortografii obowiązującej od 1 stycznia 2026 r.

## Autor

Właściciel rozwiązania: M.T. Jaroszek. Licencja: [EUPL 1.2](https://eupl.eu/1.2/pl/).