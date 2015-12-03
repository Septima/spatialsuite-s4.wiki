 Dette tool udvider visning af resultater fra s4's index. Viser felter og links fra presentation.  
 
 I din profil brug toolet _s4-details-s4index-plugin_  
```xml
<tool module="s4" name="s4-details-s4index-plugin" />
```
* Udvid presentation for de datasources du indekserer i s4. Medtag flere columns ligesom i normale presentations. Husk at udfylde label.  
* Indeksér igen: /jsp/modules/s4/buildIndex.jsp
  
Toolet kan ikke konfigureres  

##### Sådan konfigurerer du en presentation så der kommer info med i detaljevisning  

Læs først [Generel dokumentation af presentations i s4](https://github.com/Septima/spatialsuite-s4/tree/master#presentations). Der står, at de kendte felter i s4 er:  
```xml
<column format="heading"> : The title when presented as a search result
<column format="description"> : The description when presented as a search result
<column format="searchstring"> : Text which is indexed and free text queried. This text is not visible to the end user
<column format="hyperlink"> : A link which will be presented directly in the search result
```
  
For at tilføje felter til detaljevisning skal du tilføje columns med _name_, f.eks.:
```xml
		<column name="leder">
			<label>'Leder:'</label>
			<value>leder</value>
		</column>
		<column name="adresse">
			<label>'Adresse:'</label>
			<value>adresse</value>
		</column>
```  
Det er ligegyldt hvad der står i_name_. Det er label og value, der anvendes. Ovenstående columns giver følgende resultat:  
![](https://raw.githubusercontent.com/Septima/spatialsuite-s4/master/images/wiki/indexDetails.png)
  

  

