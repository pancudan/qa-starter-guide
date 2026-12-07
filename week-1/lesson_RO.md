# Lectia Saptamana 1 — Fundamentele QA

Aceasta lectie acopera cele 8 concepte de baza din checklist-ul Saptamanii 1, bazata pe terminologia ISTQB CTFL v4.0, dar axata pe exemple practice si reale, nu pe pregatire pentru examen. Fiecare sectiune se incheie cu o auto-verificare rapida — fa quiz-ul corespunzator dupa aceea ca sa confirmi ca a ramas informatia.

---

## 1. Ce este un Bug/Defect?

**Definitie:** Un defect este o eroare intr-o componenta sau sistem care poate cauza esecul acesteia in a-si indeplini functia ceruta. Cand un defect cauzeaza o diferenta observabila intre comportamentul actual si cel asteptat, aceasta se numeste **failure** (esec/defectiune).

Lantul este: **Eroare** (greseala umana) → **Defect** (eroare in cod/sistem) → **Failure** (problema vizibila, observabila).

### Exemplu practic
Un dezvoltator scrie gresit calculul unei reduceri (`pret * 1.1` in loc de `pret * 0.9`) — aceasta este **eroarea**. Linia de cod defectuoasa care ramane in codebase este **defectul**. Cand un client aplica o reducere de 10% si este taxat *mai mult* in loc de mai putin, acesta este **failure-ul** — lucrul pe care il raportezi efectiv ca bug.

### De ce conteaza in practica
Cand scrii un bug report, documentezi **failure-ul** — ce ai observat. De obicei nu stii inca cauza principala (defectul); aceasta ramane pentru dezvoltator sa o gaseasca. Nu ghici "de ce" in bug report — doar descrie ce s-a intamplat.

**Auto-verificare:** Poti deosebi un bug de o functionalitate lipsa? ("Nu are dark mode" este o cerere de feature, nu un bug — nimic nu se comporta incorect, pur si simplu nu exista inca.)

---

## 2. Severity vs. Priority

- **Severity (Severitate)** = impactul tehnic/functional al defectului asupra sistemului.
- **Priority (Prioritate)** = cat de urgent trebuie reparat, dintr-o perspectiva de business/planificare.

Acestea sunt **independente** — una nu o determina pe cealalta.

### Exemplu practic
| Scenariu | Severity | Priority | De ce |
|---|---|---|---|
| Aplicatia se blocheaza la deschiderea unui meniu de setari folosit de 0.1% din utilizatori | Mare | Mica | Tehnic sever, dar aproape nimeni nu intalneste problema |
| Greseala de scriere in numele companiei pe homepage, cu 1 zi inainte de un lansare majora | Mica | Mare | Nesemnificativ tehnic, dar urgent din punct de vedere al reputatiei chiar acum |
| Butonul de checkout nu functioneaza deloc | Mare | Mare | Sever SI urgent — blocheaza veniturile |
| Fontul e cu 1px dezaliniat pe o pagina FAQ rar vizitata | Mica | Mica | Nici tehnic, nici urgent important |

### De ce conteaza in practica
In echipe reale, Priority este adesea decisa in sedinte de triaj, nu doar de QA — implica context de business pe care QA poate sa nu-l aiba. Treaba ta ca tester este de obicei sa evaluezi corect **Severity**; Priority se atribuie adesea impreuna cu liderii de produs/dezvoltare.

**Auto-verificare:** Ai putea justifica un bug "Severitate Mare, Prioritate Mica" unui coleg sceptic?

---

## 3. Ciclul de Viata al unui Bug

Flux standard: **New → Triaged → In Progress → Fixed → Verified → Closed** (cu o ramura **Reopened** daca verificarea esueaza).

### Exemplu practic
1. Gasesti un bug unde incarcarea unei poze de profil `.png` esueaza silentios. Il loghezi: status = **New**.
2. In urmatoarea sedinta de triaj, echipa il revizuieste, atribuie Severity = Medie, Priority = Medie si il asigneaza unui dezvoltator backend. Status = **Triaged**.
3. Dezvoltatorul incepe investigatia. Status = **In Progress**.
4. Dezvoltatorul publica o solutie si marcheaza ticketul. Status = **Fixed**.
5. Re-testezi exact pasii de reproducere pe noul build. Functioneaza. Status = **Verified**.
6. Ticketul este inchis in urmatoarea lansare. Status = **Closed**.

**Dar:** daca la pasul 5 incarcarea *inca* esueaza (poate doar `.jpg` a fost efectiv reparat), nu il inchizi — il setezi la **Reopened** cu un comentariu care explica ce inca nu functioneaza, si se intoarce la **In Progress**.

### De ce conteaza in practica
Nu presupune niciodata ca "Fixed" inseamna "chiar reparat." Verificarea este treaba QA, nu a dezvoltatorului — acesta este intregul rost al existentei pasului Verified.

**Auto-verificare:** Ai putea explica cuiva de ce "Reopened" exista ca status separat de "New"?

---

## 4. Tipuri de Testare

| Tip | Scop | Exemplu |
|---|---|---|
| **Functional** | Face feature-ul ceea ce ar trebui sa faca? | Butonul "Adauga in Cos" chiar adauga produsul? |
| **Regression** | O schimbare recenta a stricat ceva ce functiona inainte? | Dupa repararea bug-ului din cos, checkout-ul inca functioneaza? |
| **Smoke** | Este acest build suficient de stabil pentru a fi testat in continuare? | Poti sa te loghezi si sa incarci homepage-ul pe noul build? |
| **Sanity** | Functioneaza *acea fix/schimbare specifica*? | Verifici doar fix-ul calculului de reducere, nimic altceva |
| **Exploratory** | Nescriptat — ce poti gasi doar folosind produsul ca un utilizator curios? | Dai click aleator prin checkout cu input-uri ciudate (emoji in campul de nume, cantitate negativa, etc.) |

### Exemplu practic
Imagineaza-ti ca tocmai a aparut un build nou. Ziua ta ar putea arata asa:
1. **Smoke test** mai intai (5 min): Ma pot loga? Se incarca homepage-ul? Pot ajunge la checkout? Daca oricare din acestea esueaza, opreste-te — respinge build-ul, nu pierde timp testand mai departe.
2. Daca smoke-ul trece, fa **sanity test** pe ticket-ul specific care ti-a fost asignat ("verifica fix-ul pentru bug-ul de reducere").
3. Apoi ruleaza suita de **regression** pe checkout, din moment ce aceasta zona a fost atinsa.
4. Cu timpul ramas, fa **exploratory testing** in jurul checkout-ului — incearca cazuri limita ciudate pentru care nimeni nu s-a gandit sa scrie un test case.

### De ce conteaza in practica
Smoke testing exista pentru a economisi timp — este un filtru rapid ca sa nu pierzi ore testand in profunzime un build care este fundamental stricat.

**Auto-verificare:** Daca ai doar 10 minute inainte ca un build sa fie lansat, ce tip de testare rulezi primul, si de ce?

---

## 5. User Acceptance Testing (UAT)

UAT este efectuat de persoanele pentru care software-ul este construit de fapt — utilizatori finali, clienti sau parti interesate de business — nu de echipa interna de QA. De obicei se intampla aproape de sfarsitul ciclului de lansare, dupa ce QA si-a facut deja propria testare.

### Exemplu practic
Echipa ta de QA termina testarea unui nou feature "export in PDF" si confirma ca functioneaza conform specificatiei. Dar in timpul UAT, un stakeholder din departamentul financiar il incearca si spune: "Tehnic functioneaza, dar layout-ul PDF-ului nu se potriveste cu formatul nostru real de factura — e inutil pentru noi." Aceasta este o descoperire UAT valida, chiar daca nimic nu era "stricat" dintr-o perspectiva pur de testare functionala.

### De ce conteaza in practica
Testarea QA confirma ca software-ul respecta specificatia *scrisa*. UAT confirma ca satisface nevoia *reala* — ceea ce uneori dezvaluie ca specificatia insasi a fost incompleta sau gresita. Ambele conteaza, si nu sunt aceeasi verificare.

**Auto-verificare:** Poti da un exemplu de ceva care ar putea trece testarea QA dar totusi esua la UAT?

---

## 6. SDLC si Unde se Incadreaza QA

**SDLC** = Software Development Life Cycle (Ciclul de Viata al Dezvoltarii Software): procesul general de la planificare pana la lansare (si dupa). Scopul QA este sa fie implicat cat mai devreme posibil — aceasta se numeste "shift-left" in terminologia.

### Exemplu practic
Doua abordari pentru acelasi feature ("adauga un buton de wishlist"):

- **Implicare tarzie a QA:** Cerintele sunt scrise, feature-ul este complet construit, si QA il vede pentru prima data chiar inainte de lansare. QA descopera ca cerintele nu au specificat niciodata ce se intampla cand un utilizator delogat da click pe "wishlist" — acum exista o alergatura sa se decida si sa se construiasca acel comportament sub presiune de timp.
- **Implicare timpurie a QA (shift-left):** QA revizuieste documentul de cerinte inainte de a incepe programarea si intreaba, "Ce se intampla daca un utilizator delogat da click pe asta?" Echipa decide raspunsul *inainte* de a scrie cod, evitand complet alergatura de la final.

### De ce conteaza in practica
Cu cat o lacuna sau o ambiguitate este prinsa mai devreme, cu atat este mai ieftin de reparat. O cerinta omisa prinsa intr-o sedinta de planificare costa o propozitie de discutie. Aceeasi lacuna prinsa dupa ce feature-ul a fost construit si testat costa o re-proiectare, re-testare si o lansare intarziata.

**Auto-verificare:** De ce "shift-left" este tratat ca o practica buna si nu doar ca "munca in plus fara motiv"?

---

## 7. Bazele Agile/Scrum

- **Sprint:** O perioada fixa de timp (adesea 1-4 saptamani) in care echipa se angajeaza sa completeze un set definit de munca.
- **User story:** Un feature descris din perspectiva utilizatorului — "Ca [utilizator], vreau [scop], astfel incat [motiv]."
- **Acceptance criteria (Criterii de acceptare):** Conditiile specifice, testabile care definesc cand un user story este "gata."

### Exemplu practic
**User story:** "Ca un client care revine, vreau sa vad comenzile mele anterioare, astfel incat sa pot re-comanda produse usor."

**Acceptance criteria** ar putea fi:
- Utilizatorii logati vad un link "Istoric Comenzi" in meniul contului lor.
- Click pe el arata ultimele 12 luni de comenzi, cele mai noi primele.
- Fiecare comanda arata data, produsele si pretul total.
- Un buton "Re-comanda" adauga toate produsele din acea comanda inapoi in cos.

De aici, tu (QA) poti scrie direct test case-uri: Ce se intampla daca sunt zero comenzi anterioare? Ce se intampla daca un produs dintr-o comanda anterioara este acum discontinuat — "Re-comanda" mai functioneaza partial? Acceptance criteria iti ofera o tinta concreta, testabila in loc de intentie vaga.

### De ce conteaza in practica
User story-urile vagi ("fa pagina de cont mai buna") sunt netestabile. Acceptance criteria clare transforma o poveste in ceva ce QA poate efectiv verifica pass/fail.

**Auto-verificare:** Ai putea scrie 3 test case-uri direct din exemplul de acceptance criteria de mai sus?

---

## 8. Manual vs. Automation QA

- **Testarea manuala** straluceste acolo unde judecata umana conteaza: exploratory testing, usability si feature-uri care inca se schimba frecvent.
- **Testarea automatizata** straluceste acolo unde testele sunt stabile si repetitive: suite de regression care ruleaza la fel, iar si iar, lansare dupa lansare.

### Exemplu practic
O echipa construieste un flux de checkout care se schimba saptamanal in timpul dezvoltarii timpurii (se adauga noi metode de plata, UI-ul inca se schimba). Automatizarea testelor pentru el acum ar insemna rescrierea scripturilor de automatizare in fiecare saptamana — un schimb pierzator. Testarea manuala are mai mult sens aici.

Sase luni mai tarziu, checkout-ul este stabil si neschimbat, dar inca trebuie re-verificat inainte de fiecare lansare ca sa te asiguri ca nimic nu s-a stricat. Acum automatizarea se plateste — o scrii o data, o rulezi de sute de ori aproape gratuit.

### De ce conteaza in practica
Decizia nu este "manual vs. automatizare" ca filozofie — este "ce are nevoie *acest test specific* chiar acum?" Majoritatea echipelor reale de QA folosesc ambele, alegand in functie de situatie in loc sa aleaga o abordare unica pentru toata compania.

**Auto-verificare:** Ai automatiza un test pentru un feature inca in redesign activ saptamanal al UI-ului? De ce sau de ce nu?

---

## Incheiere

Acum ai o intelegere practica a celor 8 concepte din Saptamana 1, nu doar definitii. Fa quiz-urile din `week-1/quizzes/` ca sa-ti verifici retentia — incepe cu quiz-urile individuale pe concepte, apoi incearca quiz-ul final care le combina pe toate 8.
