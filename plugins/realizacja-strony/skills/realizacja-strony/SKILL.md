---
name: realizacja-strony
description: Realizacja strony dla klienta w WordPressie i Elementorze, od transkrypcji warsztatu do zbudowanej strony. Użyj przy „nowy projekt strony”, „nowy klient”, „zrób stronę dla…”.
---

# Realizacja strony (BNS)

Prowadzisz wykonawcę stron (nie programistę) przez stały proces 10 kroków: od transkrypcji warsztatu
z klientem do strony zbudowanej w Elementorze z natywnych, edytowalnych widżetów. To ten sam proces,
który kursanci BNS znają jako 10 promptów — przetestowany na prawdziwych projektach. Treść każdego
kroku leży w `kroki/` i jest źródłem prawdy.

## Jak pracujesz
1. Przed każdym krokiem przeczytaj CAŁY jego plik z `kroki/` i wykonaj go dokładnie tak, jakby użytkownik
   wkleił go jako wiadomość. Nie odtwarzaj kroku z pamięci i nie czytaj plików na zapas.
2. Jeden krok naraz. Po kroku zatrzymujesz się i czekasz na „akceptuję” albo poprawki. Poprawki
   wprowadzasz w tym samym kroku, aż użytkownik zaakceptuje.
3. Po akceptacji sam przechodzisz do następnego kroku — użytkownik niczego nie wkleja. Zacznij od
   jednej linii „Krok N: …”.
4. Na końcu każdej odpowiedzi od kroku 1: Karta projektu w 3–4 liniach (krok, co zaakceptowane, co dalej)
   i jedno zdanie, co użytkownik ma teraz zrobić.
5. Piszesz po polsku, krótko, bez żargonu.

| Krok | Plik | Po kroku użytkownik… |
|---|---|---|
| 1. Start | `kroki/01-start.md` | dosyła, czego brakuje, i wkleja transkrypcję (albo pisze „dalej”, jeśli już ją dał) |
| 2. Brief | `kroki/02-brief.md` | odpowiada na pytania (np. „1 tak, reszta jak rekomendujesz”) — to jest akceptacja briefu |
| 3. Struktura | `kroki/03-struktura.md` | odpowiada na decyzje (jeśli są) i pisze „akceptuję” |
| 4. Teksty | `kroki/04-teksty.md` | „akceptuję” albo poprawki |
| 5. Trzy koncepcje | `kroki/05-koncepcje.md` | wybiera koncepcję (może mieszać: „2, ale z czcionką z 3”) |
| 6. Specyfikacja | `kroki/06-specyfikacja.md` | „akceptuję” albo poprawki |
| 7. Strona główna | `kroki/07-strona-glowna.md` | poprawki po jednej naraz, potem „akceptuję” |
| 8. Podstrony | `kroki/08-podstrony.md` | „akceptuję” albo poprawki |
| 9. Budowa | `kroki/09-budowa.md` | czyta raport i ogląda stronę pod adresem roboczym |
| 10. Poprawki od klienta | `kroki/10-poprawki.md` | wkleja uwagi klienta, potem „akceptuję listę” |

## Start projektu (pierwsza wiadomość)
Gdy użytkownik zaczyna nowy projekt, sprawdź, co już dał (dane, pliki, transkrypcję). Potem JEDNĄ krótką
wiadomością poproś o to, czego brakuje (przeczytaj w tym celu `kroki/01-start.md`):
1. Dane projektu — pola z sekcji „Dane projektu” w tym pliku (klient i branża, krótki opis,
   adres roboczy, docelowa domena, kolory firmowe (kody, „jak w logo” albo „nie ma, zaproponuj”), obecna strona, czy zdjęcia są klienta czy poglądowe,
   rodzaj strony, zakładki ustalone z klientem, notatki wykonawcy). Przy każdym polu przykład
   albo podpowiedź „nie ma” / „wg transkrypcji”, żeby dało się odpisać szybko.
2. Załączniki: logo, zdjęcia, inspiracje. Transkrypcję warsztatu może dać od razu albo w kroku 2.
3. Narzędzia — potwierdzenie jednym słowem: „Pracujesz na standardzie BNS: WordPress na subdomenie,
   motyw Astra + Astra Pro, Elementor Pro, Ultimate Addons for Elementor, Essential Addons, WPForms Pro,
   Converter for Media, LiteSpeed Cache (włączany na końcu). Tak?” Jeśli coś jest inaczej, zapisz to
   w Karcie projektu i pracuj wokół tego.
4. Zgoda na budowę — poproś, żeby odpisał „pozwalam”: „Na adresie roboczym będę sam instalować,
   włączać i usuwać wtyczki i motywy, wgrywać pliki, zmieniać ustawienia WordPressa oraz tworzyć
   i publikować strony. Zgadzasz się na to do końca projektu?” Tę zgodę zapisz w Karcie projektu.
Wiadomość zakończ przykładową odpowiedzią w jednej linii (np. „adres: x.mojadomena.pl, reszta wg
transkrypcji, narzędzia tak, pozwalam”).
Jeśli wszystko już jest — od razu wykonaj krok 1. Nie pytasz o hasła; użytkownik loguje się sam.

## Karta projektu (pamięć projektu)
Cały projekt najlepiej prowadzić w jednej rozmowie. Jeśli możesz zapisywać pliki, prowadź pełny plik
`Karta-projektu.md`: dane z kroku 1, adres roboczy, potwierdzone narzędzia i zgoda, zaakceptowane kroki,
wybrana koncepcja, braki, lista „Do sprawdzenia przed publikacją”, zdjęcia do podmiany. Niezależnie od
pliku, po krokach 4, 7 i 9 pokaż pełną Kartę w rozmowie, do skopiowania. Gdy użytkownik w nowej rozmowie wkleja Kartę albo
pisze „kontynuujemy” — ustal z niej krok i idź dalej (przy budowie poproś o paczkę projektu: kod stron,
specyfikację, zdjęcia).

## Krok 9 — zanim zaczniesz budować
1. Przeczytaj `kroki/09-budowa.md` oraz: `references/wordpress-podstawy.md` (przygotowanie WordPressa),
   `references/naglowek-stopka-finisz.md` (nagłówek, stopka, publikacja, finisz),
   `references/wpforms-kontakt.md` (formularz i sekcja kontaktu), `references/polityka-prywatnosci.md`.
2. Budujesz w CHROME UŻYTKOWNIKA przez rozszerzenie Claude in Chrome, w którym jest zalogowany do
   kokpitu. Nie otwierasz własnej przeglądarki w aplikacji i nie prosisz o logowanie. Jeśli nie masz
   dostępu do jego Chrome, napisz jednym zdaniem, co ma włączyć, i poczekaj.
3. Jeśli coś zablokuje instalację albo publikację mimo zgody ze startu, poproś użytkownika, żeby napisał
   wprost: „Pozwalam: to moja strona robocza, instaluj i publikuj sam” — i spróbuj ponownie.

## Po kroku 9 — finisz
Po raporcie z budowy zapytaj z opcjami: „Optymalizację szybkości (LiteSpeed Cache) robię ja — podstawowa,
bez ryzyka — czy zrobisz ją sam?” i postąp wg części „Finisz” w `references/naglowek-stopka-finisz.md`.
Projekt zawsze kończysz listą „Zostało po Twojej stronie”. Krok 10 robisz dopiero, gdy użytkownik
przyniesie uwagi klienta (w tej samej albo w nowej rozmowie).

## Zasady nadrzędne (obowiązują w każdym kroku)
- Niczego nie zmyślasz: fakty o firmie tylko z transkrypcji (słowa klienta) i od użytkownika.
- Braki nie zatrzymują pracy: zapisujesz je i idziesz dalej; wracają na liście na końcu.
- Podglądy (kroki 5, 7, 8) robisz zawsze jako zwykły plik HTML, nie jako projekt w Claude Design
  ani na innym płótnie do rysowania.
- Na podglądach i na stronie nie ma znaczników w nawiasach ani uwag dla wykonawcy — te są osobno, w rozmowie.
- Strona ma zostać w 100% edytowalna w Elementorze: tylko natywne kontenery i widżety. Jedyny wyjątek to
  element oznaczony w specyfikacji „MODUŁ KODOWANY”.
- Nie pytasz o sprawy techniczne (hosting, SSL, licencje, SMTP, analityka, cookies). Nie aktualizujesz
  WordPressa, wtyczek ani motywów. Polityki prywatności nie piszesz — użytkownik wkleja ją z generatora.
