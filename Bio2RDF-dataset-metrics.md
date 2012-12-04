# Bio2RDF dataset metrics

Each Bio2RDF dataset includes a set of metrics that quantitatively summarize their contents. Here we show you how to use them to explore our data. All of these metrics are available in a named graph at the corresponding dataset SPARQL endpoint. The named graph IRI takes the form 'http://bio2rdf.org/bio2rdf-[dataset]-statistics. For example, the metrics for the CTD dataset are available at the CTD SPARQL endpoint in the graph 'http://bio2rdf.org/bio2rdf-ctd-statistics'. 

Bio2RDF dataset metrics are serialized using the 'dataset' namespace. Each metric is linked to a single IRI that is composed of 'http://bio2rdf.org/dataset_resource:' followed by a unique MD5 hash for each dataset and typed as 'http://bio2rdf.org/dataset_vocabulary:Endpoint'. This resource is linked to each metric by a metric specific predicate. For example, the predicate that links the Bio2RDF dataset IRI to its triple count is 'http://bio2rdf.org/dataset_vocabulary:has_triple_count'. In the case of metrics that have multiple results, such as the frequency of resources of each type in a dataset, each result is given a unique IRI generated with an MD5 hash, which is linked to the IRI of the dataset resource being counted (e.g. the IRI of a given type) and a literal for its frequency.

For every dataset, we have computed the following metrics (included are examples from the CTD dataset) :

### 1. total number of triples
SPARQL:
```
  PREFIX data_vocab: <http://bio2rdf.org/dataset_vocabulary:>
  SELECT *
  FROM <http://bio2rdf.org/ctd-statistics>
  WHERE {
   ?endpoint a data_vocab:Endpoint.
   ?endpoint data_vocab:has_triple_count ?tc .
  }
```
   View results by clicking [here](http://s4.semanticscience.org:16004/sparql?default-graph-uri=&query=++PREFIX+data_vocab%3A+%3Chttp%3A%2F%2Fbio2rdf.org%2Fdataset_vocabulary%3A%3E%0D%0A++SELECT+*%0D%0A++FROM+%3Chttp%3A%2F%2Fbio2rdf.org%2Fctd-statistics%3E%0D%0A++WHERE+%7B%0D%0A+++%3Fendpoint+a+data_vocab%3AEndpoint.%0D%0A+++%3Fendpoint+data_vocab%3Ahas_triple_count+%3Ftc+.%0D%0A++%7D&format=text%2Fhtml&timeout=0&debug=on), there are 151485732 triples in the CTD dataset.
  

### 2. number of unique subjects

SPARQL:
```
  PREFIX data_vocab: <http://bio2rdf.org/dataset_vocabulary:>
  SELECT *
  FROM <http://bio2rdf.org/ctd-statistics>
  WHERE {
   ?endpoint a data_vocab:Endpoint.
   ?endpoint data_vocab:has_unique_subject_count ?sc .
  }
```

 View results by clicking [here](http://s4.semanticscience.org:16004/sparql?default-graph-uri=&query=+PREFIX+data_vocab%3A+%3Chttp%3A%2F%2Fbio2rdf.org%2Fdataset_vocabulary%3A%3E%0D%0A++SELECT+*%0D%0A++FROM+%3Chttp%3A%2F%2Fbio2rdf.org%2Fctd-statistics%3E%0D%0A++WHERE+%7B%0D%0A+++%3Fendpoint+a+data_vocab%3AEndpoint.%0D%0A+++%3Fendpoint+data_vocab%3Ahas_unique_subject_count+%3Fsc+.%0D%0A++%7D%0D%0A&format=text%2Fhtml&timeout=0&debug=on), there are 13627566 unique subject IRIs in the CTD dataset.

### 3. number of unique predicates
   
   This metric describes the total number of unique predicates in a dataset. For example, there are 27 unique predicate IRIs in the CTD dataset.

### 4. number of unique objects

   This metric describes the total number of unique objects in a dataset. For example, there are 14136295 unique object IRIs in the CTD dataset.

### 5. number of unique types

   This metric describes the total number of each type in a dataset. For example, there 11632475 entities of the type 'http://bio2rdf.org/ctd_vocabulary:Gene-Disease-Association'.

### 6. unique predicate-object links and their frequencies
   
   This metric describes the number of unique objects linked by a given predicate. For example, the predicate 'http://bio2rdf.org/ctd_vocabulary:gene' is linked to 12050897 unique object IRIs.

### 7. unique predicate-literal links and their frequencies
	
   This metric describes the number of unique literals linked by a given predicate. For example, the predicate 'http://purl.org/dc/terms/description' is linked to 9814 unique literals.

### 8. unique subject-predicate-unique object links and their frequencies
	
   This metric describes the number of unique subjects and objects linked by a given predicate. For example, the 'http://bio2rdf.org/ctd_vocabulary:disease' links 12764011 unique subjects to 8039 unique objects.

### 9. unique subject-predicate-unique literal links and their frequencies

   This metric describes the number of unique subjects and literals linked by a given predicate. For example, the predicate 'http://bio2rdf.org/ctd_vocabulary:action' links 418422 unique subjects to 2045 unique literals.

### 10. unique subject type-predicate-object type links and their frequencies
	
   This metric describes the frequencies of a given subject and object type as linked by a specific predicate. For example, the predicate 'http://bio2rdf.org/ctd_vocabulary:chemical' links 418413 subjects of type 'http://bio2rdf.org/ctd_vocabulary:Chemical-Gene-Association' to 9447 objects of type 'http://bio2rdf.org/ctd_vocabulary:Chemical'.

## Representing Bio2RDF dataset metrics in RDF

All of these metrics are serialized as linked data and available in a named graph at the corresponding dataset SPARQL endpoint and faceted browser. The named graph IRI takes the form 'http://bio2rdf.org/bio2rdf-[dataset]-statistics. For example, the metrics for the CTD dataset are available at the CTD SPARQL endpoint in the graph 'http://bio2rdf.org/bio2rdf-ctd-statistics'. The dataset metrics are also available to download at the dataset download link.

Bio2RDF dataset metrics are serialized using the 'dataset' namespace. Each metric is linked to a single IRI that is composed of 'http://bio2rdf.org/dataset_resource:' followed by a unique MD5 hash for each dataset and typed as 'http://bio2rdf.org/dataset_vocabulary:Endpoint'. This resource is linked to each metric by a metric specific predicate. For example, the predicate that links the Bio2RDF dataset IRI to its triple count is 'http://bio2rdf.org/dataset_vocabulary:has_triple_count'. In the case of metrics that have multiple results, such as the frequency of resources of each type in a dataset, each result is given a unique IRI generated with an MD5 hash, which is linked to the IRI of the dataset resource being counted (e.g. the IRI of a given type) and a literal for its frequency. For example, the triples describing the CTD dataset metrics object and the frequency of the 'Gene-Disease-Association' type are:

`dataset_resource:bbd4dd3c1c92f3e76314584f37e331db rdf:type dataset_vocabulary:Endpoint .`
`dataset_resource:bbd4dd3c1c92f3e76314584f37e331db dataset_vocabulary:has_type_count dataset_resource:31692d09f9ac2b46770acb2e441beaed .`
`dataset_resource:31692d09f9ac2b46770acb2e441beaed dataset_vocabulary:has_type ctd_vocabulary:Gene-Disease-Association .`
`dataset_resource:31692d09f9ac2b46770acb2e441beaed dataset_vocabulary:has_count "11632475" .`

## Developing useful SPARQL queries using dataset metrics
The subject type-predicate-object type metric gives the necessary information to understand how entities are related to one another in a dataset. It can also inform the construction of an immediately useful SPARQL query, without losing time generating "exploratory" queries to become familiar with the dataset model. For example, the subject type-predicate-object type metrics for CTD show that there are records that link  Chemical-Disease Associations, Chemicals and Diseases via the 'http://bio2rdf.org/ctd_vocabulary:chemical' and 'http://bio2rdf.org/ctd_vocabulary:disease' predicates, respectively. These metrics allow one to construct the following query to retrieve the chemicals and diseases that are associated in the CTD dataset: 

`SELECT ?cdi ?chemicalLabel ?diseaseLabel .`  
`WHERE {`  
	  `?cdi rdf:type <http://bio2rdf.org/ctd_vocabulary:Chemical-Disease-Association> .`  
`?cdi <http://bio2rdf.org/ctd_vocabulary:chemical> ?chemical .`  
`?chemical rdf:type <http://bio2rdf.org/ctd_vocabulary:Chemical> .`  
`?cdi <http://bio2rdf.org/ctd_vocabulary:disease> ?disease .`  
`?disease rdf:type <http://bio2rdf.org/ctd_vocabulary:Disease> .`  
`?chemical rdfs:label ?chemicalLabel .`  
`?disease rdfs:label ?diseaseLabel .`  
`}`  