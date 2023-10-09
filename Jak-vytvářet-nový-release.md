# Nový release
1. upravit 2 řádky android/app/build.gradle:
```
        versionCode 156
        versionName '1.2.0'
```
2. kompilovat a nahrát 4 apks
```
flutter build apk
flutter build apk --split-per-abi
```
3. nahrát ```release-notes.md``` příklad:
```
* Přidána statistika, kolikrát uživatel objednal jídlo
* Opraven problém s aktualizací apk
```
3. vytvořit samotný release podle předlohy:
# Předloha
```
Krátký popis

Podporované jídelny:
škola/instituce -> jídelna
trebesin.cz -> jidelna.trebesin.cz

# Instalace
1. Stáhněte si soubor apk (je potřeba nový link)
2. Otevřete tento soubor
3. Zvolte nainstalovat
4. Pokud vyskočí play protect klikněte na "install anyway" nebo "i přesto nainstalovat"

Nyní můžete používat aplikaci autojídelny
```