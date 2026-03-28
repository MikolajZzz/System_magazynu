# Warehouse Management System

Aplikacja desktopowa do zarządzania magazynem, napisana w Javie z interfejsem JavaFX. Projekt obejmuje obsługę kont użytkowników, podgląd stanów magazynowych oraz funkcje dla pracowników.

## Funkcje

- **Użytkownicy** — logowanie, rejestracja, zmiana hasła i danych logowania.
- **Magazyn** — wolna przestrzeń, dostawy, stany magazynowe.
- **Panel pracownika** — menu i operacje na przechowywanych towarach.
- **Baza danych** — SQLite do trwałego zapisu danych (plik tworzony przy pierwszym uruchomieniu w katalogu roboczym aplikacji).
- **Interfejs** — widoki FXML, style CSS, biblioteki BootstrapFX i ControlsFX.

## Technologie

| Obszar | Wersja / narzędzie |
|--------|-------------------|
| Java | 23 |
| JavaFX | 17.0.6 |
| Maven | (wrapper: `mvnw` / `mvnw.cmd`) |
| SQLite | przez `sqlite-jdbc` |

Dodatkowo: ControlsFX, FormsFX, Ikonli, BootstrapFX.

## Wymagania

- JDK 23 (lub zgodny z ustawieniami w `pom.xml`)
- Maven — opcjonalnie; w repozytorium jest wrapper Mavena

## Instalacja i uruchomienie

Repozytorium zawiera moduł Maven w podkatalogu `Warehouse`. Przejdź do niego przed komendami:

```bash
cd Warehouse
```

Zbuduj projekt:

```bash
# Linux / macOS
./mvnw clean install

# Windows (PowerShell / CMD)
mvnw.cmd clean install
```

Uruchom aplikację:

```bash
# Linux / macOS
./mvnw javafx:run

# Windows
mvnw.cmd javafx:run
```

IntelliJ IDEA: otwórz katalog `Warehouse` w IntelliJ IDEA i uruchom klasę `com.example.demo1.ProjectApplication`.

## Struktura projektu (moduł `Warehouse`)

- `src/main/java/com/example/demo1` — kontrolery (MVC), punkt wejścia aplikacji.
- `src/main/java/data_base` — połączenie z bazą i warstwa dostępu do danych.
- `src/main/resources` — pliki FXML, CSS, grafiki.
