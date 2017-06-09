Inštalačný manuál pre projekt faersREST:

Systémové požiadavky:
- mať v počítači Apache Tomcat server
- mať prístup na internet

Link na Github projektu:
- https://github.com/Pacek99/faersREST

Poznámka:
Pre fungovanie tejto časti je potrebné už mať vytvorenú databázu
pomocou projektu na import od kolegu G. Mohňanského, link na jeho
projekt: https://github.com/mohnanskygabriel/faersDb

Postup:

1.Stiahnúť si tento Maven projekt.

2.V priečinku projektu nájdeme súbor DaoFactory.java, otvoríme ho a prepíšeme v metódach:
 - getPostgresBrandNameDao()
 - getPostgresSubstanceNameDao()
 - getPostgresManufacturerNameDao()
 - getPostgresSideEffectsDao()

v príkaze "dataSource.setPassword("0000");" parameter 0000 na svoje vlastné heslo do databázy.

2.Otvoriť príkazový riadok v priečinku projektu a použiť príkaz: mvn package

3.V priečinku target nájdite súbor faersREST.war a skopírujte ho do webapps 
  priečinku v adresári Vášho Apache Tomcat servera. 

4.Otvoriť príkazový riadok v priečinku /bin v adresári Vášho Apache Tomcat servera.

5.V príkazovom riadku zapnúť Apache Tomcat. Napr. vo Windowse príkazom:
  catalina.bat start  


Po vykonaní všetkých bodov si môžeme overiť, či aplikácia funguje tým, že do prehliadača dáme 
"localhost:8080/faersREST/". Mala by sa načítať stránka s textom "Application faersREST is working!".

Je možné si to overiť funkčnosť requestov REST služieb napr.cez Postman-a, alebo aj normálne v prehliadači .

Requesty majú tvar:
- pre nájdenie názvu lieku podľa časti názvu lieku: 
  http://localhost:8080/faersREST/webapi/brandnames/NAZOV_LIEKU
- pre nájdenie názvu lieku podľa časti názvu účinnej látky lieku: 
  http://localhost:8080/faersREST/webapi/substancename/NAZOV_UCINNEJ_LATKY
- pre nájdenie názvu lieku podľa časti názvu výrobcu lieku: 
  http://localhost:8080/faersREST/webapi/manufacturername/NAZOV_VYROBCU
- pre nájdenie vedľajších účinkov lieku podľa názvu lieku: 
  http://localhost:8080/faersREST/webapi/sideeffects/NAZOV_LIEKU


