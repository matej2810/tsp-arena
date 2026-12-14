# Arena heurističkih algoritama za problem trgovačkog putnika

Seminarski rad iz kolegija **Napredne tehnike programiranja**
Fakultet primijenjene matematike i informatike, Osijek

**Autor:** Matej Jurec
**Verzija Pythona:** 3.12

## Opis teme

Program s grafičkim web sučeljem (NiceGUI, otvara se u pregledniku) u kojem se više heurističkih algoritama natječe u rješavanju problema trgovačkog putnika (TSP) na istoj instanci:

- genetski algoritam,
- simulirano kaljenje,
- optimizacija kolonijom mrava,
- tabu pretraživanje.

Instance se mogu učitati iz standardnog formata TSPLIB (s poznatim optimalnim rješenjem) ili generirati nasumično. Svaki algoritam izvodi se u zasebnom procesu, a sučelje uživo prikazuje trenutno najbolju turu svakog algoritma i graf konvergencije prema optimumu. Korisnik može podešavati parametre algoritama i kombinirati različite operatore mutacije i križanja. Rezultati se spremaju u bazu i mogu se uspoređivati kroz više pokretanja.

## Elementi kolegija

- **PEP 8, PEP 484, PEP 526**: uredan kod s potpunim type hintovima i anotacijama.
- **Dekoratori**: registracija algoritama u sučelje, mjerenje vremena, logiranje iznimki, memoizacija.
- **Closures**: rasporedi hlađenja za simulirano kaljenje, generator nasumičnih instanci.
- **Interfaces, Protocols i ABC**: zajedničko sučelje za heuristike, operatore i učitavanje instanci.
- **Concurrency**: paralelno izvođenje algoritama u procesima, dretva za prijenos napretka u sučelje, asyncio u sučelju te usporedba sekvencijalnog izvođenja, dretvi, procesa i korutina.
- **Doctest i unittest**: provjera ispravnosti tura i operatora te usporedba s egzaktnim rješenjem na malim instancama.
- **Design patterns i metaprogramiranje**: Strategy, Observer i automatska registracija klasa.
