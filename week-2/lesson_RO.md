# Lectia Saptamana 2 — Unelte: Jira, Postman, SQL, Git

Aceasta lectie acopera cele 24 de sub-concepte din checklist-ul Saptamanii 2, grupate pe unealta. Fiecare sectiune are o explicatie scurta si un exemplu practic, real. Fa quiz-ul corespunzator dupa fiecare sectiune ca sa-ti verifici retentia.

---

## Jira

### 1. Tipuri de Issue-uri
Jira organizeaza munca in tipuri: **Bug** (ceva stricat), **Task** (element general de munca), **Story** (un feature din perspectiva utilizatorului) si **Epic** (o lucrare ampla care contine mai multe story-uri/task-uri).

**Exemplu practic:** Testezi un nou feature "wishlist". Feature-ul in sine este un **Epic** ("Feature Wishlist"). In interiorul lui, "Adauga buton wishlist pe pagina de produs" este un **Story**. In timp ce testezi, gasesti ca butonul nu functioneaza pe mobil — acesta este un **Bug**, logat separat si legat de story.

### 2. Workflow si Statusuri
Un workflow este secventa de statusuri prin care trece un issue — de obicei **To Do → In Progress → In Review → Done**.

**Exemplu practic:** Deschizi un ticket de bug (To Do). Un dezvoltator il preia (In Progress). Publica un fix si cere o verificare (In Review). Tu verifici ca functioneaza si il inchizi (Done). Daca echipa ta urmareste si Verified ca pas distinct, acesta ar aparea chiar inainte de Done.

### 3. Campurile Priority vs. Severity
Priority (inclus in Jira) reflecta urgenta. Severity este adesea un camp custom care reflecta impactul tehnic — acelasi concept de baza din Saptamana 1, acum aplicat in interiorul uneltei.

**Exemplu practic:** Raportezi un bug cu Severity = Mare (blocheaza aplicatia) dar lasi Priority necompletat pentru sedinta de triaj sa decida — pentru ca daca este urgent depinde de cati utilizatori sunt afectati si ce altceva este in lansare.

### 4. Filtre si JQL
JQL (Jira Query Language) iti permite sa cauti issue-uri cu conditii precise, precum `project = "APP" AND status = "To Do" AND assignee = currentUser()`.

**Exemplu practic:** In loc sa deruleze prin 200 de tichete pentru a-ti gasi bug-urile deschise, salvezi un filtru: `type = Bug AND assignee = currentUser() AND status != Done`. Acum este o vizualizare cu un singur click in fiecare dimineata.

### 5. Boards si Sprinturi
Boards-urile Scrum lucreaza in sprinturi fixe (de ex., 2 saptamani); boards-urile Kanban sunt continue, fara iteratie fixa. **Backlog-ul** contine munca neprogramata, prioritizata.

**Exemplu practic:** Echipa ta ruleaza sprinturi de 2 saptamani. Un bug pe care il raportezi azi s-ar putea sa nu fie reparat pana la *urmatorul* sprint daca cel curent este deja plin — stiind asta te ajuta sa iti setezi asteptari despre cand sa re-testezi.

### 6. Legarea Issue-urilor
Issue-urile pot fi legate ca "blocks," "is blocked by," "duplicates," sau "relates to," oferind context intre tichete.

**Exemplu practic:** Gasesti acelasi bug de login raportat de doua ori de doi testeri diferiti. In loc sa creezi un al treilea tichet, il marchezi pe cel mai nou ca "duplicate of" cel original si adaugi orice detaliu nou ca un comentariu.

---

## Postman

### 7. Request-uri si Metode HTTP
GET recupereaza date, POST creeaza, PUT actualizeaza/inlocuieste, DELETE sterge.

**Exemplu practic:** Testand un API de "creare cont," trimiti un request POST cu detaliile noului utilizator in body. Apoi trimiti un request GET la `/users/123` pentru a confirma ca contul a fost chiar creat cu datele corecte.

### 8. Raspunsuri si Coduri de Status
200 = succes, 400 = cerere incorecta (eroare client), 401 = neautorizat, 404 = negasit, 500 = eroare server.

**Exemplu practic:** Trimiti un request cu un camp obligatoriu lipsa si te astepti la un 400. Daca serverul in schimb returneaza 200 cu date gresite silentios, acesta este un bug — API-ul ar fi trebuit sa respinga clar input-ul gresit.

### 9. Headers si Parametri
Headers transporta metadate (precum `Content-Type` sau token-uri de autentificare). Parametrii de query urmeaza `?key=value`; parametrii de path sunt incorporati direct in URL (`/users/123`).

**Exemplu practic:** Un endpoint `GET /products?category=shoes&inStock=true` foloseste doi parametri de query pentru a filtra rezultatele — ai testa cu diferite combinatii, inclusiv valori invalide precum `inStock=maybe`, pentru a vedea cum gestioneaza API-ul input-ul gresit.

### 10. Collections
O Collection grupeaza request-uri conexe impreuna, reprezentand adesea un API intreg sau un flux de lucru.

**Exemplu practic:** Construiesti o Collection numita "Flux Checkout" cu request-uri in ordine: Creeaza Cos → Adauga Produs → Aplica Reducere → Checkout. Rularea lor in secventa via Collection Runner simuleaza o calatorie completa a utilizatorului.

### 11. Environments si Variabile
Environments stocheaza seturi de variabile (precum `base_url` sau `auth_token`) astfel incat sa poti schimba contextul (dev/staging/prod) fara sa rescrii fiecare request.

**Exemplu practic:** Environment-ul tau "Staging" are `base_url = https://staging.api.example.com` iar "Production" are URL-ul live. Schimband dropdown-ul, fiecare request salvat este instant directionat catre serverul corect — fara editare manuala.

### 12. Assertions si Scripturi de Test
Postman iti permite sa scrii scripturi de test bazate pe JavaScript pentru a verifica automat lucruri precum coduri de status sau date din raspuns.

**Exemplu practic:** Dupa trimiterea unui request de login, adaugi:
```javascript
pm.test("Status code is 200", () => pm.response.to.have.status(200));
pm.test("Response has a token", () => pm.expect(pm.response.json()).to.have.property("token"));
```
Acum de fiecare data cand rulezi acest request, se auto-verifica in loc sa necesite inspectie manuala.

---

## SQL

### 13. SELECT si WHERE
`SELECT` recupereaza date; `WHERE` filtreaza ce randuri se intorc.

**Exemplu practic:** Dupa trimiterea unei comenzi de test prin UI, rulezi `SELECT * FROM orders WHERE customer_email = 'test@example.com' ORDER BY created_at DESC LIMIT 1;` pentru a confirma ca comanda a fost salvata corect in baza de date, nu doar afisata corect pe ecran.

### 14. JOIN-uri
JOIN combina date din tabele conexe. INNER JOIN returneaza doar randurile care se potrivesc; LEFT JOIN include toate randurile din tabelul din stanga chiar fara o potrivire.

**Exemplu practic:** Pentru a verifica "comenzi cu numele clientilor" (date impartite in doua tabele), rulezi:
```sql
SELECT orders.id, customers.name, orders.total
FROM orders
JOIN customers ON orders.customer_id = customers.id;
```

### 15. Functii de Agregare
`COUNT()`, `SUM()`, `AVG()`, `MIN()`, `MAX()` calculeaza valori pe mai multe randuri.

**Exemplu practic:** Dupa ce rulezi un test automat care creeaza 5 comenzi, verifici `SELECT COUNT(*) FROM orders WHERE test_run_id = 'run-042';` pentru a confirma ca exact 5 au fost create — nu 4 (un request pierdut) sau 6 (un bug de duplicare).

### 16. GROUP BY si ORDER BY
GROUP BY grupeaza randurile dupa o valoare comuna (adesea cu agregate); ORDER BY sorteaza rezultatele.

**Exemplu practic:** Un dashboard pretinde ca arata "numarul de bug-uri pe severitate." Verifici independent cu `SELECT severity, COUNT(*) FROM bugs GROUP BY severity ORDER BY COUNT(*) DESC;` si compari numerele tale cu ce afiseaza dashboard-ul.

### 17. INSERT, UPDATE, DELETE
INSERT adauga randuri, UPDATE le modifica, DELETE le sterge — toate **fara** o clauza WHERE, acestea se aplica intregului tabel.

**Exemplu practic:** Trebuie sa resetezi statusul unui utilizator de test inapoi la "pending" intre rulari de teste: `UPDATE users SET status = 'pending' WHERE id = 42;` — observa clauza WHERE; omiterea ei ar reseta fiecare utilizator din tabel.

### 18. Primary si Foreign Keys
O Primary Key identifica unic fiecare rand. O Foreign Key refera Primary Key-ul altui tabel, creand o relatie.

**Exemplu practic:** Intr-un tabel `orders`, `customer_id` este o Foreign Key care indica spre `id` (Primary Key-ul) din tabelul `customers`. Aceasta relatie este exact ceea ce face posibil JOIN-ul din sectiunea 14.

---

## Git

### 19. init, clone, status
`git init` incepe un repo nou. `git clone <url>` copiaza unul existent. `git status` arata ce s-a schimbat.

**Exemplu practic:** Ti se cere sa testezi scripturi de automatizare dintr-un repo partajat. Rulezi `git clone https://github.com/team/qa-scripts.git`, apoi mai tarziu `git status` pentru a vedea daca ai facut editari locale care inca nu au fost salvate.

### 20. add si commit
`git add` pregateste schimbarile; `git commit -m "mesaj"` le salveaza ca un instantaneu in istoric.

**Exemplu practic:** Repari o greseala de scriere intr-un script de test. `git add fix_login_test.py` il pregateste, apoi `git commit -m "Fix incorrect assertion in login test"` salveaza acea schimbare cu o descriere clara pentru oricine se uita la istoric mai tarziu.

### 21. Branch-uri
Un branch este o linie independenta de dezvoltare, permitandu-ti sa lucrezi fara a afecta codul principal.

**Exemplu practic:** Actualizezi un set de scripturi de teste de regression. In loc sa le editezi direct pe `main`, creezi `git checkout -b update-regression-tests`, iti faci schimbarile acolo, si faci merge doar dupa ce sunt verificate ca functioneaza.

### 22. push si pull
`git push` incarca schimbarile tale commise; `git pull` descarca si combina schimbarile altora in copia ta locala.

**Exemplu practic:** Inainte sa incepi lucrul in fiecare dimineata, rulezi `git pull` pentru a te asigura ca ai cele mai recente scripturi de test pe care colegii le-au adaugat ieri. Dupa ce termini editarile tale, `git push` le impartaseste inapoi astfel incat echipa sa aiba si actualizarile tale.

### 23. Merge Conflicts
Un conflict apare cand doua branch-uri schimba aceleasi linii diferit. Git pauzeaza si iti cere sa rezolvi manual inainte de a face commit.

**Exemplu practic:** Tu si un coleg ati editat amandoi acelasi fisier de test case pe branch-uri diferite. Cand se face merge, Git marcheaza liniile in conflict cu markeri `<<<<<<<`. Revizuiesti ambele versiuni, decizi care (sau versiune combinata) este corecta, elimini markerii, apoi faci `git add` si `git commit` pentru a termina merge-ul.

### 24. Log si Istoric
`git log` arata istoricul de commit-uri — cine a schimbat ce, cand si de ce (prin mesajele de commit).

**Exemplu practic:** Un test care a trecut saptamana trecuta acum esueaza. Rulezi `git log --since="1 week ago" -- test_scripts/checkout_test.py` pentru a vedea exact ce s-a schimbat in acel fisier recent, ajutandu-te sa iti dai seama daca testul insusi a fost modificat sau daca prinde o regresie reala.

---

## Incheiere

Acum ai o intelegere practica a tuturor celor 24 de concepte de unelte din Saptamana 2. Lucreaza prin quiz-urile din `week-2/quizzes/` — abordeaza-le pe sectiuni de unealta, apoi termina cu quiz-ul final de 24 de intrebari pentru a confirma ca totul se leaga.
