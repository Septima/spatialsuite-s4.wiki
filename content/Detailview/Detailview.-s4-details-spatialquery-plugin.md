Dette tool tilføjer en _Hvad gælder for_ sektion i detaljevisningen.  

I din profil brug toolet _s4-details-spatialquery-plugin_
```xml
<tool module="s4" name="s4-details-spatialquery-plugin" />
```
* Nu vil du se, at der bliver vist _Hvad gælder for_ for alle resultater.  

#### Konfiguration af toolet  

Kopiér toolet til tools/custom og inkludér i profil
```xml
<tool dir="custom" name="s4-details-spatialquery-plugin" />
```  

Se efter teksten _Customize HERE_ for hvor du kan tilpasse modulet.  

##### For hvilke resultater, skal der vises _Hvad gælder for_?  

Som standard vises _Hvad gælder for_ for alle resultater
```javascript  
			//Customize HERE
	  		if (_s4Params.indexsearcher && _s4Params.indexsearcher.enabled){
				_s4Params.indexsearcher.searcher.addDetailHandlerDef(handlerDef);
			}
			if (_s4Params.dawasearcher && _s4Params.dawasearcher.enabled){
				_s4Params.dawasearcher.searcher.addDetailHandlerDef(handlerDef);
			}
			if (_s4Params.geosearcher && _s4Params.geosearcher.enabled){
				_s4Params.geosearcher.searcher.addDetailHandlerDef(handlerDef);
			}
			if (_s4Params.cvrsearcher && _s4Params.cvrsearcher.enabled){
				_s4Params.cvrsearcher.searcher.addDetailHandlerDef(handlerDef);
			}
			if (_s4Params.plansearcher && _s4Params.plansearcher.enabled){
				_s4Params.plansearcher.searcher.addDetailHandlerDef(handlerDef);
			}
```  
Udkommentér, hvor du _ikke_ ønsker _Hvad gælder for_. For eksempel udkommentér geosearcher således:
```javascript  
			//Customize HERE
	  		if (_s4Params.indexsearcher && _s4Params.indexsearcher.enabled){
				_s4Params.indexsearcher.searcher.addDetailHandlerDef(handlerDef);
			}
			if (_s4Params.dawasearcher && _s4Params.dawasearcher.enabled){
				_s4Params.dawasearcher.searcher.addDetailHandlerDef(handlerDef);
			}
			if (_s4Params.geosearcher && _s4Params.geosearcher.enabled){
			//	_s4Params.geosearcher.searcher.addDetailHandlerDef(handlerDef);
			}
			if (_s4Params.cvrsearcher && _s4Params.cvrsearcher.enabled){
				_s4Params.cvrsearcher.searcher.addDetailHandlerDef(handlerDef);
			}
			if (_s4Params.plansearcher && _s4Params.plansearcher.enabled){
				_s4Params.plansearcher.searcher.addDetailHandlerDef(handlerDef);
			}
```  
