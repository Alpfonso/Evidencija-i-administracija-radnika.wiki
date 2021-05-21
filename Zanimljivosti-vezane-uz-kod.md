Na ovoj stranici ukratko opisujemo rješenja složenijih problema na koje smo naišli prilikom pisanja koda. 

## Problem optimizacije operacija nad bazom podataka

Za svaku tablicu baze podataka potrebno nam je vršiti najmanje 2 ili najviše 4 operacije (insert, delete, update i select). To dovodi do potrebe za 20 potrebnih metoda (4 za svaku tablicu). Problem je riješen implementacijom "univerzalne" metode za svaku od operacija tako što se šalje ime tablice nad kojom radimo operacije te pomoću String i Object polja šaljemo ime stupca te vrijednost koju želimo dodati te ih spajamo koristeći StringBuilder. 

## 



