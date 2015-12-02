Dette tool viser nærmeste objekter fra s4's index.
* Viser f.eks de tre nærmeste skoler til en valgt adresse.  

I din profil inkludér toolet _s4-details-nearest-plugin_
OBS: Dette tool er kun forudsætter at du bruger postgis eller sql server. [Læs mere](How-to-use-an-external-database)  
```xml
<tool module="s4" name="s4-details-nearest-plugin" />
```
* Du vil nu for adresser se en _Nærmeste_ sektion i detaljevisningen.  

#### Konfiguration af toolet  

Kopiér toolet til tools/custom og inkludér i profil
```xml
<tool dir="custom" name="s4-details-nearest-plugin" />
```  

Se efter teksten _Customize HERE_ for hvor du kan tilpasse modulet.  

##### For hvilke resultater, skal der vises _Nærmeste_?  

Som standard vises der kun _Nærmeste_ for adresser:  
```javascript  
			//Customize HERE (When to search)
			if (_s4Params.dawasearcher && _s4Params.dawasearcher.enabled){
				_s4Params.dawasearcher.searcher.addDetailHandlerDef(handlerDef);
			}
			//_s4Params.indexsearcher.searcher.addDetailHandlerDef(handlerDef);
			if (_s4Params.geosearcher && _s4Params.geosearcher.enabled){
			//	_s4Params.geosearcher.searcher.addDetailHandlerDef(handlerDef);
			}
			if (_s4Params.cvrsearcher && _s4Params.cvrsearcher.enabled){
			//	_s4Params.cvrsearcher.searcher.addDetailHandlerDef(handlerDef);
			}
``` 

Hvis du for eksempel også gerne vil vise, hvad der ligger nærmest virksomheder så ret toolet til:

```javascript  
			//Customize HERE (When to search)
			if (_s4Params.dawasearcher && _s4Params.dawasearcher.enabled){
				_s4Params.dawasearcher.searcher.addDetailHandlerDef(handlerDef);
			}
			//_s4Params.indexsearcher.searcher.addDetailHandlerDef(handlerDef);
			if (_s4Params.geosearcher && _s4Params.geosearcher.enabled){
			//	_s4Params.geosearcher.searcher.addDetailHandlerDef(handlerDef);
			}
			if (_s4Params.cvrsearcher && _s4Params.cvrsearcher.enabled){
				_s4Params.cvrsearcher.searcher.addDetailHandlerDef(handlerDef);
			}
``` 

##### Hvad skal vises?  

Som standard vises alle typer fra s4's index:  
```javascript  
				//Customize HERE (What to search for)
				datasources: _s4Params.indexsearcher.datasources,
``` 

 Hvis du for eksempel kun vil vise de nærmeste skoler så ret toolet til:
 ```javascript  
				//Customize HERE (What to search for)
				datasources: "ds_skoler",
``` 
 