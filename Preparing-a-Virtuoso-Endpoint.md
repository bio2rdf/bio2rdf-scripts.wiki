Set up Virtuoso db

a. download facet VAD
http://virtuoso.openlinksw.com/download/

b. enable federated queries
using Virtuoso Conductor
* grant select on "DB.DBA.SPARQL_SINV_2" to "SPARQL";
* grant execute on "DB.DBA.SPARQL_SINV_IMP" to "SPARQL";

c. enable CORS
 * see [instructions](http://virtuoso.openlinksw.com/dataspace/doc/dav/wiki/Main/VirtTipsAndTricksCORsEnableSPARQLURLs)




