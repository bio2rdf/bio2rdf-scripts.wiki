## Bio2RDF Tagging Releases

### Checking out a release with its tag
If you want to work with a specific release repo you can use the tagging system.

List the tags :

    git tags

For example if you want to work with the release2 version of the repo, you need to create a branch that will reflect the repo used to create release :

    git checkout -b releaseX release2

### Create tag

To create a new tag for a new release of version (https://git-scm.com/book/en/v2/Git-Basics-Tagging) :

    git tag -a releaseX -m "release X of Bio2RDF"

