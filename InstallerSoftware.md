# Lektion 1: Installer Software

## Installation

Følgende programmer skal installeres for at kunne komme igang med wwwskole.

Følg linket til hver af disse og følg installationsvejledningen til windows, mac eller linux

* [Node.js](https://nodejs.org/en/download/)
* [Git](https://git-scm.com/)
* [Visual Studio Code](https://code.visualstudio.com/)

Når installationen er færdig åbnes Visual Studio Code (VSCode) og via menu punktet "Terminal" åbnes "New terminal". I den terminal der åbnes nederst i programvinduet eksekveres nu følgende for at kontrollere om Node.js og Git fungerer:

```sh
node -v
git --version
```

Hver af disse kommandoer skulle gerne skrive versionen af det installerede program.

![Billede](https://github.com/slamidtfyn/wwwskole/blob/master/images/softwareversions.png)

## Konfigurering af software

_Bemærk hvis du kører Mac eller Linux - følg først denne vejledning [NPM uden sudo](https://johnpapa.net/node-and-npm-without-sudo/)_

I terminalen i VSCode køres følgende for at installere Typescript compiler

```sh
npm install typescript -g
```

Kontroller at typescript er installeret korrekt med kommandoen

```sh
tsc -v
```

Dette afslutter installation af software og der kan nu fortsættes med lektion 2: [Hello World](HelloWorld)
