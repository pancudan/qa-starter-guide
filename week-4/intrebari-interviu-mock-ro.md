# Intrebari Interviu Mock — QA Entry-Level

Acestea sunt organizate in 4 sectiuni, potrivindu-se cu ce testeaza cel mai des interviurile QA entry-level: fundamente, unelte, scenariu/practic si comportamental. Exerseaza raspunzand cu voce tare, nu doar in cap — exista o diferenta reala.

Pentru fiecare intrebare, o nota scurta despre ce include un raspuns puternic este data mai jos (nu un raspuns scriptat — foloseste propriile tale cuvinte).

---

## Sectiunea 1: Fundamente QA

**1. Care este diferenta dintre un bug si un defect?**
*Un raspuns puternic noteaza ca acestea sunt in general folosite interschimbabil in practica — nu complica prea mult, dar arata ca stii distinctia formala (eroare → defect → failure) daca esti intrebat mai departe.*

**2. Explica diferenta dintre Severity si Priority, cu un exemplu.**
*Foloseste propriul tau exemplu, nu unul memorat — de ex., ceva din propriile tale bug report-uri de portofoliu. Arata intelegere reala, nu doar recitare.*

**3. Parcurge-ma prin ciclul de viata al unui bug.**
*New → Triaged → In Progress → Fixed → Verified → Closed (+ Reopened). Mentioneaza *de ce* conteaza Verified — ca QA, nu dezvoltatorul, confirma fix-ul.*

**4. Care este diferenta dintre regression testing si retesting?**
*Retesting confirma ca fix-ul specific al bug-ului functioneaza (similar cu "sanity testing" pe acel caz unic). Regression testing verifica ca fix-ul nu a stricat nimic altceva in apropiere.*

**5. Care este diferenta dintre smoke testing si sanity testing?**
*Smoke = verificare larga, rapida ca un build este suficient de stabil pentru a fi testat in continuare. Sanity = verificare ingusta ca un fix/feature specific functioneaza.*

**6. Ce este exploratory testing si cand l-ai folosi?**
*Testare nescriptata condusa de judecata/curiozitatea testerului. Buna pentru gasirea problemelor neasteptate, in special devreme sau cand documentatia este incompleta.*

**7. Care este diferenta dintre testarea manuala si cea automatizata? Cand ai alege una in locul celeilalte?**
*Foloseste propriul tau rationament din Saptamana 1 — manual pentru feature-uri exploratorii/usability/frecvent schimbate; automatizare pentru verificari de regression stabile, repetitive.*

---

## Sectiunea 2: Unelte

**8. Ai folosit Jira (sau o unealta similara)? Cum ai folosi-o pentru a urmari un bug pe care tocmai l-ai gasit?**
*Mentioneaza tipurile de issue, completarea severity-ului si intelegerea workflow-ului/statusului prin care trece bug-ul. Daca nu ai folosit-o profesional, spune asta onest, dar vorbeste despre practica pe care ai facut-o.*

**9. Care este diferenta dintre un request GET si unul POST?**
*GET recupereaza date fara a schimba nimic; POST creeaza ceva nou. Arata cunostinte de baza despre API chiar si pentru un rol QA manual.*

**10. Ce inseamna un cod de status 404? Dar 500?**
*404 = resursa negasita (o problema de partea clientului gasind lucrul). 500 = eroare de partea serverului in timpul procesarii request-ului.*

**11. Poti scrie un query SQL simplu pentru a gasi toti utilizatorii cu un status specific?**
*`SELECT * FROM users WHERE status = 'active';` — daca te blochezi pe sintaxa exacta, explica logica (filtreaza randurile unde o coloana se potriveste cu o valoare) — asta arata totusi intelegere.*

**12. De ce ar avea nevoie un tester QA sa stie Git, chiar daca nu scrie cod?**
*Pentru a trage cel mai recent build/branch de testat, a intelege ce s-a schimbat recent (util pentru investigarea bug-urilor) si potential a mentine scripturi de test intr-un repo partajat.*

---

## Sectiunea 3: Intrebari de Scenariu si Practice

**13. Parcurge-ma prin cum ai testa un formular de login.**
*Raspunsurile bune merg dincolo de "introdu credentiale valide/invalide" — mentioneaza cazuri limita: campuri goale, input de tip SQL injection, sensibilitate la majuscule, mascarea campului de parola, comportamentul "remember me", blocarea contului dupa incercari esuate, etc.*

**14. Gasesti un bug, dar un dezvoltator spune 'asta nu e bug, asa e menit sa functioneze.' Ce faci?**
*Arata maturitate sa spui: verifica impreuna cerintele/specificatia reala, nu te certa din opinie. Daca cerintele sunt ambigue, chiar asta ar putea merita semnalat.*

**15. Cum ai prioritiza testarea daca ai avea doar 2 ore inainte de o lansare?**
*Smoke test mai intai (este build-ul stabil deloc?), apoi concentreaza-te pe zonele cu cel mai mare risc/cele mai folosite, apoi orice timp ramas pentru acoperire mai larga. Arata gandire bazata pe risc, nu doar "as testa totul in mod egal."*

**16. Descrie un bug pe care l-ai gasit (poate fi din portofoliul tau) si parcurge-ma prin cum l-ai raportat.**
*Aceasta este sansa ta sa prezinti literalmente munca din portofoliu. Structureaza-ti raspunsul: ce testai, ce ai gasit, cum ai determinat severitatea, ce includea raportul.*

**17. Cum ai testa ceva atat de simplu precum functia 'adauga' a unui calculator?**
*O intrebare clasica de tip "testeaza profund lucrul evident". Raspunsurile bune acopera: numere pozitive, numere negative, zero, zecimale, numere foarte mari, input non-numeric, input gol — aratand gandire de tip boundary si edge case.*

**18. Daca ai gasit un bug care apare doar pe Safari dar nu pe Chrome, cum l-ai raporta?**
*Aceasta testeaza intelegerea bug-urilor de compatibilitate din Saptamana 3 — accentueaza notarea versiunilor exacte de browser/OS, si ca acest detaliu conteaza pentru ca dezvoltatorul sa il poata reproduce.*

---

## Sectiunea 4: Intrebari Comportamentale

**19. De ce esti interesata de QA?**
*Fii autentica — nu are nevoie de o poveste dramatica, doar motivatie onesta (atentie la detalii, placerea de a rezolva probleme, placerea ideii de a imbunatati calitatea produsului, etc.)*

**20. Spune-mi despre un moment cand a trebuit sa explici ceva tehnic cuiva netehnic.**
*Daca nu ai un exemplu profesional, orice exemplu functioneaza — explicarea unui hobby, ajutarea unui membru de familie cu tehnologia, meditatii, etc. Skill-ul testat este claritatea comunicarii, nu contextul specific.*

**21. Cum gestionezi dezacordul cu un dezvoltator sau coleg despre daca ceva este un bug?**
*Accentueaza discutia bazata pe dovezi (verificarea cerintelor impreuna) in loc de "as insista pur si simplu ca am dreptate" sau "as lasa-o balta."*

**22. QA poate implica munca repetitiva (re-testarea acelorasi lucruri in mod repetat). Cum ramai concentrata si minutioasa cu sarcini repetitive?**
*Raspunsurile oneste despre strategii personale (checklist-uri, pauze, variarea abordarilor de testare) sunt primite mai bine decat a pretinde ca nu e niciodata o provocare.*

**23. Spune-mi despre un moment cand ai facut o greseala. Ce ai invatat?**
*Alege ceva real si mic daca nu ai inca experienta QA profesionala — scopul este sa arati responsabilitate si o mentalitate de crestere, nu un istoric perfect.*

---

## Sfaturi pentru Folosirea Acestei Liste

- Nu memora raspunsuri scriptate cuvant cu cuvant — intervievatorii observa cand raspunsurile suna robotic. Intelege rationamentul, apoi explica-l cu propriile cuvinte de fiecare data.
- Exerseaza intrebarile din Sectiunea 3 (Scenariu) cu voce tare in special — acestea sunt de obicei unde candidatii se lupta cel mai mult, din moment ce necesita gandire rapida mai degraba decat recitarea unei definitii.
- Pentru Sectiunea 4 (Comportamental), este in regula sa iti iei un moment scurt sa te gandesti la un exemplu real inainte sa raspunzi — mai bine decat sa fortezi un exemplu slab imediat.
