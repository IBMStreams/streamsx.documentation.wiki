We are going to incorporate the branching model of [HubFlow[(http://datasift.github.io/gitflow/index.html), which is based on GitFlow [article](http://nvie.com/posts/a-successful-git-branching-model/).  
Basically, it works like this:
The `gh-pages` branch contains the live code for the site.  
The `develop` branch will contain a the in-progress version of the site, that is not live yet.

In your fork, you will have a copy of the `develop` branch, but any specific changes that you are working on will be in a separate "feature" branch.

When you are done making changes:
1. Merge the changes from your feature branch it into your develop branch:
  - `git hf push`
  -  create a pull request *in your fork* to merge into the `develop` branch, and accept it.
2. Create a pull request to merge the develop branch from your fork into the `develop` branch in the main repository.


Steps to get started:
Read and understand the branching model: http://nvie.com/posts/a-successful-git-branching-model/

Fork the repository.
On github, set up the website for your fork so that others can preview what is in your repository. Go to 'Settings > Github Pages' choose the 'develop' branch.

On your local machine:
1. Clone the repo in your local machine
2. Follow these steps to install HubFlow: http://datasift.github.io/gitflow/TheHubFlowTools.html
3. Initialize hubflow, **making sure to use the -a flag**:
  - `git hf init -a`
  - When asked
  "Branch name for production releases: [master] ", enter "gh-pages", then hit enter.
  - Hit enter for all the other prompts to accept all other defaults.
4. Make your changes, following  steps 3-6 in the guide here: http://datasift.github.io/gitflow/GitFlowForGitHub.html
5.  Note that step 7 needs to be done twice:
 - Whenever you want others to see your changes, for example, merge from your feature branch into the develop branch in your fork. Here, you merge your own pull request.
 - Whenever you want to merge into the main repository, create a pull request that will be merged upon review.



