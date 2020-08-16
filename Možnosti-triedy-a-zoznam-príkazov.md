Možnosti triedy
===============
Možnosti tried sa uvádzajú do hranatých zátvoriek za `\documentclass` a pred `{rnthesis}`. 

*	**`a4paper`**. Nastaví štandardný papier pre LaTeX. Vcelku potrebné, keďže sa nepredpokladá, že niekto bude písať diplomku na A0. (V študovni Angely Merici sa nachádza jedna na A5ke :-)). **Prednastavená možnosť**.
*	**`english`**. Nastaví anglickú lokalizáciu pre titulnú stranu a ďalšie texty (*Thanks*, *thesis*). V kombinácii s `\usepackage{babel}` môžete vyvíjať anglické práce.
*	**`thesismargins`**. Nastaví okraje v súlade so smernicou rektora.
	*	zľava (vnútorný): 3,5 cm
	*   sprava (vonkajší): 2 cm
    *	horný a dolný: 2,5 cm 
*	**`thesislinespacing`**. Nastaví ,,primerané" riadkovanie. Ekvivalentné 

		\renewcommand{\baselinestretch}{1.4}
*	**`thesischapterstyle`**. Nastaví alternatívny vzhľad nadpisov pre kapitoly.
*	**`onelinechapterstyle`**. Nastaví jednoriadkové nadpisy kapitol `\chapter`, ktoré viac pripomínajú zväčšené názvy sekcií.
*	**`usesections`**. Optimalizuje parametre na prípad, že miesto chapterov sa používajú section ako nadpisy najvyššej úrovne. Umožňuje ľahšiu migráciu textov z triedy `article`. Pozri tiež štýl [`rnt-thm-s.sty`](https://github.com/novotnyr/rnthesis/wiki/rnt-thm.sty:-%C5%A1t%C3%BDl-pre-vety,-defin%C3%ADcie-a-d%C3%B4kazy).
*	**`showhonesty`**. Zobraziť *Vyhlásenie* (*„Vyhlasujem, že ... som použil v súlade...“*). V nových záverečných prácach to nie je povinná časť práce.
*	**`upjsfrontpage`**. Použije titulný v striktnom súlade so smernicou UPJŠ. Meno autora sa nachádza na novom riadku v ľavom dolnom rohu. Defaultne zapnuté. V opačnom prípade použije jemne odlišný štýl použitý v starších verziách šablóny, kde je meno autora v *pravom* dolnom rohu, na tom istom riadku ako rok a miesto vydania.
*	**`disablespecwarning`**. Zakáže vysádzanie strany s upozornením, že namiesto vzoru sa má použiť schválené zadanie vytlačené z AIS podpísané vedúcim ústavu. Defaultne vypnuté, teda strana s upozornením sa vysádže.
*	**`longabstracts`**. Zalomí stranu za slovenským abstraktom. Inými slovami, oba abstrakty budú začínať vždy na novej strane, čo sa môže hodiť v prípade, ak zaberajú viac než jednu stranu. **Prednastavená možnosť**.
*	**`combineabstracts`**. Abstrakty sú umiestnené na rovnakú stranu. To je v spore so smernicou UPJŠ a funguje len pre krátke abstrakty.

Obojstranné záverečné práce
---------------------------
*	**`twoside`** zapne obojstranný režim
*	**`openright`** zabezpečí, že každá kapitola sa začne vždy na novej pravej strane. Toto nastavenie ovplyvňuje aj úvody (`\uvod`), závery (`\zaver`) a prílohy (`\prilohy`).

		\documentclass[twoside, openright]{rnthesis}

Preddefinované príkazy
======================
Povinné príkazy
----------------

*	**`\title`**: Celý názov záverečnej práce
	
		\title{O diplomových prácach}		

*	**`\author`**: Autor práce vrátane akademických titulov.
	

		\author{Bc. Milan Makrela}

*	**`\typprace`**: Typ práce: bakalárska / magisterská / rigorózna
	

		\typprace{bakalárska}

*	**`\inytypprace`**: Ak práca nie je tvaru "____ práca", možno zvoliť vlastný typ.
	

		\inytypprace{projekt k dizertačnej skúške}


*	**`\pracovisko`**: Pracovisko / ústav / katedra, na ktorom je odovzdávaná práca.
	
		\pracovisko{Ústav informatiky}

*	**`\veduci`**: Meno vedúceho práce, vrátane všetkých akademických titulov.

		\veduci{doc. RNDr. Jozef Mak, DrSc.}

    Ak chcete zmeniť označenie vedúceho, napríklad na `Vedúca`, preddefinujte príkaz [`\tutorname`](./Preddefinovan%C3%A9-texty).
*	**`\skolitel`**: Meno školiteľa práce, vrátane všetkých akademických titulov. Alias príkazu `\veduci`, ktorý použije v titulnom liste označenie `Školiteľ`, čo je užitočné v prípade doktorandských prác.
	
		\skolitel{doc. RNDr. Jozef Mak, DrSc.}

*	**`\rok`**: Rok podania záverečnej práce
	

		\rok{2016}

*	**`\miesto`**: Miesto podania záverečnej práce.
	

		\miesto{Košice}

Voliteľné príkazy
-------------------

*	**`\konzultant`**: Meno konzultanta vrátane titulov. Použité na titulnej strane.

*	**`\konzultanti`**: Mená konzultantov vrátane titulov. Použité na titulnej strane. Použite nasledovný formát:

		\konzultanti{RNDr. Henrich Žralok, DrSc. \\ \> doc. RNDr. Henrieta Žraloková, PhD}

	Tento príkaz sa interne používa v prostredí `tabbing`, čo je dôvod na zalomenie nového riadku (`\\`) a odsadenie mena druhého a ďalšieho konzultanta.

*	**`\odbor`**: Študijný odbor, v ktorom študent mieni absolvovať odovzdaním tejto práce.

*	**`\studprog`**: Študijný program, v ktorom študent mieni absolvovať odovzdaním tejto práce.

*	**`\podakovanie`**: Poďakovanie, či už vedúcemu, alebo nejakej inej osobe/zvieraťu/objektu

*	**`\vyhlasenie`**: Vyhlásenie o dodržiavaní podmienok pri písaní diplomovej práce. Pri neuvedení je použitý štandardný ďakovný text. Zobrazuje sa len vtedy, ak je zapnutá možnosť šablóny showhonesty.

### Zadanie záverečnej práce z AiS a pod.

*	**`\pdfzadanie`**: umožní vložiť do dokumentu PDF dokument so zadaním z externého systému (napr. z AIS). 

		\pdfzadanie{zadanie.pdf}
		
	LaTeXový dokument musí v tomto prípade zaviesť balíček `pdfpages` pomocou
	
		\usepackage{pdfpages} 	

	Príkaz má voliteľný parameter, ktorý sa priamo prenesie ako parametre príkazu `\includepdf`. 

		\pdfzadanie[pages=1]{zadanie.pdf}

### Úvod, záver a špeciálne nadpisy

*	**`\uvod`**: nadpis "Úvod" rovnakej veľkosti ako `\chapter`, ktorý nie je číslovaný, ale uvádza sa v obsahu. 
*	**`\zaver`**: nadpis "Záver" rovnakej veľkosti ako `\chapter`, ktorý nie je číslovaný, ale uvádza sa v obsahu. 
*	**`\chapternonumber`**: nadpis rovnaký ako `\chapter`, ktorý nie je číslovaný, ale uvádza sa v obsahu. Ukážka:

		\chapternonumber{Záver}

### Abstrakty

*	**`\abstrakt`**: Stručný abstrakt práce v slovenskom jazyku.

*	**`\abstract`**: Stručný abstrakt práce v anglickom jazyku.

*	**`\klucoveslova`**: slovenské kľúčové slová oddelené čiarkou

*	**`\keywords`**: anglické kľúčové slová oddelené čiarkou

*	**`\abstracttopmargin`**: dĺžka (*length*) určujúca zvislú medzeru medzi horným okrajom stránky a nadpisom **abstrakt** / **abstract**. Štandardne 3 cm.
### Prílohy

*	**`\prilohy`**: začne sekciu s prílohami. V obsahu sa zobrazí ako samostatný nadpis "Prílohy" v súlade so smernicou.
*	**`\priloha`**: označuje nadpis prílohy. Každý takýto nadpis je označený písmenom (napr. *Príloha A*). Tento príkaz funguje podobne ako `\chapter`:

		\prilohy
		\priloha{ASCII Art}
		..text prílohy A.
		\priloha{Architektúra}
		..text prílohy B..

Ďalšie príkazy použiteľné v texte
----------------------------------

*	**`\osoba`**: Indikuje meno osoby. Štandardne vysádzané kapitálkami.

		\osoba{Donald Ervin Knuth}

*	**`\pojem`**: Indikuje pojem či termín. Štandardne vysádzané kurzívou.
	
		Tento \pojem{termín} je dôležitý.