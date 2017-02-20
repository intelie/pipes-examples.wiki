Para isso é necessário criar uma integração groovy.

    import java.util.concurrent.*;
    import net.intelie.live.*;

    query = '__queries => id as key, description as value' 
    span = 'last 24 hours'
    lookupKey = 'test'
    lookupName = 'Some name'


    map = new ConcurrentHashMap<String, List<String>>();
    live.engine().runQueries(new Query(query).follow().span(span).listenWith([
       onEvent:{ events, history -> events.each({ map[it['key']] = [it['value']] }) } 
    ] as QueryListener.Empty));

    live.engine().addLookupTable(new LookupTable(lookupKey, lookupName, new MapLookup(map)));