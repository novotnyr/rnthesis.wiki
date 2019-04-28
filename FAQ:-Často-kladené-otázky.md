Ako sádzať prácu obojstranne?
=============================

V parametroch triedy použite nastavenia `twoside` a `openright`:

	\documentclass[twoside, openright]{rnthesis}

*	`twoside` zapne obojstranný režim
*	`openright` zabezpečí, že každá kapitola sa začne vždy na novej pravej strane. Toto nastavenie ovplyvňuje aj úvody (`\uvod`), závery (`\zaver`) a prílohy (`\prilohy`).


MikTeX bez inštalácie češtiny bliaka o neznámom DJovi (kompilujem cslatexom)
=======================================

Kompilovať načim pomocou

	cslatex --tcx=cp1250cs -src-specials nazovsuboru.tex. 

Je užitočné pred kompiláciou odmazať súbory AUX z predošlých kompilácií.

V súčasnej dobe však už neexistuje dôvod pre používanie cslatexu. Použite tradičnú kombináciu

	\usepackage[slovak]{babel}
	\usepackage[T1]{fontenc}
	\usepackage[utf8]{inputenc}
	% alternativne \usepackage[cp1250]{inputenc}

a kompilujte bežným `latex`om.

Odkazy na literatúru sú divné. Chcem citovať (1), ale LaTeX mi cituje 1, prípadne [1].
=====================

Použite balíček `natbib` napr. spôsobom 

	\usepackage[round]{natbib}. 

Tým môžete dosiahnuť ľubovoľný vhodný formát odkazov na literatúru.

Alternatívne môžete predefinovať príkaz `\@biblabel`:

	\makeatletter
	\renewcommand*{\@biblabel}[1]{[#1]} % tu nastavte vlastny format
	\makeatother

V zozname literatúry nechcem mať čísla
======================================
Najjednoduchšie je zaviesť balíček `natbib` a deklarovať „prázdne“ čísla. Záporná medzera kompenzuje vzdialenosť medzi textom a okrajom stránky.

    \usepackage[numbers]{natbib}
    \renewcommand{\bibnumfmt}[1]{\hspace{-6pt}}

Nevidím obrázky! Namiesto nich sú len prázdne štvorce.
============

Odmažte voľbu `draft` z deklarácie `\documentclass`.

Vyšiel som z príkladov a použitá literatúra sa nevysádza, či sa vysádza divne!
=================

V niektorých príkladoch sa mlčky predpokladá používanie BibTeXu. Správna postupnosť príkazov je potom vykompilovať súbor (najlepšie dvakrát), spustiť

	bibtex NazovLaTeXovehoSuboruBezPripony 

a opať vykompilovať. Alternatívne je možné použiť štandardné prostredie `thebibliography`. 