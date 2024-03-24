# 1. Uvod
## 1.1. Svrha
Specifikacija softverskih zahtjeva za softver namijenjen praćenju preferencija studenata i kvalitete hrane u studentskom restoranu Studentskog centra Varaždin (SCVZ) je dokument koji je sastavljen na temelju inicijalnih korisničkih zahtjeva od strane Studentskog centra Varaždin (SCVZ). Glavna svrha ovog dokumenta je pružiti smjernice projekt menadžerima, dizajnerima, programerima i testerima kako bi razvili, dizajnirali, implementirali i provjerili softversko rješenje u skladu s postavljenim zahtjevima. Također, ovaj dokument služi kao osnova ugovora između naručitelja (SCVZ) i izvođača (odabranog poduzeća). Stoga, ciljana publika ovog dokumenta obuhvaća naručitelje, kao i članove projektnog tima.

Struktura ovog dokumenta slijedi smjernice definirane u IEEE 830-1998 Recommended Practice for Software Requirements Specifications.[^1]

## 1.2. Opseg
Softversko rješenje nazvano "SCVZ Menza Plus" ima za cilj unaprijediti iskustvo studenata s obrocima u studentskom restoranu u Varaždinu putem implementacije potpuno novog informacijskog sustava. Ovo rješenje će biti primijenjeno u kontekstu upravljanja narudžbama, recenzijama obroka, praćenjem studentskih preferencija te generiranja izvještaja o performansama i potrebama restorana.
Studenti će se u aplikaciju moći prijaviti preko svog AAI Edu korisničkog računa koji je povezan sa sustavom Informacijskim sustavom studentskih prava (ISSP) ili ručno na temelju JMBAG-a i unaprijed zadane lozinke. Aplikacija će omogućiti studentima da ocjenjuju kvalitetu i količinu obroka u rasponu od 1 do 5 te praćenje ocjena pojedinih jela. Korisnici će na kraju moći ostaviti svoj vlastiti komentar na jelo koje ocjenjuju. Da bi se spriječila zloupotreba sustava, student može recenzirati svaku narudžbu samo jednom, pri čemu u sustavu mora postojati narudžba povezana s tim studentom za određeno jelo kako bi dao recenziju. Dodatno, svaki student koji recenzira obrok unutar 24 sata od konzumacije bit će nagrađen poklon bodovima koji se mogu pretvoriti u kupone. Kuponi se mogu iskoristiti za plaćanje sljedećih obroka, te se nakon plaćanja smanjuje saldo kupona. Također će biti implementirana mogućnost naručivanja à la carte obroka putem aplikacije kako bi se smanjilo vrijeme čekanja. Aplikacija će omogućiti korisnicima praćenje statusa svojih narudžbi mogući statusi prikazani su u sljedećoj tablici.


|Statusi|
|------------|
|Narudžba zadana|
|U obradi|
|Jelo pripremljeno|
|Posluženo|

Osim narudžbi putem aplikacije zaposlenici će moći evidentirati uobičajene narudžbe napravljene na blagajni, a pri tome mora se zabilježiti kojem studentu narudžba pripada prema identifikacijskom broju X-ice (tj. prema JMBAG-u). Radi lakše evidencije, aplikacija će omogućiti samo upis narudžbe cijelog menija. Neće biti moguće naručivati pojedine stavke. Zaposlenici menze moći će definirati katalog svih dostupnih jela prema popisu jela koji se nalazi na stranicama informacijskog sustava studentskih prava (ISSP). Za svaki dan u tjednu definirat će se tri menija, gdje svaki od njih mora imati po jednu od stavki iz svake od sljedećih kategorija:

|Stavke menija|
|------------|
|Juha|
|Glavno jelo|
|Prilog|
|Desert|


Voditelju menze će biti dostupna evidencija narudžbi, kao i izvještaji o ocjenama i recenzijama studenata za pojedina jela. Osim toga zaposlenici će kroz modul za izvještavanje imati uvid u najpopularnija jela za promatrano razdoblje i izvještaj o brzini pripreme hrane.

Aplikacija se neće baviti financijskim transakcijama između korisnika i restorana niti će sadržavati funkcionalnosti koje nisu povezane s upravljanjem obrocima i ocjenjivanjem hrane.

Očekivane dobrobiti i poboljšanja uključuju povećanje zadovoljstva studenata obrocima u studentskom restoranu, stalno poboljšanje kvalitete usluge i ponude hrane na temelju povratnih informacija studenata te smanjenje vremena čekanja tijekom kritičnih sati u menzi putem narudžbi unutar aplikacije.

## 1.3. Definicije, akronimi i skraćenice
SCVZ - Studentski centar Varaždin, organizacija koja upravlja studentskim restoranom.

Recenzija obroka - Ocjena i povratne informacije studenata o kvaliteti obroka koje su konzumirali.

Ocjena obroka - Numerička ocjena koja opisuje zadovoljstvo studenata okusom i količinom hrane.

À la carte - Na francuskom jeziku znači "prema jelovniku", označava mogućnost odabira pojedinačnih stavki iz ponude umjesto fiksnog obroka.

À la carte narudžbe - Narudžbe koje omogućuju korisnicima da odaberu pojedinačne stavke iz jelovnika umjesto fiksnog obroka.

X-ica - službena identifikacija koju studenti dobivaju od svoje visokoškolske ustanove i obično sadrži osnovne informacije o studentu, poput imena, prezimena, fotografije, JMABG-a, te ime visokoškolske ustanove.

JMBAG – Jedinstveni matični broj akademskog građana. To je jedinstveni identifikacijski broj dodijeljen svakom studentu u Republici Hrvatskoj.

Narudžba cijelog menija - Narudžba koja uključuje sve stavke iz jelovnika umjesto pojedinačnih jela.

Modul za praćenje statusa narudžbe - Aplikacija koja omogućuje korisnicima praćenje statusa njihovih narudžbi u stvarnom vremenu.

Meni - Popis jela dostupnih u studentskom restoranu.

Jednokratna recenzija - Recenzija koja se može dati samo jednom za određenu narudžbu.

Nagradi bodovi za recenzije - Nakon stvaranja recenzije, korisnicima se dodjeljuju poklon bodovi koji se mogu pretvoriti u kupone za plaćanje narudžbi.

Kuponi - Voucheri koje korisnici mogu koristiti za plaćanje narudžbi u menzi.

Modul za izvještavanje - Zaposlenicima je omogućeno praćenje najpopularnijih jela te izvještavanje o brzini pripreme, što može sugerirati potrebu za prilagodbom ponude ili izbacivanjem određenih stavki iz À la carte ponude.

Indikator brzine pripreme - Mjera koja pokazuje koliko brzo se određeno jelo priprema u restoranu.

ISSP - Informacijski sustav studentskih prava kojeg je razvilo Sveučilišni računski centar Sveučilišta u Zagrebu (Srce)

AAI Edu korisnički račun - Autentifikacijska i autorizacijska infrastruktura sustava znanosti i visokog obrazovanja u Republici Hrvatskoj kojeg je razvilo Sveučilišni računski centar Sveučilišta u Zagrebu (Srce)

## 1.4. Reference
[^1]: “830-1998 - IEEE Recommended Practice for Software Requirements Specifications.” IEEE, 1998. [Online]. Available: http://ieeexplore.ieee.org/servlet/opac?punumber=5841 
2. Dokument opisa problemske domene 
3. Popis jela https://issp.srce.hr/home/popisjela
4. AAI Edu: https://moj.aaiedu.hr

## 1.5. Struktura dokumenta
U drugom poglavlju kontekstualiziramo SCVZ Menza Plus aplikaciju, opisujući njegovu interakciju s korisnicima, drugim sustavima, softverskim rješenjima, hardverom i komunikacijskim tehnologijama. Nadalje, sažeto prezentiramo osnovne funkcije, karakteristike korisnika te potencijalna ograničenja koja mogu utjecati na razvoj softverskog rješenja.

U trećem poglavlju definiramo funkcionalne zahtjeve za SCVZ Menza Plus aplikaciju na detaljnoj razini, dovoljnoj dizajnerima i programerima za početak razrade i implementacije rješenja, kao i testerima za planiranje testnih slučajeva.

Četvrto poglavlje posvećeno je nefunkcionalnim zahtjevima za SCVZ Menza Plus aplikaciju koje dizajneri i programeri trebaju uzeti u obzir prilikom razrade arhitekture, odabira implementacijskih tehnologija i pristupa.

U petom poglavlju vizualno prikazujemo interakciju korisnika s SCVZ Menza Plus-om putem skica grafičkog korisničkog sučelja.


# Općeniti opis
## Perspektiva proizvoda
## Funkcije proizvoda
## Karakteristike korisnika
## Ograničenja
## Pretpostavke i ovisnosti
## Ostalo

# Funkcionalni zahtjevi
## Dinamika realizacije zahtjeva (engl. Apportioning of requirements)

# Nefunkcionalni zahtjevi 
## Izgled softvera
## Upotrebljivost softvera
## Performanse softvera
## Izvođenje softvera i okruženje
## Sigurnost i privatnost
## Ostalo

# Skice zaslona

