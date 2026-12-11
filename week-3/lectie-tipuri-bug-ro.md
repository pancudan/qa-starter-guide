# Lectia Saptamana 3 — Tipuri de Bug-uri cu Exemple Practice

Rolurile QA clasifica adesea bug-urile dupa *tip*, nu doar dupa severity/priority. Cunoasterea tipurilor te ajuta sa recunosti tipare mai repede, sa scrii rapoarte mai clare si sa vorbesti convingator la interviuri. Aceasta lectie acopera 7 tipuri comune — primele 4 in profunzime, ultimele 3 ca o constientizare mai usoara.

---

## Tipuri de Baza

### 1. Bug-uri Functionale
**Ce este:** Feature-ul nu face ceea ce ar trebui sa faca, conform cerintelor sale.

**Exemplu:** Dai click pe "Adauga in Cos" si numarul de produse ramane la 0 — nimic nu a fost adaugat, desi butonul pare sa raspunda.

**Cum sa il observi:** Compara ce s-a intamplat cu ce spune cerinta/acceptance criteria ca ar trebui sa se intample. Daca exista o discrepanta in *comportament*, este functional.

**Unghiul bug report-ului:** Pasii de reproducere ar trebui sa izoleze actiunea exacta care esueaza. Rezultatul asteptat = ce spune specificatia; Rezultatul actual = ce ai observat.

---

### 2. Bug-uri UI/Vizuale
**Ce este:** Feature-ul *functioneaza*, dar ceva arata gresit — layout, aliniere, elemente suprapuse, culori/fonturi gresite, responsivitate stricata.

**Exemplu:** Textul butonului "Submit" este taiat pe vizualizarea mobila, sau un modal se suprapune peste footer-ul paginii pe un ecran de 13" dar nu pe unul de 15".

**Cum sa il observi:** Functionalitatea este de obicei in regula — uita-te cu ochii, nu doar cu click-urile. Verifica mai multe dimensiuni de ecran si niveluri de zoom.

**Unghiul bug report-ului:** Screenshot-urile sunt esentiale aici — mult mai utile decat doar o descriere text. Noteaza dimensiunea exacta a ecranului/rezolutia/browser-ul unde apare.

---

### 3. Bug-uri de Performanta
**Ce este:** Feature-ul functioneaza corect, dar prea incet, sau foloseste resurse excesive (memorie, CPU, retea).

**Exemplu:** O cautare de produse care ar trebui sa returneze rezultate in sub 1 secunda dureaza 8 secunde odata ce catalogul are peste 10.000 de produse.

**Cum sa il observi:** Cronometreaza actiuni, in special cu seturi de date mai mari sau folosire repetata. Fii atent la lucruri care devin mai lente dupa folosire prelungita (memory leaks) sau care scaleaza prost cu mai multe date.

**Unghiul bug report-ului:** Include timpul/comportamentul masurat real, conditiile (volum de date, dispozitiv, viteza retelei) si, ideal, o comparatie cu performanta asteptata/acceptabila.

---

### 4. Bug-uri de Securitate
**Ce este:** O vulnerabilitate care ar putea permite acces neautorizat, expunerea datelor sau manipularea datelor.

**Exemplu:** Schimbarea ID-ului dintr-un URL (`/invoice/1002` → `/invoice/1003`) iti permite sa vezi factura altcuiva fara permisiune — o problema de tip "Insecure Direct Object Reference".

**Cum sa il observi:** Incearca lucruri pe care "nu ar trebui" sa le poti face: acceseaza datele altor utilizatori ghicind ID-uri, trimite formulare cu input ce pare malitios, verifica daca date sensibile apar in sursa paginii sau in request-urile de retea.

**Unghiul bug report-ului:** Fii precis dar responsabil — descrie exact ce ai facut si la ce ai putut avea acces, fara sa descrii cum sa exploatezi problema mai mult decat este necesar pentru a o dovedi. Marcheaza severity ca mare implicit; bug-urile de securitate sunt rareori "mici."

---

## Tipuri cu Acoperire Mai Usoara

### 5. Bug-uri de Usability
**Ce este:** Nimic nu este tehnic stricat, dar este confuz, incomod sau neintuitiv pentru utilizatori.

**Exemplu:** Un buton "Sterge Cont" are aceeasi culoare si dimensiune ca "Salveaza Schimbarile," chiar langa el — usor de apasat din greseala.

**Nota rapida:** Acestea sunt mai subiective decat bug-urile functionale — formuleaza-le ca o recomandare cu rationament, nu doar "asta e gresit."

### 6. Bug-uri de Compatibilitate
**Ce este:** Feature-ul functioneaza intr-un mediu (browser, OS, dispozitiv) dar se strica in altul.

**Exemplu:** Un meniu dropdown functioneaza perfect in Chrome dar nu se deschide deloc in Safari.

**Nota rapida:** Noteaza mereu versiunea exacta de browser/OS/dispozitiv — "nu merge pe Safari" este mult mai putin util decat "nu merge pe Safari 17 pe macOS Sonoma."

### 7. Bug-uri de Date/Baza de Date
**Ce este:** Datele sunt salvate, calculate, recuperate sau afisate incorect.

**Exemplu:** Un utilizator isi actualizeaza adresa de livrare, dar email-ul de confirmare a comenzii inca arata adresa veche — UI-ul s-a actualizat, dar ceva din aval nu.

**Nota rapida:** Acestea necesita adesea verificare dincolo de UI — valoarea stocata/calculata reala, nu doar ce este afisat (aceasta se leaga direct de skill-urile SQL din Saptamana 2).

---

## De Ce Conteaza Clasificarea in Practica

1. **Triaj mai rapid** — echipele adesea directioneaza bug-urile diferit in functie de tip (un bug de securitate ar putea merge direct la un dezvoltator specializat in securitate; un bug UI la un dezvoltator frontend).
2. **Recunoasterea tiparelor** — daca gasesti constant bug-uri de Performanta intr-un modul, merita semnalat ca o problema sistemica, nu doar tichete individuale.
3. **Credibilitate la interviu** — a putea spune "ma concentrez pe bug-uri functionale si de date, dar prind si probleme UI/compatibilitate" arata gandire structurata, nu doar "dau click si gasesc chestii."

---

## Incheiere

Mergi la `week-3/exercitii-tipuri-bug.md` pentru a practica gasirea, clasificarea si raportarea a cel putin un bug din fiecare tip pe un site real de practica.
