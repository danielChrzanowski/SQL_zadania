# SQL dla przyszłego analityka

Praktyczny kurs SQL od zera do poziomu mid, na danych fikcyjnego sklepu internetowego (lata 2023–2024).
**13 lekcji · 61 zadań w lekcjach · 43 ćwiczenia dodatkowe · studium przypadku**

## Co jest w folderze

| Plik | Zawartość |
|---|---|
| `0_Wprowadzenie_i_przygotowanie.pdf` | **Zacznij tutaj.** Instalacja programu, otwarcie bazy, pierwsze zapytanie, opis tabel i definicje |
| `1_Lekcje_i_zadania.pdf` | 13 lekcji: najpierw teoria, potem zadania (podpowiedzi na końcu pliku) |
| `2_Rozwiazania.pdf` | Rozwiązania zadań z lekcji z wyjaśnieniami i oczekiwanymi wynikami |
| `3_Zadania_do_cwiczen.pdf` | 43 ćwiczenia, studium przypadku i klucz kontrolny do samosprawdzenia |
| `4_Rozwiazania_cwiczen.pdf` | Rozwiązania ćwiczeń z wyjaśnieniami i przykładowe podejście do studium przypadku |
| `sklep.db` | Gotowa baza danych SQLite |
| `sklep.sql` | Skrypt, który tworzy tę samą bazę od zera |

## Jak zacząć

1. Zainstaluj darmowy program **DB Browser for SQLite** ([sqlitebrowser.org](https://sqlitebrowser.org)).
2. Zrób kopię pliku `sklep.db` – na wypadek, gdybyś coś zmienił w bazie.
3. Otwórz `sklep.db` w programie (**Open Database**) i przejdź do zakładki **Execute SQL**.
4. Przeczytaj plik 0, a potem przerabiaj lekcje po kolei.

Szczegółowa instrukcja krok po kroku jest w pliku `0_Wprowadzenie_i_przygotowanie.pdf`.

## Jak się uczyć

- Każde zadanie najpierw rozwiąż sam, dopiero potem porównaj z rozwiązaniem.
- Po każdym bloku lekcji zrób odpowiednią sekcję ćwiczeń z pliku 3 i sprawdź się kluczem kontrolnym.
- Na koniec przygotuj raport ze studium przypadku – to dobry materiał do portfolio.

## Najważniejsze definicje

- **Przychód** = `SUM(ilosc * cena_jednostkowa)` z zamówień o statusie innym niż `anulowane` i `zwrocone`.
- **„Dziś”** = `2024-12-31` (ostatni dzień danych).

Zapytania napisano w dialekcie **SQLite**. Tam, gdzie inne bazy (PostgreSQL, MySQL, SQL Server) mają inną składnię, lekcje podają odpowiedniki.

> Wszystkie osoby i dane w bazie są zmyślone.
