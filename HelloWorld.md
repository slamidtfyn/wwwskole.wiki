# Lektion 2: Hello World

## Programskallen

For at komme igang med wwwskole skal der laves en programskal, som der løbende bliver bygget på i hver lektion. Som de fleste andre programeksempler, vil dette program starte med et simpelt "Hello World".

Start med at åbne VSCode og åben en terminal. Terminalen vil typisk åbne i din egen folder på den maskine du arbejder på. Her laver du en folder til wwwskole, hvor koden til dette projekt skal gemmes i.

```sh
mkdir wwwskole
cd wwwskole
```

Herefter vil vi åbne denne folder i VSCode - Det kan enten gøres via menuen "File -> Open folder" eller ved at i terminalen skrive

```sh
code -r .
```

Her fortæller vi VSCode at den skal åbne igen i samme vindue med den akutelle folder. Hvis vi ikke skrev `-r` ville der åbne en ny VSCode

TODO: beskriv git init

```sh
git init
git checkout -b lektion2
```

Lav nu en ny fil i lektion2 folderen der hedder server.js. "File -> New file" eller hvis du bruger Mac/Linux kan du i terminalen skrive

```sh
touch server.js
```

Via `View->Explorer` i VSCode kan denne fil nu åbnes.

Skriv dette i filen og gem den

```js
console.log('Hello World');
```

I terminalen skrives dette for at afvikle denne fil

```sh
node server.js
```

scriptet skulle nu gerne skrive beskeden `Hello World` på næste line

Gem nu denne lektion i den aktuelle lektions branch

```bash
git add server.js
git commit -m "lektion 1"
```

Der er et eksempel på lektion 2 her: https://github.com/slamidtfyn/wwwskole/tree/lektion2

