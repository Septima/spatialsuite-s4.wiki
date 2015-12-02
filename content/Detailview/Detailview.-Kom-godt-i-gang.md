Kvik-guide til opsætning af detaljevisning (Alle tools skal inkluderes efter s4-plugin-xxx) 
  
##### I din profil brug toolet _s4-details-spatialMapTools-plugin_  
```xml
<tool module="s4" name="s4-details-spatialMapTools-plugin" />
```
 og _ikke_ s4-buttons-spatialMapTools-plugin.  
 
* Allerede nu vil du se, at der kommer detail view når du eksempelvis vælger en adresse.  
* [Læs mere om toolet her](Detailview.-s4-details-spatialMapTools-plugin)  

##### Inkludér toolet s4-details-s4index-plugin  
```xml
<tool module="s4" name="s4-details-s4index-plugin" />
```
* Udvid presentation for én af de datasources (f.eks. ds_skole) du indekserer i s4. Medtag flere columns ligesom i de normale presentations. Udfyld label.  
* Indeksér igen: /jsp/modules/s4/buildIndex.jsp
* Når du nu vælger den type i s4 vil du se felterne i detail view

##### Inkludér toolet s4-details-themesForIndex-plugin
```xml
<tool module="s4" name="s4-details-themesForIndex-plugin" />
```
* Vælg een af dine features (f.eks skole) i s4 og se at detaljeviewet viser relevante temaer (Skoler)  

#####Inkluder toolet s4-details-spatialquery-plugin
```xml
<tool module="s4" name="s4-details-spatialquery-plugin" />
```
* Nu vil du se, at der bliver vist Hvad gælder for for alt.

##### Inkludér toolet s4-details-nearest-plugin
OBS: Dette tool er kun forudsætter at du bruger postgis eller sql server. [Læs mere](How-to-use-an-external-database)  
```xml
<tool module="s4" name="s4-details-nearest-plugin" />
```
Du vil nu for adresser se en Nærmeste ...
Hvis i støder på fejl undervejs vil jeg blive rigtig glad for om i vil melde dem i issue trackeren. I er også meget velkomne til at kommentere på eventuelle faldgruber i installationen.