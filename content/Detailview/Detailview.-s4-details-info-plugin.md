Dette tool kombinerer _Hvad gælder for_ og _Nærmeste_ i een liste  

OBS: Dette tool forudsætter at du bruger postgis eller sql server. [Læs mere](How-to-use-an-external-database)  

I din profil inkludér toolet _s4-details-info-plugin_.  
```xml
<tool module="s4" name="s4-details-info-plugin" />
```
* Du vil nu for adresser se en sektion, _Info_, i detaljevisningen, som kombinerer _Hvad gælder for_ og _Nærmeste_.  
* Brug ikke dette tool sammen med hverken _s4-details-nearest-plugin_ eller _s4-details-spatialquery-plugin_.  

#### Konfiguration af toolet  

Kopiér toolet til tools/custom og inkludér i profil
```xml
<tool dir="custom" name="s4-details-info-plugin" />
```  

Se efter teksten _Customize HERE_ for hvor du kan tilpasse modulet.  

##### For hvilke resultater, skal der vises _Info_?  

Som standard vises der kun _Info_ for adresser:  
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

Hvis du for eksempel også gerne vil vise info for virksomheder så ret toolet til:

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

##### Hvilke _Nærmeste_ skal vises?  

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
 