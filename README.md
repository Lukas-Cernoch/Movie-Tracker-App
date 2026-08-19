# 🎬 Movie Tracker App

Android aplikace napsaná v **Kotlin** s využitím **Jetpack Compose**, která přes veřejné filmové API stahuje přehled nových a populárních filmů, zobrazuje jejich hodnocení, popis a datum vydání.

## ✨ Funkce

- **Vyhledávání filmů** — fulltextové hledání podle názvu s okamžitým zobrazením výsledků
- **Přehled filmů v mřížce** — poster, název a hodnocení každého filmu
- **Řazení podle hodnocení** — možnost seřadit výsledky (Sort by Rating)
- **Detail filmu** — plakát, hodnocení, datum vydání a popis děje
- **Přidání do oblíbených** — tlačítko Add to Favourites u detailu filmu

## 🖥️ Ukázka aplikace

**Hlavní obrazovka — přehled filmů**
![Hlavní obrazovka](movietracker-screenshots/hlavni-obrazovka.jpg)

**Vyhledávání filmů**
![Vyhledávání](movietracker-screenshots/vyhledavani-filmu.jpg)

**Detail filmu**
![Detail filmu](movietracker-screenshots/detail-filmu.jpg)

## 🛠️ Použité technologie

| Technologie | Účel |
|---|---|
| Kotlin | hlavní programovací jazyk |
| Jetpack Compose | deklarativní tvorba uživatelského rozhraní |
| Gradle (Kotlin DSL) | build systém |
| Movie API (TMDB) | zdroj dat o filmech — hodnocení, popisy, plakáty |

## 🚀 Spuštění projektu

### Požadavky
- Android Studio (aktuální verze)
- Android SDK
- Vlastní API klíč k použitému filmovému API

### Postup
1. Naklonujte repozitář:
   ```bash
   git clone https://github.com/Lukas-Cernoch/Movie-Tracker-App.git
   ```
2. Otevřete projekt v Android Studiu a počkejte na synchronizaci Gradle.
3. Do souboru `local.properties` v kořeni projektu přidejte vlastní API klíč (soubor je záměrně mimo repozitář kvůli bezpečnosti):
   ```properties
   API_KEY=váš_api_klíč
   ```
4. Spusťte aplikaci na emulátoru nebo fyzickém zařízení.

## 👤 Autor

**Lukáš Černoch**
[GitHub](https://github.com/Lukas-Cernoch)
