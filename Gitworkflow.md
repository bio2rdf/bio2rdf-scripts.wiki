#Git and and the Bio2rdf Project


We have put together a little tutorial for using git and the Bio2RDF project. The current approach for Bio2RDF project is to take advantage of "forks" on github. That is every contributor maintains their own copy of the bio2RDF project. Here you can make any changes you want, address issues in the main repo, and work on new rdfizers. A few tips on getting started can be found here and here. These just relate to the RDF that a script should generate and best practices for leveraging the php-lib package Bio2RDF uses to generate RDF.

## So you Forked a Project

Congrats! You forked the Bio2RDF project (if not see github help on doing so). Now you can get to work helping the life sciences linked data community! The first thing to do before anything else is to add the main Bio2RDF repo to the list of remotes. This is usually called the 'upstream' repository. It is done like so:

	git remote add upstream git://github.com/bio2rdf/bio2rdf-scripts.git

or if you prefer to have a custom name for the upstream branch

	git remote add custom_name_here! git://github.com/bio2rdf/bio2rdf-scripts.git

I would recommend sticking with 'upstream' as its easier to remember once you start working on more projects who owns the main project.

##The workflow

Using git can be confusing at first untill you develop a work flow every time you start working.

###Updating

The first command you should learn is to update your repo when you start working. This is one way to prevent running into conflicts when you go to merge new work or start a new feature.

	git checkout master
	git fetch upstream
	git merge upstream/master

This command will checkout the master branch of YOUR repository and merge with any new updates from the upstream repo (Bio2RDF main repo). From here you can start your new feature development with:

	git checkout -b myfeature_local
	// start your work here and commit often and locall
	git push origin myfeature_local

This will check out a new branch locally with the descriptive title you gave it. After you have commited all your changes you can push to this branch to the remote (your forked repo) repo on github. Keeping all your changes in once branch is nice as it makes merging easier in the future.

###Done and time to Merge with Bio2RDF Main

So you have addressed an issue on Bio2RDF main, made the necessary changes, and now want to push back to the main repo from your forked version. First thing first be sure to have pushed your branch + changes to your forked repository:

    git push origin name_of_branch

 Now you can issue a pull request for that branch. The easiest way to do this is the github interface. Head to your repo and select pull request from the top. On the left will be the upstream repo and on the right is your repo. Select the branch,  from right, you wish to merge with upstream repo. Select the "master" branch from the upstream repo. Assign a person to do code review and select merge.

At this point stop editing the branch! That is unless told to do so by the person doing the merge/code review. It becomes difficult to merge code when it changes while someone is doing a code review. Once the code is merge you can delete your branch via:
    
    #commit changes first
    git checkout master
    git branch -d name_of_branch
   
    # above deletes local branches
    # below deletes remote branch 
    git push origin :name_of_branch
    


###Resolve issues

So you set out to solve a specific issue raised on the tracker. Now, having fixed the issue you want to resolve everything with your pull request. WHen you take out a pull request to merge with bio2rdf upstream simply add "fixes #number_of_issue_here" to automatically have the issue closed when the merge is accepted.

## Tips

####1 - Seeing the Branch name
One tip that makes my life easier is to put a little code in my .bash_profile which tells me which branch I have checked out. This little snippet will only work if you are using Unix or Mac. If someone files a windows solution post below.


	function parse_git_branch_and_add_brackets {
		git branch --no-color 2> /dev/null | sed -e '/^[^*]/d' -e 's/* \(.*\)/\ \[\1\]/'
	}

	PS1="\h:\W \u\[\033[0;32m\]\$(parse_git_branch_and_add_brackets) \[\033[0m\]\$ "


####2 - Changing a Remote Name

if for some reason you want to change your remote names:

	git remote set-url origin git://new.url.here


Cheers,

D