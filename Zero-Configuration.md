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

***
# DNS - Domain Name System

Sistemul de nume de domeniu (DNS) este un sistem ierarhic si descentralizat pentru dispozitive, servicii sau alte resurse conectate la Internet sau la o retea privata(locala). Acesta asociaza fiecarei adrese IP un nume pentru a fi mai usor utilizate de catre utilizator. De fiecare data cand noi introducem in bara de cautare "www.google.com" de exemplu, DNS este cel care se ocupa de convertirea numelui in adresa specifica.

In primii ani ai Internet-ului, numarul de adrese utilizate era destul de restrans, oamenii le puteau utiliza direct, insa odata cu cresterea numarului de utilizatori a crescut si numarul de adrese folosite. Drept consecinta, nu mai era posibil pentru utilizator sa retina adrese IP. In 1983, Paul Mockapetris, un cercetator american, a introdus ideea de DNS, standard pe care il folosim si in zilele noastre. 

![](https://external-content.duckduckgo.com/iu/?u=https%3A%2F%2Ftse4.mm.bing.net%2Fth%3Fid%3DOIP.CJAr1gXG9myjSU_U458iZQHaFm%26pid%3DApi&f=1)

In structura sa interna, DNS foloseste o structura arborescenta pentru o gasire mai rapida.
