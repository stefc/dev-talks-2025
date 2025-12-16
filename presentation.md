---
marp: true
theme: default
---

# code.talks 2025

5. & 6. November Hamburg, Hafencity, Kinopolis Westfield Überseequartier 

code.talks 2025 Official Recap – After Conference Movie
https://youtu.be/F_cNgDKH81g


## Links
Hier Übersicht über alle Talks der zwei Tage

https://codetalks.com/talks

Und hier eine Playlist auf Youtube mit den Aufzeichnungen der Talks

https://youtube.com/playlist?list=PLmByTtq_jZj2ro15sYFKBIt_Ar6KQkLlc&si=i3UB5ldL3rsfgr_Q


## Technical
Wie lässt sich diese Präsentation anschauen:

```bash
git clone git@github.com:stefc/dev-talks-2025.git
brew install slides
slides presentation.md
```

---

## Day 1 

* 21st cCentury C++ - Bjarne Stroustrup 
* Fireside Chat: The Evolution and Future of C++ with Bjarne Stroustrup
* Ransomware, Reality, and Recovery –The Qilin Attack on guenstiger.de - T. Mallwitz
* In Praise of Normal Engineers - Charity Majors
* Gen Z’s Attitude: A Tech Exec, Lecturer & Mum’s Perspective - Slobodanka Sersik
* ML In Particle Physics - Yuval Frid 
* Virtual Actors: Object-Oriented Programming That Automatically Scales- Heiner Wolf 
* Rethinking Error Handling for Modern Software - Florian Wilhelm
* GitHub Coding Agents in Action: Solving Real-World DevOps Challenges - Neno Loje / Marc Müller  
* Simplyfiy - Uwe Friedrichsen 


## Day 2

* F*ck Feature Branches - Felix Fischer
* Aplying Merkletrees and LLMs to Monitoring - Anthony Alaribe 
* From Pi to Cluster: A Tale of Clusters and Chaos - Verena Traub
* Wenn Shared Code zur Organisationsfrage wird - Christoph Beylage
* AI is not Software - Stephan Schmidt 
* Nix(OS): How to enjoy reproducible setups - Mika Zimina 
* Testen ist heute, morgen sind Formale Methoden - Michael Sperber
* How to finally delete the Stuff - Melanie Patrick
* Linking Backstage and GitHub Copilot - Erik Doernenburg 
* Biological Qubits & How We Can Address Them - Alex Waldherr
* Rust Beyond The Hype - Matthias Endler 
* What Game Development’s Next Era Means for the Rest of Tech - John Romero


---
## Day 1

### 21st cCentury C++ - Bjarne Stroustrup 
https://youtu.be/whTD3USrx48

Bjarne Stroustrup hat die Keynote des ersten Tages gehalten. Er ist der Erfinder der Programmiersprache C++. Er hat ein wenig erzählt über die Anfänge von C++ und wie die Weiterentwicklung derzeit geschieht und unter welchen Aspekten er Spracherweiterungen betrachtet. 

### Fireside Chat: The Evolution and Future of C++ - Bjarne Stroustrup
https://youtu.be/ZSlPnQhFI8s

Nach der Keynote gab es noch einen Fireside Chat bei dem er auch Fragen beantwortet hat. 

Bzgl. Rust sagte er das er sich nicht an Lanugage Wars beteiligt, es sich aber durchaus angeschaut hat, das muss er als Sprachdesginer auch. 

Er sagte auch das er als Erfinder von C++ auch von etlichen Organisationen eingeladen wird, wo er Projekte sieht die mit C++ entwickelt wurden. u.A. war er schon bei der NASA, CERN oder der Formel1. 

Finde ich immer schön so aus der Nähe solche Urgesteine der Informatik mal live aus der Nähe zu erleben, auch wenn C++ von mir aus sehr weit weg ist.

### Ransomware, Reality, and Recovery –The Qilin Attack on guenstiger.de - T. Mallwitz
https://youtu.be/Z7esBW5ewSk

Hier konnte ich nicht vor Ort zuschauen weil der Kinosaal total überfüllt war, aber die Aufzeichnung war auch gut anzuschauen und kann ich jedem empfehlen der wissen will wie eine Ransomware Attacke abläuft. In diesem Fall hat es günstiger.de aus Hamburg erwischt, einer Tochter des Heise Verlags. Der Mallwitz erzählt sehr offen darüber wie der Angriff ablief und worauf es beim Wiederaufbau ankommt.

---

## Day 1

### In Praise of Normal Engineers - Charity Majors

https://youtu.be/Z7esBW5ewSk

Die Speakerin hat in Ihrem Talk den Mhytos des supergenialen Entwicklers (10x Developers) entzaubert und dem gegenüber gehalten das Teambuilding zu viel besserer Qualität führt, und darauf sollte es bei einer Organisation eigentlich ankommen. Sehenswert 

### Gen Z’s Attitude: A Tech Exec, Lecturer & Mum’s Perspective - Slobodanka Sersik

https://youtu.be/N5HS5Xhefwg

Hier wird beschrieben wo der Unterschied bei der Gen Z zu Milleniums, Gen X oder Boomers liegt. Evtl. interessant evtl. für Gruppenleitung oder Personalabteilung? 

### ML In Particle Physics - Yuval Frid 

https://youtu.be/dyJq6Toja-U

Mal ein etwas anderer Blick auf Machine Learning. Wie entdeckt man interessante Partikel wenn wir es mit einem Datenaufkommen von 60 Terrabyte per Second haben. Man erstellt ein FPGA welches ein winziges Neural Network (NN) implementiert und das alles rausfiltert was wir eh schon erwarten. Übrig bleibt nur das unerwartete und das sind die Partikel die wir erforschen wollen. Als Infrastruktur benötigt man nur eine Maschine mit der zwei Protonen mit Lichtgeschwindigkeit aufeinander geschossen werden um dann zu neuen Teilchen zu transformieren. 

---

## Day 1

### Virtual Actors: Object-Oriented Programming That Automatically Scales- Heiner Wolf 

https://youtu.be/uoOZgs-oEuA

Hier wird nochmal das Konzept des Actor Programming erläutert und dessen Vorteile dargestellt. Alles mit C# und dem Orleans Framework im Hintergrund. 

### Rethinking Error Handling for Modern Software - Florian Wilhelm

https://youtu.be/uxK6e3Grgv4

Wie gehen Entwickler mit Fehlern um, goto, break, exceptions, result types. Und wie nutzt man ResultTypes in einer Programmiersprache (Phyton) die das nicht unterstützt. 

### GitHub Coding Agents in Action: Solving Real-World DevOps Challenges - Neno Loje / Marc Müller  

https://youtu.be/kP7MZ9n0CA0

Dieser Talk hat mich getriggert jetzt in meinem Urlaub mal mit dem Thema Github Copliot und den Coding Agents zu beschäfitgen.

### Simplyfiy - Uwe Friedrichsen 

https://youtu.be/Psx6Md-zQj0

Wie fängt man die permanent steigende Komplexität die uns heutzutage umgibt wieder ein. Übrigends der Speaker war den ganzen Tag barfuss auf der Konferenz unterwegs, das hat mich beeindruckt. 

---

## Day 2

### F*ck Feature Branches - Felix Fischer

https://youtu.be/0i5ayO_aa-w

Felix hat ein wenig berichtet wo die Probleme mit Feature Branches liegen und was evtl. für ein Trunk Based Development spricht. Ist denke ich für uns mit relativ kleinen Teams und langen Release Intervallen eher uninteressant. Aber evtl. ändert sich das unter Umständen auch mal. 

### Aplying Merketrees to Monitoring - Anthony Alaribe 

https://youtu.be/UO2IK1K_OMk

Interessanter Ansatz um eine große Datenmenge (in dem Fall Monitordaten) analysier bar zu bekommen. Es geschieht mit sogenannten Merkletrees. 

### From Pi to Cluster: A Tale of Clusters and Chaos - Verena Traub

https://youtu.be/OmUgqzqDBks

Ein Fun Talk während der Mittaspause. Wie errichtet man einen Kubernetes Cluster auf 4 Rasperyy Pi Computern und auf welche Probeme stösst man darauf.

---

## Day 2


### Wenn Shared Code zur Organisationsfrage wird - Christoph Beylage

https://youtu.be/oDhIrJL_3TE

Ein Livebericht was passieren kann wenn Shared Code eingesetzt wird und dann mit externen Partner integriert wird. Von der Haspa.

### AI is not Software - Stephan Schmidt 

https://youtu.be/4hawy87HJVM

Einer der besten Talks der zwei Tage und ein begnadeter Speaker. Er spannte den Bogen von Rechnen mit Fingern, Rechenstab, analog Rechner, Taschenrechner, Programmieren und letztendlich AI. Er hat das anhand der Entwicklung eines Minesweeper Spiels gezeigt.

### Nix(OS): How to enjoy reproducible setups - Mika Zimina 

https://youtu.be/PoydNf3yPuM

Wer in der Situation ist das er mehre Linux und/oder MacOs Rechner zu konfigurieren hat, sollte sich diesen Talk einmal anschauen. Es geht um einen Packagemanager der mittels einer eigenen Language (Nix) die Configuration als Code abspeichert und somit das SetUp rekonstruierbar macht. Wenn z.B. ein neuer Rechner hinzukommt, etc. 

---

## Day 2

### Testen ist heute, morgen sind Formale Methoden - Michael Sperber

https://youtu.be/qwR9CQfb2_Q

Hier mal ein absolutes Informatik Thema, wie lässt sich Korrektheit eines Programmes beweisen. Wenn das möglich ist benötigen wir keine Unit-Tests.

### How to finally delete the Stuff - Melanie Patrick

https://youtu.be/zP1vlWnMRR0

Thema dieses Talks war, wir sollten neben dem Development nicht das Aufräumen vergessen. Deleting will auch gelernt sein. Kennt jemand das Wort "Hauptversionsnummererhöhungsangst" 

### Linking Backstage and GitHub Copilot - Erik Doernenburg 

https://youtu.be/fkJfJG2v10I

Der Talk hat mich gefordert war sehr tief. Wenn ich es richtig verstanden habe werden auf interne Dokumente z.B. unsere Dienstanweisungen sogenannte Wordvectoren gebaut und können dann mit LLMs abgefragt werden ohne alle Dokumente bekannt zu geben.

---

## Day 2

### Biological Qubits & How We Can Address Them - Alex Waldherr

https://youtu.be/1dPowp-TSIo

So hier war die jüngste Speakerin am Start und hat darüber erzählt wie man flurizierende Quallen als Quantencomputer verwenden können. Aber vorsicht sie spricht sehr schnell in ihrem Talk aber ist absolut begeistert von dem Thema und der Funke springt schnell ins Publikum über. Ich denke wir werden in Zukunft noch mehr von ihr mitbekommen.  

Wer noch mehr von Alex hören will der wirf u.a. hier fündig. https://youtu.be/RukH8rw00Lw

### Rust Beyond The Hype - Matthias Endler 

https://youtu.be/AkBnXrKmcvw

Einen Status Quo Bericht über Rust wurde hier gegeben. Es wurde mehr über Themen wie Community und weniger über die Sprache berichtet. Aber ich habe nach der Konferenz mal erste Schritte mit Rust unternommen.   

### What Game Development’s Next Era Means for the Rest of Tech - John Romero

https://youtu.be/3KcNiVujEgw

Ein anderes Urgestein aus der Games Branche, John Romero hat berichtet wie AI die Spieleindustrie aus seiner Sicht zukünftig beeinflusst. Seine These ist das es sehr viel kleinere Studios geben wird, die sehr flexibel auf Trends in der Spieleindustrie eingehen können und wesentliche Artifakte von AI beziehen werden. 

Witzig ist das er ein LLM gefragt hat doch mal ein Doom Level zu entwickeln im Stil von John Romero.  War ein schöner Abschluss Talk nach den zwei Tagen.
---

## Thank you!

Any Questions? 

Wer jetzt noch nicht genug von Talks hat dem kann ich folgendes TED Interview mit Linus Torvalds empfehlen

https://youtu.be/o8NPllzkFhE

Wer Fehler findet hier findet kann sie entweder behalten oder fixen und PR einstellen :) 