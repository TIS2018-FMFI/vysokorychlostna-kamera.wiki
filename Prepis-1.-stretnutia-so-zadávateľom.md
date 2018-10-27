# Prepis 1. stretnutia so zadávateľom
<br>
lepšie formátovaný prepis sa nachádza na [Google Drive](https://docs.google.com/document/d/1pVuujshku4jLbIdylH4Sijh0F8hTJOOS_k4rp7xdEpQ/edit#)
<br>
**Konrád** celá 1. nahrávka:<br>
dostaneme od nich hardware, usb-čkovú kameru, objektív
SDK tiež od nich dostaneme, ktoré sa dá zadarmo stiahnuť
rozdelenie práce sa dohodneme my medzi sebou
Kamera je CCD, kamery takého typu (aj CMOS global shutter) majú takú vlastnosť, že keď im zmenšíme rozlíšenie, tak tá kamera dokáže natáčať rýchlejšie (je to vlastnosť senzoru a FPGA-čka ktorá je v tej kamere) - takto vieme z bežnej kamery urobiť vysokorýchlostnú kameru, za podmineku, že zredukujeme vyčítanú plochu.
Vyčítaná plocha sa štandardne označuje ako ROI (region of interest). Keď budeme čítať technický manuál k tej kamere, tak si tam nájdeme aj aké sú tie zrýchlenia. Rastie to skoro lineárne. Má aj nejaký limit (je to obmedzenie FPGA-čka, ktorá je v kamere), to nájdeme tiež v manuále.
Tá kamera nie je bežná, je to priemyselná kamera, ktorá sa používa v machine vision aplikáciach nemeckého výrobcu.

dokumentácia, funkcionality, výber zóny snímania/nahrávania, automatická detekcia požadovaných dejov tam nemá byť (ak budeme mať veľa času, tak môžme s tým pohrať), pomalobežné prehrávanie

Tá aplikácia by mala robiť, že pripojíme kameru, zdetekujeme (čiže treba nejaká enumerácia pripojených kamier), vyberieme si tú kameru, s ktorou budeme pracovať, otvoríme si ju na komunikáciu a bude z nej ťahať obraz. Ten obraz nemusíme bezpodmienečne zobrazovať tak rýchlo ako ho ťaháme, čiže budeme mať nejaký live streaming (v prípade vysokorýchlostnej kamery je to 300 fps, ale môžeme to robiť menej, ale ukladať to musíme tou rýchlosťou ako ??? (3:58 to hovorí)
Pre nás veľké zjednodušenie je, že dostaneme SDK a tam už sú príklady, ktoré robia niečo veľmi podobné (je tam príklad, ktorý enumeruje, ktorý dokáže zobrazovať, možno sú tam nastavenia tej kamery, nejaká expozícia, základné vlastnosti, ako napr. vyváženie bielej). Tieto veci tam budeme používať.
Naša pridaná hodnota bude výber zóny snímania, čiže si vyberieme nejaký drag and drop obdĺžník v live obraze ktoré chcem snímať a ostatné oreže. Ten mu nejak nastaví, že set ROI a povie to mu najký x y offset a povie mu šírku a výšku a bude nám vrácať už iba ten obraz. 
Nahrávanie sa ukladá v nejakom obrázkovom formáte.
Pomalobežné prehrávanie - dá sa nastaviť rýchlosť prehrávania.


**David** 0-6:59 min 2. nahrávka:<br>

Vlastnosti SW:

* nahravanie
* menenie velkosti obrazu(ROI) a menenie fps
* ukladanie na disk        
* priamy obrazovy prenos z kamery
* prehravanie uloženého videa s výberom rýchlosti

Kamera je hardverovi device, ktori vam vracia obraz, vy si mozete nakodovat celu komunikaciu, ale na toto dostanete SDK od vyrobcu ktora riesi tu lowlevel komunikaciu. 
Mozno budeme pouzivat OpenCV -> free kniznica, zapuzdruje pracu s akymkolvek obrazom, je k tomu dobrá dokumentacia.
V ramci SDK existuje exampel, ktory si spustite a pozriete. VimbaViewer -> opensource softver, ktory prezentuje vsetky moznosti s kamerami (zly save). Vieme ju pouzit ako priklad.
Ukladanie do .png.


**Emil** 7-13:59 min 2. nahrávka<br>

Dostaneme HW, SDK
zadávateľovi pošleme katalóg požiadaviek, on ho okomentuje a spravíme druhú iteráciu
vimba viewer je ukážkou použitia SDK
náš SW by mal fungovať podobne ako Wimba, akurát rozšírený o funkcionalitu vysokorýchlostného snímania
Vysokorýchlostného snímanie, dosiahneme zmenšením ROI
kamera vo VGA má 300fps, na menšom ROI môže mať 800-1000 fps

Vytvárame GUI. Problém si môžeme rozdeliť na:
enumerácia kamier
používateľ si vyberie, ktorú kameru chce použiť
nastavenie kamery
zmeny nastavení vidíme na life feede
výber ROI
nemodálne okno, ktoré sa dá posúvať
napr. expozícia a 3-4 ďalšie zákl. funkcionality, podľa toho, čo ponúkne kamera
ukladanie
button na record a stop
po spustení nahrávania sa vygeneruje folder s timestampom, kde sa budú ukladať obrázky v nekomprimovanom formáte (.png)
obrázky tiež môžu mať timestamp - ten chodí z kamery
voliteľné - urobiť ukladanie do video formátu, ale to je konverzia z .png
prehrávanie
po kliknutí na play si používateľ vyberie čo chce prehrať
prehrávanie musí mať nastaviteľnú rýchlosť prehrávania, prípadne koľký frame
prehrávanie môže fungovať na zobrazovaní obrázkov, nemusí to byť video
Pri spustení aplikácie vidíme freeznutý jeden image, môžeme spustiť lifefeed, nahrávanie, otvoriť nastavenia.


**Kubo** 14-koniec 2. nahrávka:<br>

vimba viewer - príklad použitia kniznice (vimba SDK) 
príklady ako nastavovanie parametrov, získavanie obrazu 
nie je vhodne použit ho ako základ nášho programu
umožňuje prístup ku všetkým vlastnostiam kamier od veľa výrobcov
problém pre nás môže byť (vysokorýchlostné) ukladanie do pamäti, asi si budeme musieť vyrobiť nejaký buffer v pamäti a potom ukladať na disk pretože rovno ukladať na disk nebude stíhať disk zapisovat = vymyslieť dobrý algoritmus
tento typ SW je veľmi špecifický a preto ho na internete asi nenájdeme ale veľmi podobné sú SW s “timelapse”
máme najprv spraviť zoznam požiadaviek ktorý sa následne odsúhlasí a potom sa spraví katalóg ktorý bude špecifickejší
na prvom stretnutí sa nerieši kde je aké tlačítko
feature list sa odsúhlasuje na to aby keď zákazník bude chcieť niečo zmeniť počas vývoja a nebolo to vo feature liste tak sa to musí zvlášť naceniť, lebo je to niečo naviac
vyvoj musí mať nejaké fázy a pokiaľ niektorú preskočíme tak na nám to môže vypomstiť
máme si cez tie fázy prejsť čo najpoctivejšie, aj keď povaha tohto projektu si to nevyžaduje, samozrejme mohli by sme si tu teraz sadnúť na ďalšiu hodinu a rozkreslíme si to tak to máme za hodinu vyriešené ale to nie je úlohou tohto
UML nie je dobré robiť na príliš zložitých projektoch
my sme akoby na prezentácií náško produktu a ukazujeme ho potencionálnemu zákaznikovi
16teho im pošleme zoznam požiadaviek na odsúhlasenie
v prebehu budúceho týždňa nám nechajú na fakulte HW

