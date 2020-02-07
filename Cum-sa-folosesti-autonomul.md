Deci fiti antena. Am scris functiile pentru deplasare la autonom:

Is cateva functii mari si late:

public void encoderDrive(double speed,double leftInches, double rightInches, double timeoutS) {}
cu asta mergi in fata si rotesti, primu parametru ii viteza la motoare (destul de selfexplanatory), al doilea ii left inches (cati inchi sa mearga rotile din stanga), right inchies (cati inchi sa mearga rotile din dreapta) si ultimu ii timpu de timeout (adica cat timp ii aloci maxim functiei, sa zicem ca se intampla ceva cu encoderele de la motoare si nu mai citesc valorile, daca se intampla asta dupa timpu ala o sa se opreasca motoarele cu totul)
Ca sa intorci cu encoder drive dai pe left inches valoare pozitiva si pe right inches valoare negativa