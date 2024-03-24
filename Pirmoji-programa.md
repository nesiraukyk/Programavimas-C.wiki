## Pirmoji programa
```c++
#include <iostream>
using namespace std;

int main() {
  cout << "Labas pasauli!";
  return 0;
}
```
Pasigilinkime į kodą, kad geriau suprastume.

**Eilutė 1**: ``#include <iostream>`` yra antraščių failų biblioteka, leidžianti mums dirbti su įvesties ir išvesties objektais, tokiais kaip COUT (naudojama 5 eilutėje). Antraštės failai prideda funkcionalumo „C ++“ programoms.

**Eilutė 2**: `using namespace std` reiškia, kad mes galime naudoti objektų ir kintamųjų vardus iš standartinės bibliotekos.

Nesijaudinkite, jei nesuprantate, kaip ``#include <iostream>`` ir `using namespace std` veikia. Tiesiog galvokite, kad tai (beveik) visada pasirodo jūsų programoje.

**Eilutė 3**: tuščia eilutė. C ++ ignoruoja baltą erdvę. Bet mes jas naudosime, kad mūsų kodas būtų labiau skaitomas.

**Eilutė 4**: Kitas dalykas, kuris visada rodomas C ++ programoje, yra `int main ()`. Tai vadinama funkcija. Bet koks kodas bus vykdomas jo `{}` laužtinių skliaustų viduje.

**Eilutė 5**: COUT (tariama „See-Out“) yra objektas, naudojamas kartu su intarpų operatoriumi (<<), kad gautų/spausdintų tekstą. Mūsų pavyzdyje jis išves „Labas pasauli!“.

**Pastaba**: kiekvienas C ++ teiginys baigiasi kabliataškiu;

**Pastaba**: `int main ()` body taip pat galėtų būti parašytas taip:
`int main () {cout << "Hello world!"; return 0; }`

Atminkite: kompiliatorius ignoruoja baltas erdves. Papildomos eilutės daro kodą labiau skaitomą.

**Eilutė 6**: `return 0` užbaigia pagrindinę funkcija.

**Eilutė 7**: Nepamirškite pridėti uždarymo laužtinio skliausto `}`, kad iš tikrųjų baigtumėte pagrindinę funkciją.


***

### Praleidus standartinę vardų biblioteką
Kartais būna „C ++“ programų, veikiančių be standartinės vardų srities bibliotekos. `using namespace std` eilutė gali būti praleista ir pakeista `std` raktiniu žodžiu, po kurio seka `::` operatorius kai kuriems objektams. Pavyzdys:
```c++
#include <iostream>

int main() {
  std::cout << "Labas pasauli!";
  return 0;
}
```

***


## C++ Output (išvestis) - teksto spausdinimas
`cout` objektas kartu su `<<` operatoriumi naudojamas reikšmėms/tekstui išvesti:

```c++
#include <iostream>
using namespace std;

int main() {
  cout << "Labas pasauli!";
  return 0;
}
```
Galime pridėti tiek cout objektų, kiek norite. Tačiau atkreipkite dėmesį, kad išvesties pabaigoje neįdėjo naujos eilutės:
```c++
#include <iostream>
using namespace std;

int main() {
  cout << "Labas pasauli!";
  cout << "As mokausi c++ programavimo!";
  return 0;
}
```
## C++ nauja eilutė
**Būdas 1** - norėdami įterpti naują eilutę, galime naudoti `\n` simbolį:
```c++
#include <iostream>
using namespace std;

int main() {
  cout << "Labas pasauli! \n";
  cout << "As mokausi c++ programavimo!";
  return 0;
}
```
Du `\n` simboliai vienas po kito sukurs tuščią eilutę:
```c++
#include <iostream>
using namespace std;

int main() {
  cout << "Labas pasauli! \n\n";
  cout << "As mokausi c++ programavimo!";
  return 0;
}
```
**Būdas 2** - įterpti naują eilutę su „`endl`“ manipuliatoriumi:
```c++
#include <iostream>
using namespace std;

int main() {
  cout << "Labas pasauli!" << endl;
  cout << "As mokausi c++ programavimo!";
  return 0;
}
```
Tiek `\n`, tiek `endl` yra naudojami pereiti į kitą eilutę. Tačiau labiausiai naudojamas `\n`.


***

## C ++ komentarai
Komentarai gali būti naudojami paaiškinti C ++ kodą ir padaryti jį skaitomesnį. Jis taip pat gali būti naudojamas siekiant užkirsti kelią vykdymui bandant alternatyvų kodą. Komentarai gali būti atskirti arba daugialypiai.

### Vienos eilės komentarai
Vienos eilutės komentarai prasideda dviem pasviraisiais brūkšniais(//).
```c++
// Cia yra komentaras
cout << "Labas pasauli!";
```
Šiame pavyzdyje kodo eilutės pabaigoje naudojamas vienos eilutės komentaras:
```c++
cout << "Labas pasauli!"; // Cia yra komentaras
```
## C ++ kelių eilučių komentarai
Kelių eilučių komentarai prasideda nuo `\*` ir baigiasi `*\`.

Bet kokį tekstą tarp `/*` ir `*/` bus nepaisoma kompiliatoriaus:
```c++
/* Žemiau pateiktas kodas išves žodžius labas pasauli!
į ekraną, ir tai yra nuostabu */
`cout << "Sveikas pasaulis!";`
```

***

## Užduotys:

### 1. Parašykite programą kurį išvestų:
1. Pirmoje eilutėje Jūsų vardas;
2. Antroje eilutėje mokyklos pavadinimą;
3. Trečioje eilutėje atspausdintų tuščia eilutę;
4. Ketvirtoje eilutėje dalyko pavadinimą kurį šiuo metu mokotės.
5. Penktoje ir šeštoje eilutėje atspausdintų tuščią eilutę;
6. Šeštą eilutę šios dienos datą.
7. Paskutinėje, atskiroje eilutės pabaigoje uždėti komentarą, "Mano pirmoji programa"



   