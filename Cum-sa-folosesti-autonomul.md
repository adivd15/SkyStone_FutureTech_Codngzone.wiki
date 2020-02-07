Deci fiti antena. Am scris functiile pentru deplasare la autonom:

Is cateva functii mari si late:

`public void encoderDrive(double speed,double leftInches, double rightInches, double timeoutS)`

Cu functia asta mergi in fata si intorci.
**leftInches** si **rightInchies** sunt valorile pentru cat sa mearga rotile din stanga si din dreapta
Ca sa mergi in fata le dai la ambele valori pozitive si ca sa mergi in fata si negative ca sa mergi in spate
ca sa intorci la una le dai pozitiva si la celalta negativa

`timeoutS`-sa zicem ca se bulesc senzorii de pozitie la motoare. timeoutS ii timpu maxim pe care il aloci actiunii. Dupa ce trec timeoutS secunde motoarele se opresc

`public void straif(double speed,double forwardMovement, double lat,double timeoutS)`

Cu asta poti sa faci ,,straif" (mergi pe laterala tzucale domnu de mechanum)

![](https://supermatefiz.files.wordpress.com/2019/04/1200px-complex_number_illustration.svg_-1.png)

Axa oRe iti reprezinta distanta laterala (lat) parcursa
Axa oIm iti reprezinta distanta din fata (forwardMovementul) parcursa
Linia albastra iti reprezinta traiectoria pe care o sa se miste robotu
Daca va mai amintiti de la mate distanta pe care o sa se miste robotu o sa fie dist=sqrt(lat^2+forwardMovement^2)

`public void cremaliera(double speed, double movement, double timeoutS)`

Asta cred ca e destul de self explanatory, cu funtia asta controlezi cremaliera
Dai la movement miscare pozitiva s-o intinzi, negativa sa o strangi

` public void brat(double speed, double movement, double timeoutS)`
Same shit, pozitiva ridici, negativa cobori





