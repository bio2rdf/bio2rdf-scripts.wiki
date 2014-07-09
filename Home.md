[Bio2RDF](http://bio2rdf.org) is an [open-source project](https://github.com/bio2rdf/) that uses Semantic Web technologies to build and provide the largest network of [Linked Data](http://linkeddata.org/) for the Life Sciences. Bio2RDF defines a set of [simple conventions](https://github.com/bio2rdf/bio2rdf-scripts/wiki/RDFization-Guide) to create RDF(S) compatible Linked Data from a diverse set of heterogeneously formatted sources obtained from multiple data providers. 

**Bio2RDF Release 3 (July 2014) Release Notes:**
* 10 billion triples across [29 datasets](http://download.bio2rdf.org/release/3/release.html)
 ** new datasets include: clinicaltrials.gov, dbSNP, GenAge, GenDR, LSR, OrphaNet, PubMed, SIDER, WormBase)
* more complete [dataset statistics](https://github.com/bio2rdf/bio2rdf-scripts/wiki/Bio2RDF-Release-3-Summary-Statistics)
* hundreds of bug fixes to improve overall representation of datasets.
* every URI is typed as an instance of an owl:Class, owl:ObjectProperty, or owl:DatatypeProperty, as well as typed as an instance of a Resource in the dataset and linked to a description from the Life Science Registry (LSR)
* CORS-enabled, text indexed, SPARQL 1.1 endpoints using Virtuoso 7.1.0
* and as always, [open source scripts](https://github.com/bio2rdf/bio2rdf-scripts) and [downloadable content](http://download.bio2rdf.org/release/3/): 

Bio2RDF Release 2 (Jan 2013) Features:
* 1 billion triples across [19 datasets](http://download.bio2rdf.org/release/2/release.html)
* [updated, MIT licensed scripts](https://github.com/bio2rdf/bio2rdf-scripts/wiki/MIT-License) available for any use (including commercial use), modification and redistribution.
* IRI normalization through a common dataset registry
* [dataset provenance](https://github.com/bio2rdf/bio2rdf-scripts/wiki/Bio2RDF-Dataset-Provenance) to inform a user of what version of data they are using and how it was generated.
* [dataset statistics](https://github.com/bio2rdf/bio2rdf-scripts/wiki/Bio2RDF-dataset-metrics) to describe intra and inter dataset connectivity. 
* [public CORS-enabled SPARQL 1.1 endpoints](http://download.bio2rdf.org/release/2/release.html) for faceted search and federated SPARQL queries
* [downloadable content](http://download.bio2rdf.org/) RDF files and full text-indexed Virtuoso triple stores

**Bio2RDF Resources:**
* [[RDFization Guide|https://github.com/bio2rdf/bio2rdf-scripts/wiki/RDFization-Guide]] 
* [[How to build a Bio2RDF Release 3 dataset|https://github.com/bio2rdf/bio2rdf-scripts/wiki/How-to-build-a-Bio2RDF-Release-3-dataset]]
* [[Bio2RDF Release 2 ICBO 2013 tutorials|https://github.com/bio2rdf/bio2rdf-scripts/wiki/Bio2RDF-Release-2-ICBO-Tutorials]]
* [[Discussion Forum|https://groups.google.com/forum/?fromgroups#!forum/bio2rdf]]
* [[Query Repository]]
* [[Bio2RDF Media]]
* [[Cite Bio2RDF]]
* [[Terms of use]]
* [[GitHub Workflow|https://github.com/bio2rdf/bio2rdf-scripts/wiki/Bio2RDF-Git-Workflow]]