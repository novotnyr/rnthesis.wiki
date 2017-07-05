Hľadáte dokumentáciu k šablóne pre záverečné práce?

* [Možnosti a nastavenia pre šablónu](https://github.com/novotnyr/rnthesis/wiki/Mo%C5%BEnosti-triedy-a-zoznam-pr%C3%ADkazov)
* [Zmena preddefinovaných textov](https://github.com/novotnyr/rnthesis/wiki/Preddefinovan%C3%A9-texty)
* Informácie k [`rnt-pic.sty`](https://github.com/novotnyr/rnthesis/wiki/rnt-pic.sty:-%C5%A1t%C3%BDl-pre-jednoduch%C3%A9-vkladanie-obr%C3%A1zkov) pre vkladanie obrázkov.
* Informácie k [`rnt-thm.sty` a `rnt-thm-s.sty`](https://github.com/novotnyr/rnthesis/wiki/rnt-pic.sty:-%C5%A1t%C3%BDl-pre-jednoduch%C3%A9-vkladanie-obr%C3%A1zkov) pre definície, vety a dôkazy.
* [FAQ: často kladené otázky](https://github.com/novotnyr/rnthesis/wiki/FAQ:-%C4%8Casto-kladen%C3%A9-ot%C3%A1zky)

Užitočné balíčky
----------------

### Súvislé číslovanie rovníc

Súvislé číslovanie rovníc bez ohľadu na číslo kapitoly možno dosiahnuť pomocou balíčka `chngcntr`. V štandardnom správaní má prvá rovnica v kapitole 1 očíslovanie 1.1, a prvá rovnica v kapitole 2 očíslovanie 2.1. S použitím balíčka možno dosiahnuť číslovanie 1, 2, atď.

    \usepackage{chngcntr}
    \counterwithout{equation}{chapter} % všetky rovnice budú číslované súvisle krížom cez kapitoly `chapter`
    % Ocislujme spojite aj vety
    \counterwithout{veta}{chapter} % všetky vety budú číslované súvisle krížom cez kapitoly `chapter`. Platí pre vety v balíčka `rnt-thm`.

### Algoritmy
Anglický prehľad balíčkov, vrátane dokumentácie, je k dispozícii v sekcii [*LaTeX/Algorithms*](https://en.wikibooks.org/wiki/LaTeX/Algorithms) na WikiBooks.

K dispozícii sú najvýznamnejšie balíčky:

* `algorithmicx`, 
* `algorithmic`,
* `algorithm2e`, 
* `listings` na vloženie zdrojového kódu z externého súboru. 

Prvé tri balíčky sú funkčne ekvivalentné a voľba závisí na preferenciách. Ak nie sú potrebné vlastné kľúčové slová v algoritmoch, úplne postačí balíček `algorithmic`. Vlastné kľúčové slová možno použiť v `algorithmicx`.

### Dva popisky obrázkov vedľa seba

Dva popisky obrázkov vedľa seba možno dosiahnuť pomocou balíčka [`subcaption`](https://www.ctan.org/tex-archive/macros/latex/contrib/caption).

Je to vhodné pre situácie, ak obrázok (`figure`) pozostáva z dvoch obrázkov vedľa seba, ktoré potrebujú mať samostatné podpopisky.