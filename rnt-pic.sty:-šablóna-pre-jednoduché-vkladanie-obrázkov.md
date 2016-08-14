Šablóna je definovaná v súbore `rnt-pic.sty` a poskytuje príkaz pre jednoduché vkladanie obrázkov.

Závislosti
----------
Šablóna závisí na nasledovných štandardných balíčkoch LaTeXu:

* `graphicx` — podpora pre vkladanie obrázkov.
* `ifpdf` — podpora pre detekciu PDF formátu 

Príkazy
-------
Štýl definuje jediný príkaz:

* **`\obrazok`**. Vloženie obrázku typu EPS/PDF. Na korektné vloženie musí byť prítomný súbor obrázku typu EPS (v prípade kompilácie LaTeXom) a súbor typu PDF (v prípade kompilácie pdfLaTeXom). Prípona sa neuvádza, je pripojená automaticky, podľa toho, čím sa súbor kompiluje.

		\obrazok{obr1}{Graf Dirichletovej funkcie}
