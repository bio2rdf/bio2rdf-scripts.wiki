
##Running Bio2RDF scripts
You can run any of the **Bio2RDF R3 scripts** using <code>runparser.php</code> which should be inside your bio2rdf-scripts directory. Every Bio2RDF script may require a different set parameters to correctly execute them. For example:
<pre>
php runparser.php 
</pre>
Will display the complete list of Bio2RDF R3 parsers that you can run: 
<pre>  *parser=clinicaltrials|hgnc|sgd|pdb|pubmed|sabiork|affymetrix|pubchem|pharmgkb|lsr|drugbank|omim|mesh|interpro|ncbigene|irefindex|sider|mgi|homologene|genbank|taxonomy|chembl|wormbase|ctd|uniprot|dbsnp|ndc|biomodels|genage|ipi|pathwaycommons|biopax|refseq|bioportal|iproclass|goa|unists
    description: bio2rdf parser to run
</pre>

If for example you wish to run the MeSh parser:
<pre>
php runparser.php parser=mesh download=true files=all indir=/path/to/data/download/mesh/  outdir=/path/to/data/rdf/mesh/
</pre>
Replace <code>/path/to</code> with the corresponding path to your <code>data/download</code> directory
The resulting RDF files will be stored in the <code>/path/to/data/rdf/mesh</code> directory