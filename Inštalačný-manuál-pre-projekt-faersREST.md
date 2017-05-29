Inštalačný manuál pre projekt faersREST:

Systémové požiadavky:
- mať v počítači nainštalovaný Netbeans IDE
- mať prístup na internet

Link na Github projektu:
- https://github.com/Pacek99/faersREST

Poznámka:
Pre fungovanie tejto časti je potrebné už mať vytvorenú databázu
pomocou projektu na import od kolegu G. Mohňanského, link na jeho
projekt: https://github.com/mohnanskygabriel/faersDb

Postup:

1.Spustiť Netbeans IDE a prejsť na záložku Team -> Git -> Clone a do 
  poľa Repository URL zadať "https://github.com/Pacek99/faersREST"
  a stlačiť tlačidlo Finish. 

2.Po tom ako sa projekt naklonuje treba prejsť na záložku File -> Open Project
  a vybrať projekt z priečinka kde sme projekt naklonovali. 

3.Po otvorení je projekt viditeľný na ľavej strane v záložke Projects
  medzi ostatnými projektami,ďalej treba v súbore DaoFactory pri metódach:
  getPostgresBrandNameDao(),getPostgresSubstanceNameDao(),
  getPostgresManufacturerNameDao() a getPostgresSideEffectsDao()
  prepísať pri dataSource.setPassword("sql") namiesto sql Vaše vlastné
  heslo do postgres databázy a uložiť zmeny.


4.Kliknúť pravým tlačidlom na projekt a zvoliť "Clean and Build". 

5.V prípade, že ešte nemáme žiaden Apache Tomcat or TomEE server, na ktorom
  by mohla aplikácia bežať, treba vytvoriť server: V záložke Services 
  kliknúť pravým tlačidlom na Servers a zvoliť Add Server -> Apache Tomcat. 
  
6.Zapnúť server.

7.Spustiť projekt kliknúť pravým tlačidlom na projekt a zvoliť Run.
  Po úspešnom spustení by sa mala v prehliadači otvoriť stránka s 
  URL: http://localhost:8080/faersREST/

Po vykonaní všetkých bodov by mala aplikácia bežať a fungovať.

Je možné si to overiť funkčnosť requestov REST služieb napr.cez Postman-a.

Requesty majú tvar:
- pre nájdenie názvu lieku podľa časti názvu lieku: 
  http://localhost:8080/faersREST/webapi/brandnames/NAZOV_LIEKU
- pre nájdenie názvu lieku podľa časti názvu účinnej látky lieku: 
  http://localhost:8080/faersREST/webapi/substancename/NAZOV_UCINNEJ_LATKY
- pre nájdenie názvu lieku podľa časti názvu výrobcu lieku: 
  http://localhost:8080/faersREST/webapi/manufacturername/NAZOV_VYROBCU
- pre nájdenie vedľajších účinkov lieku podľa názvu lieku: 
  http://localhost:8080/faersREST/webapi/sideeffects/NAZOV_LIEKU


