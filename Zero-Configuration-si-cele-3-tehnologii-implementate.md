##**Aplicatia are la baza 3 mari tehnologii:**
1. asignarea automata de adrese de retea pentru dispozitive(ceea ce elimină nevoia configurării serverului DHCP)

Mecanismul primar utilizat pentru alocarea adreselor IP se bazeaza pe DHCP(dynamic host configuration protocol). Acest protocol a fost proiectat pentru a permite gazdelor sa gaseasca server-ul DHCP care va  furniza configurarile de retea necesare. Pentru a scapa de aceasta limitare (server-ul DHCP) se foloseste un sistem de auto-configurarea de adrese  care asigneaza un IP din spatiul de adrese 169.254.0.0/16. Inainte de asignarea adresei IP se va face o verificare ca aceasta sa nu existe deja in spatiul local.

![](https://web.archive.org/web/20160103040954im_/http://www.isoc.org/inet2000/cdproceedings/3c/3c_3b.gif)

2. distributia automata a hostname-urilor device-urilor(name,model,type)

mDNS (multicast DNS-Domain Name Server) sta la baza distributiei automate a hostname-urilor. Protocolul mDNS peremite selectarea unui hostname din spatiul local, iar apoi difuzia acestui nume utilizand o adresa IP speciala (adresa de difuzie), permitand altor dispozitive din retea sa se conecteze la dansul prin nume si nu prin adresa IP.


## 3. localizarea automata a serviciilor de retea(ex. printing devices) prin DNS-SD(DNS Service Discovery)

DNS-SD este folosit pentru a descoperi serviciile oferite de alte dispozitive din retea .

***
