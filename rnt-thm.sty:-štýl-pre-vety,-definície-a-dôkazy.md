`rnt-thm.sty`
=============
Šablóna je definovaná v súbore `rnt-thm.sty` a poskytuje niekoľko prostredí pre definície, vety, lemy, dôkazy a príklady.

Šablóna závisí na balíčku `theorem, ktorý sa nachádza v štandardnej distribúcii LaTeXu.

Variant rnt-thm-s.sty
======================
Štýl je identický s `rnt-thm`, ale je prispôsobený pre zdrojové kódy, kde hlavnými nadpismi sú `\section` (a nie `\chapter`), čo umožňuje ľahšiu migráciu z triedy `article`.

Tento štýl je nutné použiť v prípade, že používate globálnu možnosť `usesections`.

Príkazy
========
Šablóna definuje jediný príkaz:

*	**`\qed`**:	Predstavuje štvorček na konci dôkazu. Podobné `$\Box$`.

Prostredia
==========
*	**`veta`**:	Veta X.Y. Na znenie vety bude použitý *slanted* font.
*	**`lema`**:	Lema X.Y.
*	**`dosl`**:	Dôsledok X.Y.
*	**`df`**:	Definícia X.Y
*	**`pozn`**:	Poznámka X.Y
*	**`pr`**:	Príklad X.Y
*	**`dokaz`**:	Dôkaz, ukončený štvorčekom `\qed`.

Príklad použitia
-----------------

	\begin{veta}[Metaveta]
	V texte každej slušnej diplomovej práce existuje aspoň jedna veta.
	\end{veta}
