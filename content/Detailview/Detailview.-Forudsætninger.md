Version 2.4.0 af s4 er en forudsætning for detaljevisning  
  
* Følg [installationsvejledningen](https://github.com/Septima/spatialsuite-s4#readme) eller
* Brug følgende kvik-guide, hvis du allerede har s4 installeret
  * [Direkte link](https://github.com/Septima/spatialsuite-s4/archive/master.zip) til download af seneste version 
  * Udpak og overskriv eksisterende modul
  * Udskift WEB-INF/lib/custom-dk.septima.spatialsuite.index-xxx.jar med s4/lib/custom-dk.septima.spatialsuite.index-yyy.jar
    * Husk at stoppe/starte Tomcat
    * Husk at slette/rename den gamle jar-fil
    * Når du har genstartet så genbyg dit index med /jsp/modules/s4/buildIndex.jsp
  * Sikr dig, at dit custom tool er up-to-date
    * Tag evt en kopi af s4/tools/s4-plugin-dk-all.xml og tilpas
