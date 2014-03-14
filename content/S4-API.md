This is the interface of s4:  
* s4Hit, function which is called when the user selects a result.
 * Calls all listeners and
 * (if no listener has returned false) marks the result in the map
* _s4Searchers, Array of searchers. Push a searcher to this array to make it active
* _s4OnSelect, Array of listeners to Select events. Alistener is a function which is called with on argument: *result*.

Please see [How to use the datasource searcher](Datasource-Searcher) for examples of usage