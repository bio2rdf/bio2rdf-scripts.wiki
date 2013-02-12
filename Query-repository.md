1. <b>Reasoning over the Gene Ontology with the Biomodels database</b>
<p>the following query will count all the biochemical reactions in the biomodels database that are involved in "protein catabolic process". It works first by getting all the biochemical reactions labelled with that GO term (using the bioportal endpoint), and joining these results with all the biochemical reactions that are annotated with GO terms that are more specific than "protein catabolic process" </p>

use SPARQLbin: http://sparqlbin.com/#862e8b4ded87331146c5fe89266b1e34

or go to [http://bioportal.bio2rdf.org/sparql](http://bioportal.bio2rdf.org/sparql) and type in the sparql box:

<pre><code>
SELECT ?go ?label count(distinct ?x)
WHERE {
   { 
    # get all the biochemical reactions specifically labelled with protein catabolic process
    ?go rdfs:label ?label .
    FILTER regex(?label, "^protein catabolic process")
    service &lt;http://biomodels.bio2rdf.org/sparql&gt; {
     ?x &lt;http://bio2rdf.org/biopax_vocabulary:identical-to&gt; ?go . 
     ?x a &lt;http://www.biopax.org/release/biopax-level3.owl#BiochemicalReaction&gt; .
    } # end service

   } UNION {
    # get all the biochemical reactions that are more specific than "protein catabolic process"
    ?go rdfs:label ?label .
    ?go rdfs:subClassOf ?tgo OPTION (TRANSITIVE) . # get all the subclasses of the target to term
    ?tgo rdfs:label ?tlabel .
    FILTER regex(?tlabel, "^protein catabolic process")
    service &lt;http://biomodels.bio2rdf.org/sparql&gt; {
     ?x &lt;http://bio2rdf.org/biopax_vocabulary:identical-to&gt; ?go . 
     ?x a &lt;http://www.biopax.org/release/biopax-level3.owl#BiochemicalReaction&gt; .
    } # end service
   } # end union
} # end where
</code></pre>