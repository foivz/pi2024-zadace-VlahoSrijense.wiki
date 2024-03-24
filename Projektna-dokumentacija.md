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


# 2. Općeniti opis
## 2.1. Perspektiva proizvoda
Aplikacija "SCVZ Menza Plus" osmišljena je kako bi poboljšala iskustvo studenata sa obrocima u Studentskom restoranu Varaždin kroz implementaciju potpuno novog informacijskog sustava. Cilj mu je upravljati narudžbama, pregledima jela, pratiti preferencije studenata i generirati izvješća o učinku i potrebama restorana. Sama aplikacija glavnu komunikaciju ima sa informacijskim sustavom studentskih prava (ISSP) koji služi za autentifikaciju studenata, omogućavajući korisnicima da se prijave putem svojih AAI Edu računa povezanih s ISSP-om. Za komunikaciju između aplikacije i ISSP-a može se odvijati preko API-ja (programska sučelja aplikacije) koje pruža ISSP za provjeru autentičnosti korisnika ili se mogu koristiti standardni web protokoli poput HTTP(S), a za ažuriranje statusa narudžbe u stvarnom vremenu, mogu se koristiti WebSocket ili slični protokoli. Također jedna od važnijih komunikacija je i sa sustavom za upravljanje bazom podataka (DBMS) koja služi za pohranu i upravljanje korisničkim podacima, narudžbama, recenzijama obroka i drugim relevantnim informacijama. Aplikacija radi i komunicira sa određenom operacijskim sustavom i komunicira s web-uslugama za provjeru autentičnosti, dohvaćanje podataka od ISSP-a i potencijalno za obavijesti i druge funkcije. Komunikacija sa hardverom je također vrlo bitna kod bilježenja narudžbi na blagajni. Sustav mora biti optimiziran i mora se integrirati sa čitaćem kartica koji čita podatke sa X-ice ili sa barkod čitačem koji skenira digitalnu X-icu osiguravajući da se narudžbe ispravno pripisuju studentima. 
## 2.2. Funkcije proizvoda
Glavne funkcije budućeg softverskog rješenja "SCVZ Menza Plus" uključuju:
- Recenziranje obroka
- Nagrađivanje korisnika
- Narudžba hrane 
- Evidencija i prikaz narudžbi
- Izvještavanje i analiza

## 2.3. Karakteristike korisnika
Korisnici budućeg softverskog rješenja "SCVZ Menza Plus" su studenti, zaposlenici menze i voditelj menze. Softver će koristiti studenti koji se hrane u studentskom restoranu u Varaždinu. Studenti će koristiti aplikaciju svakodnevno ili barem redovito tijekom studija. Oni se mogu razlikovati u razini tehničke pismenosti i iskustva s korištenjem aplikacija, ali većina će biti digitalno pismena i vješta u korištenju aplikacije.

Zaposlenici menze obavljaju zadatke kao što su priprema obroka, određivanje menija prema popisu jela, evidentiranje narudžbi i vođenje računa o stanju zaliha. Svaki zaposlenik ima različite zadatke i različite razine odgovornosti u procesu upravljanja restoranom. Oni će koristiti softver tijekom radnog vremena, što može biti svakodnevno ili prema rasporedu smjena.

Voditelj menze ima nadzor nad svim aspektima poslovanja restorana, uključujući upravljanje osobljem, jelovnikom i analizom performansi. On se razlikuje se od ostalih zaposlenika po razini odgovornosti i ovlasti te će on redovito koristiti softver kako bi pratio performanse restorana i donosio strateške odluke.

## 2.4. Ograničenja
Ograničenja koja mogu utjecati na razvoj softverskog rješenja "SCVZ Menza Plus" uključuju zakonske regulative, sigurnosne politike, pouzdanost, hardverska ograničenja prilikom korištenja na različitim uređajima i tehnička podrška. Kako softversko rješenje "SCVZ Menza Plus" podrazumijeva rad sa privatnim podatcima korisnika potrebno je osigurati da prikupljanje, pohrana i obrada podataka o korisnicima i njihovim recenzijama obroka budu u skladu s GDPR-om. Također je potrebno implementirati sigurnosne mehanizme za zaštitu korisničkih podataka, kao i zaštita od neovlaštenog pristupa sustavu. Bitno je da se osigura pouzdanost u smislu točnosti narudžbi, integriteta podataka i dostupnosti sustava. Ukoliko se aplikacija koristi na mobilnim uređajima, potrebno je uzeti u obzir ograničenja kao što su memorija, procesor i povezivost, kako bi se osiguralo glatko iskustvo korištenja. Osim toga aplikacija mora podržavati različite operativne sustave i platforme kako bi aplikacija bila dostupna širokom krugu korisnika.
## 2.5. Pretpostavke i ovisnosti
Postoje različite pretpostavke i ovisnosti koje bi mogle utjecati na zahtjeve softverskog rješenja "SCVZ Menza Plus". Naime, mogućnost promjene zakonskih zahtjeva mogla bi zahtijevati prilagodbu softvera radi usklađenosti. Osim toga, eventualni izlazak novih verzija API-ja s promijenjenim sučeljima ili funkcionalnostima također bi zahtijevao prilagodbu softvera kako bi nastavio ispravno funkcionirati. Tehnološke promjene također bi se u budućnosti mogle dogoditi, što bi rezultiralo potrebom za nadogradnjom ili prilagodbom softvera kako bi ostao kompatibilan i učinkovit. Promjene u poslovnom modelu ili u preferencijama korisnika bi mogle zahtijevati prilagodbu funkcionalnosti softvera kako bi podržao nove zahtjeve od novog modela ili od korisnika.
## 2.6. Ostalo
Ostali važni aspekti u problematičnoj domeni i budućem softverskom rješenju "SCVZ Menza Plus" obuhvaćaju potrebu za intuitivnim i jednostavnim korisničkim sučeljem. To je ključno kako bi korisnici mogli lako naručivati obroke, ocjenjivati ih i pratiti status svojih narudžbi.

# 3. Funkcionalni zahtjevi
## 3.1. Zahtjevi u domeni prikaza dohvaćenih podataka
|*Identifikator|FZ-1*|
|-------------|---------------|
|*Zahtjev*|Sustav će omogućiti voditelju uvid u stanje u modulu za izvještavanje.|
|*Obrazloženje*|Mezo će pokazati evidentirane recenzije o nedavnim obrocima te koliko su popularna odrećena jela.|
|*Način provjere*|Modul za izvještavanje bi mogao pokazati brzinu pripreme jela. To može biti indikator da se neka jela mogu unaprijed pripremiti, prilagoditi ili u potpunosti izpaciti iz menija.|
|*Prioritet [1-5]*|1|
|*Izvor*|Studentski centar Varaždin (SCVZ)|

## Dinamika realizacije zahtjeva (engl. Apportioning of requirements)
U inicijalnoj verziji softvera biti će realizirani samo zahtjevi sa najvećim prioritetom. To uključuje: 

- FZ-1 - Sustav će omogućiti korisnicima pregled naručenih obroka u sustavu

- FZ-2 - Sustav će omogućiti korisnicima unos ocjene za kvalitetu naručenog obroka

- FZ-3 - Sustav će omogućiti korisnicima unos ocjene za količinu naručenog obroka

- FZ-4 - Sustav će omogućiti korisnicima unos komentara za naručeni obrok
 
- FZ-5 - Sustav će omogućiti korisnicima (voditeljima menze) mjesečno izvješće o povratnim informacijama za pojedini obrok

U narednim verzijama planirana je realizacija ostalih zahtjeva: 

- FZ-6 - Sustav će omogućiti korisnicima prikaz najbolje ocijenjenog obroka u promatranom tjednu

- FZ-7 - Sustav će omogućiti korisnicima naručivanje à la carte obroka

- FZ-8 - Sustav će omogućiti korisnicima dodjelu bodova na temelju recenziranja naručenih obroka

# Nefunkcionalni zahtjevi 
## Izgled softvera
## Upotrebljivost softvera
## Performanse softvera
## Izvođenje softvera i okruženje
## Sigurnost i privatnost
## Ostalo

# Skice zaslona

