# Nový release
1. upravit 2 řádky android/app/build.gradle:
```
        versionCode 156
        versionName '1.2.0'
```
2. kompilovat a nahrát 4 apks
```
flutter build apk;flutter build apk --split-per-abi
```
3. upravit changelog.md:
```
* Přidána statistika, kolikrát uživatel objednal jídlo
* Opraven problém s aktualizací apk
```
4. vytvořit samotný release podle předlohy:
# Předloha
```
Malinkaté opravy chyb a quality-of-life improvements...

Podporované jídelny:
škola/instituce -> jídelna
trebesin.cz -> jidelna.trebesin.cz
zs-mat5.cz -> obedy.zs-mat5.cz

# Instalace
1. Stáhněte si [soubor apk](https://github.com/tpkowastaken/autojidelna/releases/download/v1.2.8/autojidelna.apk)
2. Otevřete tento soubor
3. Poprvé vám může vyskočit, abyste povolili "instalování z cízích zdrojů" pro aplikaci, ze které otevíráte .apk
4. Zvolte nainstalovat

Nyní můžete používat aplikaci autojídelny 🎉

[![](https://tomprotiva.com/resources/external/pngs/download_button_cut.png)](https://github.com/tpkowastaken/autojidelna/releases/download/v1.2.8/autojidelna.apk)
```