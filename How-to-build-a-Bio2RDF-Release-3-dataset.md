This guide will explain how you can create your own local version of any of the '''Bio2RDF Release 3''' scripts through some worked examples. For this guide, you will need to be familiar with the basics of Git and GitHub as well as running programs from your command line . If this describes you, then read on!


# Requirements
* PHP 5.2 or above installed and accessible to your user's PATH
* Install the php5-cli package using apt:
  <code>
  $ sudo apt-get install php5-cli
  </code>


=== Windows 7 ===
Morbi suscipit, enim lacinia pharetra mollis, tellus quam malesuada magna, eu iaculis est quam ut massa. In 

=== Mac OSX ===
hac habitasse platea dictumst. Nullam sagittis, risus eu tincidunt sodales, magna nisi tempor justo, quis 

=== Ubuntu/Debian ===
Install the php5-cli package using apt:

<code>
$ sudo apt-get install php5-cli
</code>

== Setting up  ==
Bio2RDF scripts In this step you will need to create a directory where the source documents will be downloaded to by the Bio2RDF Release 3 script. You will also need to create a directory where the RDFized files will be located. 


== Download Bio2RDF R3 Scripts ==
Get the most up to date version of '''Bio2RDF Release 3''' scripts by cloning the [[Release 3| https://github.com/bio2rdf/bio2rdf-scripts/tree/release3]]  branch from our GitHub:

<pre>
git clone -b release3 --single-branch https://github.com/bio2rdf/bio2rdf-scripts.git
</pre>

This command will output something that is similar to: 

<pre>Cloning into 'bio2rdf-scripts'...
remote: Counting objects: 4464, done.
remote: Compressing objects: 100% (1995/1995), done.
remote: Total 4464 (delta 2056), reused 4312 (delta 1916)
Receiving objects: 100% (4464/4464), 22.08 MiB | 1.23 MiB/s, done.
Resolving deltas: 100% (2056/2056), done.
Checking connectivity... done</pre>

Now you will have a directory named '''bio2rdf-scripts''' containing only the scripts that belong to Release 3. For this tutorial we will . You will need it in the next step.

== Clone the php-lib repository ==
'''Bio2RDF Release 3''' scripts depend on some external libraries that must be cloned and placed on a sibling directory to your bio2rdf-scripts repo cloned in the previous step. So go into the parent directory of bio2rdf-scripts and run the following command:

<code> </code>  




== How to run a Bio2RDF R3 rdfizer script ==
Morbi suscipit, enim lacinia pharetra mollis, tellus quam malesuada magna, eu iaculis est quam ut massa. In hac habitasse platea dictumst. Nullam sagittis, risus eu tincidunt sodales, magna nisi tempor justo, quis dictum est dui in turpis. Aliquam id molestie nisi. Ut pharetra facilisis nulla. Quisque facilisis, est id adipiscing accumsan, arcu felis tempor orci, vel varius dui mauris ac velit. Nullam sit amet congue arcu, nec interdum nisi.
Morbi suscipit, enim lacinia pharetra mollis, tellus quam malesuada magna, eu iaculis est quam ut massa. In hac habitasse platea dictumst. Nullam sagittis, risus eu tincidunt sodales, magna nisi tempor justo, quis dictum est dui in turpis. Aliquam id molestie nisi. Ut pharetra facilisis nulla. Quisque facilisis, est id adipiscing accumsan, arcu felis tempor orci, vel varius dui mauris ac velit. Nullam sit amet congue arcu, nec interdum nisi.