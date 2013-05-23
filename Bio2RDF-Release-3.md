#Bio2RDF Release 3

The Bio2RDF crew is working hard to bring about release 3 of the scripts this summer. As part of this effort, there has been alot of work to update the libraries used to generate the RDF to make it easier, cleaner, and coherent across bio2RDF scripts. This tutorial covers some of the changes to the Bio2RDF API and shows the proper way to use the library in a script.

## BoilerPlate

The code below is the boiler plate for writing a script under the new Bio2RDF api.

``` php
<?php
class NameOfSript extends Bio2RDFizer
{
  function __construct($argv) {
    parent::__construct($argv,"nameofscript");
    // parameters are added like so
    parent::addParameter('param',true,null,'all','');  // parameter name, required, not really sure, default value
    parent:: initialize();
   }

  // set up the script. set the in directory and out directory etc
  function Run(){
   // whatever you do to run the code
   $this->parse();
   return true;
  }
   // do what needs to be done to parse the data
  function parse(){
  }
}
$a = new BioRDFApp($argv);
?>
```

Once you get the boiler plate copied its time to start the setup. This means getting and setting in and out directories and files to read and write too.

Getting a parameter:

    $param = parent::getParameterValue('parameter');

Setting a read file:

    $file = parent::setReadFile('filename');

Setting the file to write the triples to:

    $outfile = parent::setWriteFile("path to file",true|false); here the boolean is to set if the flag will be compressed or not

##Common Patterns

Below are some common patterns for doing the basic tasks of setting up a script, downloading files, parsing a file type, and annotating records.
