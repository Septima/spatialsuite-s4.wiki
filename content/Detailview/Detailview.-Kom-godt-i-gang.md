Kvik-guide til opsætning af detaljevisning (Alle tools skal inkluderes efter s4-plugin-xxx) 
  
_Den helt korte version_:  
Din profil skal se sådan ud:
```xml
<tool dir="custom" name="s4-plugin-nnn-all" [panel="xxx"]/>
<tool module="s4" name="s4-details-spatialMapTools-plugin" />
<tool module="s4" name="s4-details-s4index-plugin" />
<tool module="s4" name="s4-details-themesForIndex-plugin" />
<tool module="s4" name="s4-details-spatialquery-plugin" />
```
  
Læs videre her om de forskellige tools og hvordan du konfigurerer dem:  
##### 1: I din profil brug toolet _s4-details-spatialMapTools-plugin_  
```xml
<tool module="s4" name="s4-details-spatialMapTools-plugin" />
```
 og _ikke_ s4-buttons-spatialMapTools-plugin.  
 
* Allerede nu vil du se, at der kommer detail view når du eksempelvis vælger en adresse.  
* [Læs mere om toolet her](Detailview.-s4-details-spatialMapTools-plugin)  
  
  
##### 2: Inkludér toolet _s4-details-s4index-plugin_  
```xml
<tool module="s4" name="s4-details-s4index-plugin" />
```
* Udvid presentation for én af de datasources (f.eks. ds_skole) du indekserer i s4. Medtag flere columns ligesom i de normale presentations. Udfyld label.  
* Indeksér igen: /jsp/modules/s4/buildIndex.jsp
* Når du nu vælger den type i s4 vil du se felterne i detail view
* [Læs mere om toolet her](Detailview.-s4-details-s4index-plugin)  
  

##### 3: Inkludér toolet _s4-details-themesForIndex-plugin_
```xml
<tool module="s4" name="s4-details-themesForIndex-plugin" />
```
* Vælg een af dine features (f.eks skole) i s4 og se at detaljeviewet viser relevante temaer (Skoler)  
* [Læs mere om toolet her](Detailview.-s4-details-themesForIndex-plugin)  
  

##### 4: Inkluder toolet _s4-details-spatialquery-plugin_
```xml
<tool module="s4" name="s4-details-spatialquery-plugin" />
```
* Nu vil du se, at der bliver vist _Hvad gælder for_ for alle resultater.
* [Læs mere om toolet her](Detailview.-s4-details-spatialquery-plugin)  
  

##### 5: Inkludér toolet _s4-details-nearest-plugin_
OBS: Dette tool er kun forudsætter at du bruger postgis eller sql server. [Læs mere](How-to-use-an-external-database)  
```xml
<tool module="s4" name="s4-details-nearest-plugin" />
```
* Du vil nu for adresser se en Nærmeste ...
* [Læs mere om toolet her](Detailview.-s4-details-nearest-plugin)  
  