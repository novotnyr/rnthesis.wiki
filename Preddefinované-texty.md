Šablóna v sebe nesie niektoré preddefinované texty, ktoré možno prispôsobiť inej inštitúcii alebo jazyku. Zmeniť ich možno štandardnou deklaráciou v LaTeXu:

	\newcommand{prikaz}{hodnota}
	
Ukážka zmeny:	

	\newcommand\thesisname{pr\'aca}
	
Zoznam príkazov
---------------

*	**`\universityname`**: 	Názov univerzity, použité na titulnej strane

		\newcommand\universityname{Univerzita Pavla Jozefa \v{S}af\'arika v Ko\v{s}iciach}

*	**`\facultyname`**: 	Názov fakulty, použité na titulnej strane

		\newcommand\facultyname{Pr\'{\i}rodovedeck\'a fakulta}

*	**`\thesisname`**: 	Text práca, použitý vo vyskladaní reťazca za pomoci príkazu \typprace.

		\newcommand\thesisname{pr\'aca}

*	**`\studyprogrammename`**: 	Popisok k študijnému programu, spárovaný s \odbor

		\newcommand\studyprogrammename{\v{S}tudijn\a'{y} program}

*	**`\fieldofstudyname`**: 	Popisok k študijnému odboru, spárovaný s \studprog

		\newcommand\fieldofstudyname{\v{S}tudijn\a'{y} odbor}

*	**`\institutename`**: 	Školiace pracovisko. Na titulnej strane predstavuje popisok k hodnote príkazu \pracovisko

		\newcommand\institutename{\v{S}koliace pracovisko}

*	**`\tutorname`**: 	Vedúci záverečnej práce. Na titulnej strane predstavuje popisok k hodnote príkazu \veduci

		\newcommand\tutorname{Ved\a'{u}ci z\a'{a}vere\v{c}nej pr\a'{a}ce}

*	**`\counsellorname`**: 	Konzultant. Na titulnej strane predstavuje popisok k hodnote príkazu \konzultant

		\newcommand\counsellorname{Konzultant}

*	**`\thanksname`**: 	Poďakovanie. Na titulnej strane predstavuje nadpis v sekcii Poďakovanie

		\newcommand\thanksname{Po\v{d}akovanie}
