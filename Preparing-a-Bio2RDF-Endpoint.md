1. set up a canonical virtuoso db

a. download facet VAD
http://virtuoso.openlinksw.com/download/

b. enable federated queries
using Virtuoso Conductor
* grant select on "DB.DBA.SPARQL_SINV_2" to "SPARQL";
* grant execute on "DB.DBA.SPARQL_SINV_IMP" to "SPARQL";

c. enable CORS
 * see [instructions](http://virtuoso.openlinksw.com/dataspace/doc/dav/wiki/Main/VirtTipsAndTricksCORsEnableSPARQLURLs)

2. use the manager script to create delete virtuoso instances
https://github.com/micheldumontier/php-lib/blob/bio2rdfapi/apps/manager.php

3. use the loader script to get data in
https://github.com/micheldumontier/php-lib/blob/bio2rdfapi/apps/rdfload.php


