# Podstawowa konfiguracja WordPressa (etap 0 budowy)

Wg lekcji BNS: „Zapoznanie się z kokpitem + wstępne ustawienia strony”, „Instalacja oraz konfiguracja
motywu”, „Instalacja wtyczek + MUST HAVE każdej strony”. Robisz to raz, na świeżej instalacji, ZANIM
zaczniesz budować. Jeśli coś jest już ustawione — zostaw. Na końcu wypisz, co zastałeś i co zmieniłeś.

## 1. Ustawienia
1. **Ustawienia → Bezpośrednie odnośniki**: „Nazwa wpisu” → Zapisz zmiany (adresy typu `/o-nas`).
2. **Wtyczki**: usuń Akismet Anti-Spam i Hello Dolly.
3. **Komentarze**: wyłącz (Ustawienia → Dyskusja).
4. **Ustawienia → Ogólne**: nazwa witryny i slogan z briefu. Reszta bez zmian (e-mail, data, język, strefa).

## 2. Motyw: Astra
1. Wygląd → Motywy → Dodaj nowy motyw → wyszukaj „Astra” (dokładnie ten, nie podobne) → Instaluj → Włącz.
2. **Astra Pro** to wtyczka z pliku `astra-addon.zip` (baza wtyczek BNS). Jeśli nie jest zainstalowana —
   poproś użytkownika o wgranie pliku (Wtyczki → Dodaj wtyczkę → Wyślij wtyczkę na serwer), potem włącz.
3. Wygląd → Dostosuj → **Globalne → Typografia**: krój nagłówków i krój body ze specyfikacji designu
   (maksymalnie DWIE czcionki na stronie; nagłówki grubość 600). Rozmiarów H1–H6 tu nie ruszasz.
4. **Globalne → Kolory**: akcent = kolor wyróżniający ze specyfikacji; odnośniki = akcent, po najechaniu
   ciemniejszy odcień akcentu; nagłówki i tekst body = kolor tekstu ze specyfikacji; obramowania bez zmian.
5. **Tożsamość witryny**: ikona witryny (i logo), jeśli klient dostarczył; jeśli nie — wpis do braków.
6. Opublikuj zmiany.

W Dostosuj NIE ruszasz: Nagłówek, Stopka, Menu, Widgety, Rodzaje wpisu, Okruszki, Panel boczny,
Dodatkowy CSS — nagłówek i stopkę budujesz w Elementorze, menu w innym miejscu.
„Ustawienia strony głównej” (strona statyczna zamiast najnowszych wpisów) ustawiasz dopiero, gdy
strona główna jest zbudowana.

## 3. Wtyczki — stały zestaw BNS
Najpierw porównaj z tym, co jest zainstalowane, i z narzędziami potwierdzonymi na starcie projektu.

| Wtyczka | Skąd | Uwaga |
|---|---|---|
| Elementor | katalog WordPressa | włącz |
| Ultimate Addons for Elementor (dawniej Elementor Header & Footer Builder) | katalog | włącz; nagłówek i stopka ZAWSZE tutaj (`naglowek-stopka-finisz.md`) |
| Essential Addons for Elementor | katalog | włącz; dodatkowe widżety |
| Converter for Media | katalog | włącz od razu; optymalizacja zdjęć |
| LiteSpeed Cache | katalog | zainstaluj, ale **NIE włączaj** — włącza się na samym końcu, przy optymalizacji szybkości |
| Elementor Pro | plik z bazy wtyczek BNS | wgrywa użytkownik, Ty włączasz |
| WPForms Pro | plik z bazy wtyczek BNS | wgrywa użytkownik, Ty włączasz; WSZYSTKIE formularze robisz w WPForms |

Zasady:
- Każdy kreator / konfigurator, który wyskoczy po włączeniu wtyczki — pomiń („Wyjdź z konfiguracji”).
- Nie instalujesz niczego na zapas. Jeśli strona wymaga dodatkowej wtyczki (np. rezerwacje, mapa,
  wielojęzyczność) — ZAPYTAJ użytkownika z opcjami, zanim zainstalujesz.
- Plików płatnych wtyczek nie pobierasz sam. Poproś użytkownika JEDNYM komunikatem: „Wgraj proszę z bazy
  wtyczek BNS: Elementor Pro, WPForms Pro, Astra Pro (astra-addon.zip) — Wtyczki → Dodaj wtyczkę →
  Wyślij wtyczkę na serwer. Daj znać, gdy gotowe, a ja je włączę i pójdę dalej.” W tym czasie rób to,
  co nie wymaga tych wtyczek.
- Elementor → Funkcje: Flexbox Container włączony.

## 4. Strony
Utwórz podstrony ze struktury jako szkice (najczęściej: Strona główna, O nas, Oferta, Realizacje/Galeria,
Kontakt) oraz **Politykę prywatności** — wymagana na każdej stronie; pustą stronę tworzysz Ty, treść wkleja użytkownik (`polityka-prywatnosci.md`).

## Czego NIE ruszasz
- **Aktualizacje**: nie aktualizujesz WordPressa, wtyczek ani motywów, nawet gdy kokpit to proponuje.
- **Narzędzia**; **Ustawienia → Pisanie i Czytanie**.
