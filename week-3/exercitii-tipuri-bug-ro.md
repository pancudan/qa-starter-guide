# Exercitii Saptamana 3 — Gaseste si Raporteaza Cate Un Bug din Fiecare Tip

Foloseste [SauceDemo](https://www.saucedemo.com/) si [the-internet.herokuapp.com](https://the-internet.herokuapp.com/) pentru acestea — ambele sunt construite special pentru a exersa exact acest tip de testare. Unele tipuri de bug nu vor avea bug-uri reale de gasit pe aceste site-uri sandbox (sunt intentionat simple), deci cateva exercitii cer sa simulezi sau sa faci role-play scenariul in schimb — acest lucru este notat explicit.

Pentru fiecare exercitiu: scrie un bug report complet (titlu, pasi, asteptat/actual, mediu, severity, tip) — chiar daca trebuie sa imaginezi un rezultat actual plauzibil pentru cele simulate. Acest exercitiu este la fel de mult despre practicarea *scrierii* cat este despre *gasire*.

---

## Exercitiul 1 — Bug Functional

**Sarcina:** Pe SauceDemo, logheaza-te, adauga 3 produse diferite in cos, apoi elimina unul din pagina de cos. Verifica ca numarul din cos se actualizeaza corect peste tot unde este afisat (iconita din dreapta sus, pagina de cos insasi).

**Ce sa cauti:** Orice loc unde numarul nu se potriveste cu realitatea — de ex., iconita spune 3 dar pagina de cos arata 2, sau invers.

**Daca nu gasesti un bug real:** Scrie ce ai testat si confirma ca a trecut — un test care trece curat merita de asemenea documentat ca un test case completat.

---

## Exercitiul 2 — Bug UI/Vizual

**Sarcina:** Pe SauceDemo, redimensioneaza fereastra browser-ului la o latime ingusta de mobil (sau foloseste device toolbar-ul / modul responsive al browser-ului). Navigheaza prin lista de produse si deschide cosul.

**Ce sa cauti:** Text suprapus, butoane care ies in afara ecranului, imagini care nu se redimensioneaza, spatiere incomoda.

**Daca nu gasesti un bug real:** Fa un screenshot la un loc care *nu este stricat dar e urat* (de ex., spatiere inutil de inghesuita) si scrie-l ca o sugestie minora de imbunatatire UI cu un screenshot — aceasta este o practica buna si pentru raportarea adiacenta de usability.

---

## Exercitiul 3 — Bug de Performanta (Simulat)

**Sarcina:** Acesta este un exercitiu de role-play din moment ce SauceDemo/the-internet sunt sandbox-uri minuscule. Imagineaza-ti: "Pagina de listare produse, care in mod normal se incarca in sub 1 secunda, acum dureaza 6 secunde sa se incarce dupa ce echipa a adaugat 5.000 de produse noi in catalog."

**Sarcina ta:** Scrie un bug report complet pentru acest scenariu ca si cum chiar ai fi masurat-o. Include:
- Cum ai "masura" realist acest lucru (de ex., tab-ul Network din dev tools, un cronometru, o unealta de monitorizare)
- Ce conditii ai nota (volum de date, browser, tip de retea — wifi vs. 3G throttled)
- Ce severity/priority ai atribui si de ce

---

## Exercitiul 4 — Bug de Securitate (Simulat)

**Sarcina:** Un alt role-play, din moment ce site-urile sandbox nu vor avea vulnerabilitati de securitate reale exploatabile (si nu ar trebui niciodata sa testezi probleme de securitate pe site-uri fara permisiune). Imagineaza-ti: "SauceDemo genereaza URL-uri de factura precum `/invoice/1001`. Ai observat ca schimband numarul din URL in `/invoice/1002` se arata o comanda diferita (nu a ta)."

**Sarcina ta:** Scrie bug report-ul pentru acest scenariu. Include:
- Ce tip de vulnerabilitate este aceasta (indiciu: acesta este un exemplu clasic de "Insecure Direct Object Reference" / broken access control)
- De ce aceasta merita severity mare indiferent cat de "mica" pare
- Ce ai include (si NU ai include) in raport pentru a o descrie responsabil — descrie suficient pentru a dovedi problema, nu un ghid complet de exploatare

---

## Exercitiul 5 — Bug de Usability

**Sarcina:** Pe the-internet.herokuapp.com, incearca paginile "Dynamic Loading" sau "Dropdown". Imagineaza-ti ca esti un utilizator pentru prima data, fara background tehnic, care foloseste asta.

**Ce sa cauti:** Orice lucru neclar — butoane neetichetate, fara indicator de incarcare in timpul unei asteptari, fara feedback dupa o actiune. Site-ul este intentionat minimalist, deci de obicei exista lucruri reale de notat aici.

**Scrie-l ca:** Un bug/sugestie cu o explicatie scurta a *motivului* pentru care este confuz din perspectiva utilizatorului — problemele de usability au nevoie de rationament, nu doar "asta e rau."

---

## Exercitiul 6 — Bug de Compatibilitate

**Sarcina:** Daca ai acces la mai mult de un browser (Chrome, Firefox, Edge, Safari), deschide aceeasi pagina pe SauceDemo in doua browsere diferite si compara.

**Ce sa cauti:** Orice diferenta in layout, comportament sau functionalitate intre browsere.

**Daca ai doar un browser:** Foloseste "zoom"-ul browser-ului tau la 67% si 150% in schimb, si compara — un substitut aproximativ pentru o verificare de compatibilitate, dar inca antreneaza obiceiul de "compara medii."

**Scrie-l ca:** Un bug de compatibilitate, numind explicit ambele medii comparate si ce a diferit.

---

## Exercitiul 7 — Bug de Date/Baza de Date (Simulat)

**Sarcina:** Un alt exercitiu de role-play, din moment ce nu ai acces la baza de date a acestor site-uri sandbox. Imagineaza-ti: "Un utilizator isi schimba adresa de email in setarile contului. Pagina de setari arata noul email imediat. Dar email-ul de bun-venit trimis pentru o comanda noua inca merge la adresa veche de email."

**Sarcina ta:** Scrie bug report-ul pentru acest scenariu. Include:
- De ce acesta este un bug de Date si nu pur unul de UI (UI-ul spune adevarul — ceva din aval nu)
- Ce ai verifica pentru a investiga asta (indiciu: aceasta se leaga de skill-urile SQL din Saptamana 2 — ai interoga valoarea reala de email stocata, nu doar sa ai incredere in UI)
- Ce severity ai atribui si de ce

---

## Checklist de Incheiere

- [ ] Am scris un bug report complet (sau test case care trece) pentru Exercitiul 1 (Functional)
- [ ] Am scris un bug report complet (sau nota UI) pentru Exercitiul 2 (UI/Vizual)
- [ ] Am scris un bug report simulat complet pentru Exercitiul 3 (Performanta)
- [ ] Am scris un bug report simulat complet pentru Exercitiul 4 (Securitate)
- [ ] Am scris o nota de usability cu rationament pentru Exercitiul 5 (Usability)
- [ ] Am scris un bug report de compatibilitate pentru Exercitiul 6 (Compatibilitate)
- [ ] Am scris un bug report simulat complet pentru Exercitiul 7 (Date/Baza de date)

Odata ce toate cele 7 sunt gata, vei avea un mic esantion de scriere care acopera fiecare tip major de bug — material de portofoliu cu adevarat util, din moment ce majoritatea candidatilor entry-level arata doar bug-uri functionale.
