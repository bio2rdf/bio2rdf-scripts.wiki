#Bio2RDF Release 3

The Bio2RDF crew is working hard to bring about release 3 of the scripts this summer. As part of this effort, there has been alot of work to update the libraries used to generate the RDF to make it easier, cleaner, and coherent across bio2RDF scripts. This tutorial covers some of the changes to the Bio2RDF API and shows the proper way to use the library in a script.


## BoilerPlate

The code below is the boiler plate for writing a script under the new Bio2RDF api.

class NameOfSript extends Bio2RDFizer
{
  function __construct($argv) {
    parent::__construct($argv,"nameofscript");
    // parameters are added like so
    parent::addParameter('param',true,null,'all','');  // parameter name, required, not really sure, default value
    parent:: initialize();
   }
  function Run(){
   // whatever you do to run the code
   return true;
  }
}
$a = new BioRDFApp($argv);
?>