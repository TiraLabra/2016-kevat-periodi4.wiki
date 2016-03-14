Aiheen voi keksiä itse, tai valita alla olevasta listasta itselleen mielenkiintoinen aihe. Listalla olevat aiheet ovat vain ehdotuksia, niitä voi muokata ja kehittää - lopullinen aihe sovitaan yhdessä ohjaajan kanssa.
 
### Verkot ja polunetsintä

Polunetsinnässä ohjelman tulee löytää tehokkaasti nopein/lyhin reitti verkossa kahden pisteen välillä. Hyvä artikkeli aiheesta: http://theory.stanford.edu/~amitp/GameProgramming/AStarComparison.html. Verkon pisteet voivat olla esimerkiksi katuosoitteita, joukkoliikenteen pysäkkejä tai koordinaatteja. Vaihtoehtoisesti voi esimerkiksi löytää tehokkaasti nopeimman/lyhimmän reitin labyrintistä ulos. Labyrintti voi olla tehty esimerksi ASCII-merkeistä tai piirretty kuva.

Huom: pelkkä yksittäinen hakualgoritmi kuten A\* ei riitä aiheeksi, vaan esim. vähintään kahden eri reitinhakualgoritmin vertailu. Muita algoritmeja ovat esimerkiksi Jump Point Search, B\* ja A\*:n sisarukset Iterative Deepening A\*, SMA\*, D\* (liikkuvalle maalille).

### Tiedon tiivistys

Tiedosto tulisi saada mahtumaan pienempään tilaan, miten tämä onnistuu? Toivottava lopullinen koko on 40-60% alkuperäisestä koosta. Tiedosto pitää myös pystyä avaamaan alkuperäiseen muotoon myöhemmin (häviötön pakkaus). Mahdollisia algoritmeja esimerkiksi Huffmanin koodaus, Lempel-Ziv-Welch. Pakkauksen tehokkuutta voi parantaa suorittamalla sille ensin jonkinlainen muunnos, kuten Burrows-Wheeler-muunnos.
 
### Tekoälyt

Shakki, go, laajennettu risti-nolla jne. ovat hauskoja ja haastavia pelejä. Niitä olisi kiva pelata tietokonetta vastaan, ja tehtävänäsi onkin kehittää valitsemallesi pelille tekoäly. Tekoälyn pitää pystyä pelaamaan niin ihmistä kuin itseään vastaan. Muita aiemmin tehtyjä vaihtoehtoja ovat muun muassa kivi-sakset-paperi -tekoäly, 15-pelin ratkaisija ja [Vindinium](http://vindinium.org/)-botti.

### Tietorakennevertailut

Tietorakenteita on monenlaisia, mikä olisi paras kuhunkin ongelmaan? Vertaile neljää eri tietorakennetta (esimerkiksi puita tai kekoja), joita ei ole käsitelty Tietorakenteet ja algoritmit -kurssilla. Tutki missä tilanteessa kukin on paras, eli missä tilanteessa käyttäisit kutakin rakennetta.

### Matriisilaskin

Suunnittele matriisilaskin, joka osaa operaatiot matriiseilla, kuten  yhteenlasku, kertolasku, käänteismatriisin laskeminen, determinantti, jälki, aste. Myös erilaiset matriisihajotelmat kuten singulaariarvoharjotelma ovat mahdollisia. Kertolasku tulisi mielellään toteuttaa naiivia algoritmia nopeammalla Strassenin algoritmilla.

### Säännöllisten lausekkeiden tulkki

Suunnittele säännöllisten lauseiden tulkki, joka toimii esimerkiksi äärellisten automaattien avulla. Ohjelma voi esimerkiksi tulostaa sille annetusta tiedostosta rivit, jotka säännöllinen lauseke hyväksyy. Säännöllisten lausekkeiden käytännön hyötyjä ohjelmoinnissa voi lukea esimerkiksi artikkelista http://blog.stevenlevithan.com/archives/10-reasons-to-learn-and-use-regular-expressions.

### Luolastogeneraattori

Suosituksi noussut aihe on esimerkiksi rogue-peleissä käytettävien luolien generointi. Tähän on tarjolla valmiita algoritmeja joita voi toteuttaa, mutta oma toteutus on myös täysin mahdollinen. Luolaston generointi voi joko olla etukäteen tapahtuva tai dynaamisesti pelin aikana kehittyvä pelaajan liikkumisen mukaan.

### Merkkijonoalgoritmit

Toteuta ohjelma, jolla voi nopeasti etsiä jopa gigatavujen kokoisesta tiedostosta, esiintyykö siinä tiettyä alijonoa (substring). Pienemmistä tiedostoista on mahdollista etsiä myös esimerkiksi pisimpiä toistuvia alijonoja. Aiheeseen liittyviä algoritmeja ja tietorakenteita ovat esim. Rabin-Karp, Knuth-Morris-Pratt, Manacherin algoritmi ja suffiksitaulukko. Myös esimerkiksi merkkijonojen järjestämisalgoritmien vertailu on mahdollista, esim. Burstsort, Radix sort.

### Optimointiongelmat

Ratkaise yksi tai useampia NP-täydellinen ongelma, kuten kauppamatkustajan ongelma, reppuongelma tai MAX-SAT, mahdollisimman hyvin ja nopeasti. Voit esimerkiksi ratkaista kauppamatkustajan ongelman Suomen kaupungeilla. Metaheuristiikat kuten geneettiset algoritmit, lokaali haku ja simuloitu jäähtyminen (simulated annealing) ratkaisevat suuriakin ongelmia tehokkaasti, mutta niiden antama tulos ei ole välttämättä optimaalinen. Ongelmia voi ratkaista myös esimerkiksi approksimaatioalgoritmeilla, kuten Christofideen algoritmilla kauppamatkustajan ongelmaan.

### Virtauslaskenta

Maksimivirtaus-ongelmassa (max flow) tavoitteena on löytää mahdollisimman suuri virtaus verkon alkusolmusta loppusolmuun, kun jokaisella kaarella on kapasiteetti, jota virtaus ei saa ylittää. Algoritmeja ovat esimerkiksi Edmonds-Karp ja Dinicin algoritmi. Virtauslaskennalla on paljon erilaisia toteutettavissa olevia sovelluksia, kuten kahden erillisen ryhmän optimaalinen yhteensovitus ja baseball-eliminointi: http://jeffe.cs.illinois.edu/teaching/algorithms/2009/notes/17-maxflowapps.pdf

### Salaus ja tietoturva



### Laskennallinen geometria

Laskennallisen geometrian ongelmia ovat muun muassa lähimmän pisteparin löytäminen nopeasti pistejoukosta sekä konveksin peitteen (convex hull) löytäminen pistejoukolla. Voi myös piirtää esimerkiksi Voronoin diagrammeja pistejoukoille eri metriikoilla.

### Signaalinkäsittely (kuva, ääni)

Toteuta yksi (tai useampi, riippuen vaativuudesta) signaalinkäsittelyalgoritmi, kuten nopea Fourier-muunnos, ja raportoi tuloksista. Useat signaalinkäsittelyn algoritmit hyödyntävät lineaarialgebraa ja matriisilaskentaa, joten niiden tunteminen on hyödyksi.

### Muuta kivaa (mahdollisesti vaativia)

* Logiikka: DPLL
* 3D-grafiikka: Säteenseuranta (ray tracing)
* Funktionaaliset tietorakenteet: finger tree
* Lineaarinen ohjelmointi: simplex-algoritmi
* Satunnaislukujen generoiminen