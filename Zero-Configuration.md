# **La ce se refera Zero-Configuration?**
Zero-configuration este un set de tehnologii care creaza in mod automat o retea de dispozitive bazata pe TCP/IP cand acestea sunt interconectate. Aceasta	nu presupune interventia manuala a unui operator sau existenta unui server special care nu exista fizic in spatiul retelei locale.

Un administrator de retea este cel care se ocupa de configurarea retelei si a calculatoarelor interconectate, de exemplu el seteaza IP-ul, subnet mask, domain name pentru fiecare dispozitiv folosit. Pentru aceste configurari se folosesc protocoale precum DHCP sau DNS atunci cand exista servere speciale, insa aplicatia noastra se rezuma la o retea locala in care fiecare dispozitiv salveaza datele in memoria cache si nu intr-un server special.

Prima implementare a fost dezvoltata in 1980 de catre compania Apple pentru calculatoarele sale Macintosh. Pentru prima data se putea realiza o conectare la retea in mod automat pentru a usura utilizarea unei imprimante, network camera si sharing music, insa aceasta implementare nu folosea mDNS si DNS-SD.


# **Cele 3 tehnologii necesare implementarii Zero-Configuration:**
1. Asignarea automata de adrese de retea pentru dispozitive(ceea ce elimină nevoia configurării serverului DHCP)

   Mecanismul primar utilizat pentru alocarea adreselor IP se bazeaza pe DHCP(dynamic host configuration protocol). Acest protocol a fost proiectat pentru a permite gazdelor sa gaseasca server-ul DHCP care va  furniza configurarile de retea necesare. Pentru a scapa de aceasta limitare (server-ul DHCP) se foloseste un sistem de auto-configurarea de adrese  care asigneaza un IP din spatiul de adrese 169.254.0.0/16. Inainte de asignarea adresei IP se va face o verificare ca aceasta sa nu existe deja in spatiul local.

   ![](https://web.archive.org/web/20160103040954im_/http://www.isoc.org/inet2000/cdproceedings/3c/3c_3b.gif)

2. Distributia automata a hostname-urilor device-urilor(name,model,type)

   mDNS (multicast DNS-Domain Name Server) sta la baza distributiei automate a hostname-urilor. Protocolul mDNS peremite selectarea unui hostname din spatiul local, iar apoi difuzia acestui nume utilizand o adresa IP speciala (adresa de difuzie), permitand altor dispozitive din retea sa se conecteze la dansul prin nume si nu prin adresa IP.


3. Localizarea automata a serviciilor de retea(ex. printing devices) prin DNS-SD(DNS Service Discovery)

   DNS-SD este folosit pentru a descoperi serviciile oferite de alte dispozitive din retea .


# DNS - Domain Name System

Sistemul de nume de domeniu (DNS) este un sistem ierarhic si descentralizat pentru dispozitive, servicii sau alte resurse conectate la Internet sau la o retea privata(locala). Acesta asociaza fiecarei adrese IP un nume pentru a fi mai usor utilizate de catre utilizator. De fiecare data cand noi introducem in bara de cautare "www.google.com" de exemplu, DNS este cel care se ocupa de convertirea numelui in adresa specifica.

In primii ani ai Internet-ului, numarul de adrese utilizate era destul de restrans, oamenii le puteau utiliza direct, insa odata cu cresterea numarului de utilizatori a crescut si numarul de adrese folosite. Drept consecinta, nu mai era posibil pentru utilizator sa retina adrese IP. In 1983, Paul Mockapetris, un cercetator american, a introdus ideea de DNS, standard pe care il folosim si in zilele noastre. 

![](https://external-content.duckduckgo.com/iu/?u=https%3A%2F%2Ftse4.mm.bing.net%2Fth%3Fid%3DOIP.CJAr1gXG9myjSU_U458iZQHaFm%26pid%3DApi&f=1)

In structura sa interna, DNS foloseste o structura arborescenta pentru o gasire mai rapida.


# mDNS (Multicast DNS)

mDNS isi propune sa rezolve problemele rezolvate de DNS, dar fara existenta unui server fizic local.

In acest sens este nevoie de o abordare putin diferita fata de DNS, in loc să interogheze un name server, toți participanții din rețea sunt adresați direct. Un dispozitiv trimite o interogare in adresa de difuzie prin care întreabă care participant din rețea are numele cautat. Acesta din urmă răspunde la întreaga rețea (tot prin multicast). Toți participanții sunt informați despre conexiunea dintre nume și adresa IP, informatie ulterior salvata în memoria cache mDNS a fiecarui dispozitiv. Atâta timp cât această notație este validă, nimeni din rețea nu trebuie să solicite numele gazdei.

Un multicast este o formă unică de comunicare prin care un mesaj individual este direcționat către un grup de destinatari. Grupul poate fi alcătuit, de exemplu, din întreaga rețea sau o subrețea.

mDNS functioneaza doar pentru numele de gazdă cu terminația .local. Numele de gazdă cu alte domenii de nivel superior (TLD) – cum ar fi .ro sau .com – nu sunt procesate de mDNS. Prin urmare, adresele web nu pot fi rezolvate în acest mod.

![mDNS](https://external-content.duckduckgo.com/iu/?u=https%3A%2F%2Fwww.researchgate.net%2Fprofile%2FAla_Al-Fuqaha%2Fpublication%2F279177017%2Ffigure%2Fdownload%2Ffig2%2FAS%3A294441295335425%401447211683432%2FRequest-Response-in-mDNS-protocol.png&f=1&nofb=1)

## Avantaje mDNS:

* Administrarea sau configurarea sistemului mDNS nu este necesară.
* mDNS este proiectat pentru rețelele mici cu scopul de a crește ușurința de utilizare a acestora. Utilizatorii pot conecta dispozitive în rețele LAN secrete fără probleme. 
* Deoarece toate dispozitivele schimbă informații între ele prin adresele lor IP, nu trebuie stabilit niciun server sau director.

## Dezavantaje mDNS:

Operarea ușoară, însă, este însoțită de unele dezavantaje. O problemă constă în procesul de multicast în sine. Deși este adevărat că protocolul încearcă să mențină traficul de rețea scăzut, computerele implicate trebuie să monitorizeze în mod constant rețeaua și să proceseze mesajele primite. Aceasta este o problema pentru puterea de procesare.

În plus, alocarea numelor de gazdă este problematică. În principiu, se poate atribui liber un nume fiecărui dispozitiv cu condiția ca acesta să se termine cu „.local”. Acest lucru poate duce (cel puțin teoretic) ca doi participanți la rețea să fie reprezentați de același nume de gazdă. Dezvoltatorii mDNS nu au implementat în mod conștient o soluție pentru acest tip de scenariu. Pe de o parte, ei presupun că acest caz este rar; pe de altă parte, dubla desemnare ar putea fi intenționată.

O altă problemă consta in faptul ca portul mDNS este deschis, deci reacționează și la interogările externe (prin Internet). Atacatorii cibernetici pot găsi aceste tipuri de servicii deschise și le pot folosi pentru atacuri. În plus, datele sensibile pot fi descoperite printr-un DNS multicast deschis. Atacatorii pot, în acest fel, să citească adresele Mac ale dispozitivelor conectate, de exemplu, și să folosească aceste informații pentru alte atacuri.

# **DNS-SD**

DNS-SD permite clienților să descopere o listă numită de instanțe de servicii și să rezolve aceste servicii în nume de gazdă folosind interogări DNS standard. Daca pentru mDNS intrebarea potrivita ar fi "cine" are numele x, pentru DNS-SD intrebarea ar fi "ce" servicii ofera x.
Descoperire servicii prin DNS (DNS-SD) este un mod de a folosi standardul DNS de programare a interfețelor, serverelor, și a pachetelor de formare pentru a căuta servicii în rețea, doar ca la noi totul se rezuma in domeniul local.

Cerințele de descoperire a serviciilor includ capacitatea clienților de a gasi servicii fără a fi nevoie de o configurare prealabilă sau de a fi prezent vreun server de „descoperire a serviciului”. Interogările sunt trimise prin multicast de către clienți pentru a descoperi serverele din rețea. Răspunsurile trebuie să fie rapide (adică, după o întârziere acceptabil de scurtă după emiterea unei cereri). Protocolul de descoperire a serviciului nu trebuie să provoace comportamente nescalabile (acesta este un risc real, deoarece multe protocoale existente de descoperire a serviciilor necesită o cantitate excesivă de resurse de rețea).

Exemplu de utilizare a protocolului:
-o imprimanta poate transmite ca are servicii de printare disponibile. Un dispozitiv poate face o cerere pentru a gasi un serviciu de acest tip si astfel prin intermediul DNS-SD va primi o lista cu sistemele care sunt capabile sa ofere acel serviciu, avand optiunea de a se conecta automat la acestea fara o configurare manuala.

![](https://images-ext-1.discordapp.net/external/mmv5ofARUfe2U_rWYhK4sLGq9e_ei5SiGin7xK5Q23o/https/www.researchgate.net/profile/Ala-Al-Fuqaha/publication/279177017/figure/fig3/AS%3A294441295335426%401447211683468/Discovering-print-service-by-DNS-SD.png)


***

# DNS vs mDNS protocol

![](https://scontent.xx.fbcdn.net/v/t1.15752-9/254129709_586606009230780_1621542021689276489_n.png?_nc_cat=101&ccb=1-5&_nc_sid=aee45a&_nc_ohc=AzhMHEhMuesAX8ODv35&_nc_ad=z-m&_nc_cid=0&_nc_ht=scontent.xx&oh=fe78adcb59bf90e0fa6ec7704a96d1bc&oe=61B178A1)


***

# Structura pachetelor de date utilizate

mDNS este un serviciu zero-configuration, care utilizează aceleași interfețe de programare, formate de pachete și semantică de operare ca și DNS-ul. A fost proiectat să funcționeze fie ca protocol de sine stătător, fie compatibil cu serverele DNS.

Toate pachetele DNS au urmatoarea structura:

![](https://scontent.xx.fbcdn.net/v/t1.15752-9/251961456_2029281903886997_7387024471973080653_n.png?_nc_cat=108&ccb=1-5&_nc_sid=aee45a&_nc_ohc=R6TIbJExAMgAX-rUVE5&_nc_ad=z-m&_nc_cid=0&_nc_ht=scontent.xx&oh=87c544d48df130c409e8d785ca60c140&oe=61AF7CDF)

## Header 
* descrie tipul de pachet și ce câmpuri sunt conținute în pachet.
* cererile/interogarile și răspunsurile au acelasi format pentru header.

Structura header-ului:

![](https://scontent.xx.fbcdn.net/v/t1.15752-9/255110630_7121056111253662_1143867956840462311_n.png?_nc_cat=107&ccb=1-5&_nc_sid=aee45a&_nc_ohc=tmmivgHtYP4AX8vEA6V&_nc_ad=z-m&_nc_cid=0&_nc_ht=scontent.xx&oh=046befb66de10d162ad80a25ec315c33&oe=61B21D1D)

* ID – identificator pentru orice cerere generata (pe 16 biti); in general are valoarea 1337; poate fi folosit de requester pentru raspunsurile la cereri care sosesc mai tarziu
* QR – bitul care specifica daca este o cerere(0) sau un raspuns(1)
* OPCODE – specifica tipul cererii(4 biti); cererile standard au valoarea 0
* AA (Authoritive Answer) – se foloseste doar in raspunsuri si specifica daca name server este o autoritate pentru domain name in cerere
* TR (TrunCation) – specifica daca mesajul a fost trunchiat; daca se primeste un raspuns trunchiat, se va genera o eroare
* RD (Recursion Desired) – pentru cererile recursive are valoarea 1
* RA (Recursion Available) – acest bit este setat sau sters intr-un raspuns si indica daca name server suporta cereri recursive
* Z – are valoarea 0 in general
* RCODE (Response Code) – un camp pe 4 biti care face parte din raspuns, fiecare valoare insemnand altceva:
> * 0 - Nici o condiție de eroare
> * 1 - Eroare de format - Serverul de nume nu a putut interpreta interogarea.
> * 2 - Eroare server - Serverul de nume nu a putut procesa această interogare din cauza unei probleme cu serverul de nume.
> * 3 - Eroare de nume - Semnificativ numai pentru răspunsurile de la un server de nume autorizat, acest cod înseamnă că numele de domeniu la care se face referire în interogare nu există.
> * 4 - Neimplementat - Serverul de nume nu acceptă tipul de interogare solicitat.
> * 5 - Refuz- Serverul de nume refuză să efectueze operația specificata.
* QDCOUNT - un întreg pe 16 biți care specifică numărul de intrări din secțiunea de întrebări. Ar trebui setat pe 1 indicând că exista doar o intrebare.
* ANCOUNT - un întreg pe 16 biți care specifică numărul de înregistrări din raspuns. Se va seta pe 0 indicând că nu se furnizeaza nici un răspuns.
* NSCOUNT - un întreg pe 16 biți care specifică numărul de înregistrări din serverul de nume din secțiunea înregistrărilor autorizate. Se va seta pe 0.
* ARCOUNT - un întreg pe  16 biți care specifică numărul de înregistrări din sectiunea aditionala de inregistrari. Se va seta pe 0.

## DNS Questions

![](https://scontent.xx.fbcdn.net/v/t1.15752-9/254667600_2750237978607601_5162165304911801039_n.png?_nc_cat=110&ccb=1-5&_nc_sid=aee45a&_nc_ohc=2Nll6-CE3gQAX8eEazl&_nc_ad=z-m&_nc_cid=0&_nc_ht=scontent.xx&oh=953e1f7ebeacbe751cb190e8d879fe1f&oe=61B07EF0)

* QNAME - Un nume de domeniu reprezentat ca o secvență de etichete; fiecare eticheta reprezinta unul dintre subsirurile separate de puncte dintr-un nume de domeniu complet. Lista de etichete este terminata cu un singur octet nul, reprezentand „radacina” DNS-ului.
* QTYPE -  2 octeți care specifică tipul interogării.  ( 0x0001 – a record (host address))
* QCLASS - 2 octeți care specifică clasa interogării. (0x0001 – adrese IP)

## DNS Answers

![](https://scontent.xx.fbcdn.net/v/t1.15752-9/254956236_191176276520463_6567501653464961013_n.png?_nc_cat=100&ccb=1-5&_nc_sid=aee45a&_nc_ohc=cXXSstS7qN4AX95Qd-x&_nc_ad=z-m&_nc_cid=0&_nc_ht=scontent.xx&oh=83698c5c402675fd31ddccf3312e2556&oe=61B0C337)

* NAME - numele nodului caruia ii apartine inregistrarea
* TIP - Acest câmp specifică semnificația datelor din câmpul RDATA.  (0x0001 – a record, 0x0002- name servers)
* CLASS - specifică clasa datelor din câmpul RDATA. (pentru adrese IP se foloseste 0x0001)
* TTL - Numărul de secunde în care rezultatele ar trebui stocate în cache.
* RDLENGTH - Lungimea câmpului RDATA.
* RDATA – informatiile din raspuns (the data of the response). (daca type este 0x0001, atunci in RDATA este o adresa IP pe 4 octeti; daca type este 0x0002, acesta va contine numele server-ului)



***

# **SRV**

O inregistrare SRV (SRV record) este o specificatie a datelor din DNS care defineste locatia, adică numele gazdei și numărul portului pentru serviciile specificate.

O intrare de tip SRV are forma:

_service._proto.name. ttl IN SRV priority weight port target.

service: numele serviciului dorit.

proto: protocolul de transport pentru serviciul dorit; de obicei este TCP sau UDP.

name: numele de domeniu unde această intrare este validă.

ttl: câmp standard DNS time to live.

IN: câmp standard DNS class (este mereu IN).

SRV: tipul intrării (este mereu SRV).

priority: prioritatea gazdei țintă, valoare mai mică înseamnă prioritate mai ridicată.

weight: o valoare relativă pentru intrarile cu aceeași prioritate, o valoare mai mare în acest câmp reprezintă o șansă mai mare de a fi aleasă.

port: portul TCP sau UDP unde serviciul va fi găsit.

target: numele de gazdă al dispozitivului ce pune la dispoziție acel serviciu.


Exemple de inregistrari SRV:

_sip._tcp.example.com.   3600 IN    SRV 10       60     5060 bigbox.example.com.

_sip._tcp.example.com.   3600 IN    SRV 10       20     5060 smallbox1.example.com.


# Structura aplicatiei
## Mod responder

Prin intermediul interfeței se va putea configura numele echipamentului (folosind domeniul .local)

Prin intermediul interfeței vor putea fi adăugate/șterse diferite servicii oferite (intrari de tip SRV) 

![](https://media.discordapp.net/attachments/515924480988807178/906578276649140224/253620707_566188274682804_6011935645993458865_n.png?width=237&height=400)
![](https://media.discordapp.net/attachments/515924480988807178/906578289588592640/253420467_937583990484985_1831639368710715255_n.png?width=809&height=92)

## Mod resolver

Va putea determina adresa IP a unui echipament pe baza numelui din domeniul .local

Va putea determina toate serviciile disponibile pe un echipament

Va putea determina toate echipamentele din rețeaua locală care oferă un anumit serviciu 

![](https://media.discordapp.net/attachments/515924480988807178/906578257778966588/253783170_316565813233372_1273613913720716154_n.png?width=240&height=400)

# **Implementări cunoscute pentru Zero-Configuration**

Bonjour - Aplicație implementată de Apple ce realizează descoperire de servicii, asignare de adrese. Aceasta localizează dispozitive precum imprimante, calculatoare, și serviciile oferite de acestea într-o rețea locala folosind intrări de tip SRV specifice mDNS.

Avahi - reprezintă o implementare folosită pe sistemele de operare Linux. Avahi este preinstalat pe majoritatea sistemelor Linux și folosește mDNS și DNS-SD.

Implementarea curenta de Windows 10 are suport nativ pentru mDNS si DNS-SD.


# **Bibliografie**

https://en.wikipedia.org/wiki/Zero-configuration_networking
https://www.cloudflare.com/learning/dns/what-is-dns/
https://web.archive.org/web/20160103040954/http://www.isoc.org/inet2000/cdproceedings/3c/3c_3.htm#s15
https://www.ionos.com/digitalguide/server/know-how/multicast-dns/
https://support.dnsimple.com/articles/srv-record/
https://www.oreilly.com/library/view/zero-configuration-networking/0596101007/ch01.html
https://www.ibm.com/docs/en/snips/4.6.0?topic=networking-what-is-zero-configuration
https://www.rfwireless-world.com/Terminology/DNS-vs-mDNS.html
https://courses.cs.duke.edu//fall16/compsci356/DNS/DNS-primer.pdf
