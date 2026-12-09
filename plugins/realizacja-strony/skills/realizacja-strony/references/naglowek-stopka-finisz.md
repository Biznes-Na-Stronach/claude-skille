# Nagłówek, stopka i finisz projektu

## Nagłówek i stopka — ZAWSZE w Ultimate Addons for Elementor
(dawniej Elementor Header & Footer Builder; nie w Dostosuj motywu i nie w Kreatorze motywu Elementora Pro)

1. Menu: Wygląd → Menu → utwórz „Menu główne” z podstron ze struktury, w kolejności ze specyfikacji.
2. W kokpicie otwórz kreator nagłówków i stopek z Ultimate Addons → Dodaj nowy.
   - Typ szablonu: **Nagłówek**; wyświetlaj na: **Cała witryna**; role: wszyscy. Opublikuj → Edytuj w Elementorze.
   - Drugi szablon, typ **Stopka**, te same reguły wyświetlania.
3. Nagłówek: logo (lewa), menu nawigacji (widżet z Ultimate Addons), przycisk głównej akcji (prawa) —
   to samo brzmienie co na stronie.
4. Stopka: wg specyfikacji (dane kontaktowe, linki, godziny, Polityka prywatności, © rok i nazwa).

Wymagania, które sprawdzasz zrzutem ekranu:
- nagłówek i stopka widoczne na KAŻDEJ podstronie (otwórz co najmniej dwie),
- telefon i tablet: menu zwija się do „hamburgera”, otwiera się i zamyka, linki działają,
  logo i przycisk nie nachodzą na siebie, nic nie wychodzi poza ekran,
- wszystkie pozycje menu prowadzą do właściwych podstron.

## Publikacja
Na adresie roboczym (subdomena wykonawcy) publikujesz od razu, bez pytania: stronę, nagłówek, stopkę, i ustawiasz
stronę główną. Na domenie klienta, na której działa już inna strona, nic nie publikujesz bez zgody użytkownika.

## Finisz (po akceptacji strony przez użytkownika)
1. **Strona główna**: Wygląd → Dostosuj (Astra) → Ustawienia strony głównej → „Statyczna strona”,
   strona domowa = Strona główna → Opublikuj. Robisz to SAM, zawsze; potem otwórz adres roboczy bez
   żadnej ścieżki i sprawdź, że wyświetla się zbudowana strona, a nie lista wpisów.
2. Formularz WPForms: wyślij testową wiadomość i potwierdź z użytkownikiem, że doszła.
3. **Optymalizacja szybkości**: włącz LiteSpeed Cache (do tej pory był wyłączony). Zakres zależy od
   odpowiedzi użytkownika na pytanie z opcjami:
   - „Zrób podstawową optymalizację” → włącz pamięć podręczną na ustawieniach domyślnych, nic agresywnego
     (bez łączenia i opóźniania skryptów); po włączeniu otwórz stronę główną i dwie podstrony w oknie
     prywatnym i sprawdź, czy nic się nie rozjechało; jeśli tak — cofnij ostatnią zmianę.
   - „Zrobię sam wg lekcji z kursu” → tylko przypomnij, że LiteSpeed Cache jest zainstalowany i wyłączony.
   Zawsze napisz użytkownikowi wprost, co zostało zrobione, a co zostaje po jego stronie.
4. Converter for Media: uruchom konwersję istniejących zdjęć.
5. **Lista „Zostało po Twojej stronie”** — ZAWSZE kończysz nią projekt, w rozmowie i w Karcie projektu.
   Konkretnie, punkt po punkcie, z miejscem, gdzie to zrobić. Typowo:
   - wklej politykę prywatności z generatora CyberFox na stronę „Polityka prywatności”,
   - optymalizacja szybkości (jeśli użytkownik robi ją sam): LiteSpeed Cache jest zainstalowany i wyłączony,
   - podmień zdjęcia poglądowe na zdjęcia klienta: [lista „do podmiany” z kroku 7 i 8],
   - sprawdź z klientem wartości z listy „Do sprawdzenia przed publikacją”: [lista miejsc],
   - logo i ikona witryny, jeśli ich nie było,
   - sprawdź formularz: czy wiadomość testowa doszła na skrzynkę klienta,
   - przenosiny na domenę klienta.
   Niczego z tej listy nie przemilczaj i nie pisz „strona gotowa”, dopóki lista nie jest pusta.
