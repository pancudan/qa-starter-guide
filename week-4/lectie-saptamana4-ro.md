# Lectia Saptamana 4 — Lustruirea Portofoliului si Inceperea Aplicarii

Pana acum ai bug reports, test cases, practica de quiz-uri si exercitii de tipuri de bug din Saptamanile 1-3. Aceasta saptamana este despre impachetarea tuturor acestora intr-un ceva la care un hiring manager chiar se va uita, si inceperea contactarii companiilor.

---

## 1. Finalizarea Portofoliului

Un portofoliu QA pentru un rol entry-level nu trebuie sa fie uriaș — trebuie sa fie **curat, organizat si sa demonstreze gandire reala**, nu doar volum.

**Ce sa incluzi:**
- 5-10 din *cele mai bune* bug report-uri ale tale (nu toate cele 20-30 pe care le-ai scris — calitate peste cantitate)
- 3-5 test case-uri bine structurate
- Un plan de test simplu (chiar si pentru un feature mic de pe SauceDemo sau similar)
- Exercitiile de tipuri de bug din Saptamana 3 — acestea sunt un diferentiator puternic din moment ce majoritatea candidatilor entry-level arata doar bug-uri functionale generice

**Exemplu practic:** In loc sa arunci fiecare bug report pe care l-ai scris vreodata intr-un folder, alege-le pe cele care arata cel mai bine varietatea: un bug functional clar, unul cu un screenshot excelent (bug UI), unul unde ai explicat clar rationamentul severity vs. priority si rapoartele simulate de securitate/performanta din Saptamana 3.

### Organizarea lui
Un repo GitHub (precum cel pe care l-ai construit deja) functioneaza bine, sau un simplu document Notion/Google Doc partajat daca GitHub pare prea tehnic pentru o anumita aplicatie. Mentine o structura clara de foldere/sectiuni astfel incat un recruiter care rasfoieste timp de 2 minute sa poata gasi rapid ce are nevoie.

---

## 2. Actualizarea CV-ului

**Ce sa adaugi:**
- Unelte pe care le-ai exersat: Jira, Postman, SQL de baza, Git
- Un link catre portofoliul tau (repo GitHub sau document) — asigura-te ca este public si ca link-ul chiar functioneaza
- Limbaj concret, specific: "Am scris 20+ bug report-uri si test case-uri structurate acoperind tipuri de bug functional, UI, performanta si securitate" este mult mai puternic decat "Familiarizat cu procesele QA"

**Exemplu practic:**
- Slab: "Am invatat despre bazele testarii software-ului."
- Puternic: "Am exersat fundamentele QA manual incluzand ciclul de viata al bug-urilor, triajul severity/priority si proiectarea test case-urilor; am construit un portofoliu public de 20+ bug report-uri si test case-uri in 7 categorii de bug-uri; am exersat bazele SQL, Jira, Postman si Git."

### De ce conteaza specificitatea
Un hiring manager care scaneaza zeci de CV-uri raspunde la afirmatii concrete, verificabile. "Familiarizat cu QA" ar putea insemna orice. Un numar ("20+ bug report-uri"), o lista de unelte si un link de portofoliu fac afirmatia verificabila si memorabila.

---

## 3. Cercetarea Companiilor Tinta

Nu fiecare aplicatie ar trebui sa fie o trimitere oarba la intamplare. Petrecerea unui pic de timp cercetand face o diferenta reala.

**Pentru fiecare dintre cele 5 companii tinta, incearca sa afli:**
- Ce produs(e) fac? (Astfel incat sa poti vorbi despre el intr-un interviu, chiar si pe scurt.)
- Au o echipa/proces QA vizibil? (Anunturile de job, LinkedIn, postarile de blog de inginerie uneori mentioneaza asta.)
- Care este dimensiunea companiei? (Startup-urile vor adesea QA mai generalist; companiile mai mari pot avea roluri QA mai definite, mai inguste.)

**Exemplu practic:** Daca aplici la o companie fintech, ai putea mentiona intr-o scrisoare de intentie sau interviu ca esti constienta ca bug-urile de acuratete a datelor (precum tipul Date/DB din Saptamana 3) sunt deosebit de critice in produsele financiare — aratand ca te-ai gandit la contextul lor specific, nu doar la QA in general.

---

## 4. Exersarea Explicarii Muncii Tale cu Voce Tare

A scrie un bug report bun si a *explica* unul clar intr-un interviu sunt skill-uri diferite. Intervievatorii adesea te roaga sa parcurgi un bug report sau o abordare de testare verbal.

**Exercitiu de practica:** Alege 2-3 din bug report-urile tale de portofoliu. Exerseaza explicarea fiecaruia cu voce tare in sub 60 de secunde: ce era bug-ul, cum l-ai gasit, de ce ai atribuit acea severitate si ce ai verifica pentru a confirma o reparatie. Inregistreaza-te daca este posibil — este inconfortabil dar cu adevarat util pentru a prinde divagari sau explicatii neclare.

---

## Incheiere

Mergi la `week-4/intrebari-interviu-mock.md` pentru un set structurat de intrebari de practica pentru interviu acoperind fundamente, unelte si intrebari bazate pe scenarii/comportamentale — cele trei domenii pe care interviurile QA entry-level le testeaza cel mai des.
