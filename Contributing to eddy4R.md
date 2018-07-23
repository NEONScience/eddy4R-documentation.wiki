Contents:
1. [DevOps Approach](#DevOps-Approach)
1. [Github Issue Tracker](#Github-)
2. [Github Forking Workflow](#Github-Forking-Workflow)
3. [Travis-CI](#Travis-CI)

# DevOps Approach




# Github Issue Tracker


[[/img/eddies.gif| "eddies"]]

The suite of eddy4R packages are used to process eddy-covariance data.

[[/img/eddy-covariance.gif| "eddy-covariance"]]

# Github Forking Workflow


# Travis-CI

- Travis-CI documentation for building and testing an R project: https://docs.travis-ci.com/user/languages/r/
- eddy4R implementation:
	- Travis-CI tests the eddy4R docker build process, including installation of dependencies and R-package builds, and runs the gold file regression test (flow.test.gold.eddy.R) to ensure changes to the code base do not impact the resulting output (unless expected and verified, which would include an update to the reference gold file).
	- The NEON-FIU-algorithm master repo is currently set to perform testing on all pull requests made to the repo, and the results of the test will be displayed on the pull request github page (see image below). Green checks indicate the pull request passed testing, and red x's indicate a failed test.
		
		[[/img/Contributing to eddy4R/Travis-CI_1.png| "Travis-CI tests implemented in Github"]]

	-	Inside a new pull request, the following will be displayed if the automated Travis-CI testing passed.
	
	[[/img/Contributing to eddy4R/Travis-CI_2.png| "Travis-CI tests implemented in Github"]]
	
- Travis-CI users guide:
		- First, signup for Travis-CI (https://travis-ci.org/) using your github ID.
    - Next, you can activate repositories that you would like to perform builds and test on. However, not that the repositories available to you are only public repositories. Travis-CI has a separate webpage (https://travis-ci.com/) for private projects. So, you will need to sign up for a Travis Pro account, which comes with 100 free builds. Once you are signed up, you should be able to sync National Ecological Observatory Network private repos and activate them for building and testing.

[[/img/Contributing to eddy4R/Travis-CI_3.png| "Travis-CI tests implemented in Github"]]

  - Once, accounts are activated you should see them in My Repositories tab. The NEONScience/NEON-FIU-algorithm master repo should already be activated. If you want to test your updates prior to sending a pull request, you should activate your fork (e.g. ddurden/NEON-FIU-algorithm-ddurden).
    
    [[/img/Contributing to eddy4R/Travis-CI_4.png| "Travis-CI tests implemented in Github"]]
  
  - Considering you have only 100 free builds, it's suggested that you make some changes to testing settings. These can be found by clicking "More options" ==> "Settings". The most important settings are under "General", I suggest requiring a .yml file be present to build, turn off build branch updates, and turn off build pull request updates (see below for my configuration).
  
  [[/img/Contributing to eddy4R/Travis-CI_5.png| "Travis-CI tests implemented in Github"]]
  
  - Then, if you want to test your code changes before submitting the pull request you can trigger a build. This can be found under "More options" ==> "Trigger build", which will give you the option of which branch you would like to build (see below). This will perform a custom build, and will not add any commits to your github code repo.
  
  [[/img/Contributing to eddy4R/Travis-CI_6.png| "Travis-CI tests implemented in Github"]]
  
- Additional Notes:
		- Travis_CI for R is usually performed on a package basis, not a suite of packages
			- use devtools::use_travis() to automatically add a minimal .travis.yml to your package, add .travis.yml to .Rbuildignore, and add the code for the badge to your README.
			
      - Adding system requirements can be done by
  
  [[/img/Contributing to eddy4R/Travis-CI_7.png| "Travis-CI tests implemented in Github"]]
  
  - Adding docker to services in the travis.yml:
  
  [[/img/Contributing to eddy4R/Travis-CI_8.png| "Travis-CI tests implemented in Github"]]
  
- Future improvements:
	- Travis-CI is integrated with testthat package 
			- True unit testing functionality. Relatively simple to automate for packages, but would require some work up front. 
				- Can be automated for directories or packages
					- R CMD 'check' will perform the package test
- Resources: 
  - Hadley Wickham’s R Packages book has a section on Travis that is short but helpful; it is within the section on automated checking that also has relevant helpful information. The R docs at Travis itself are also quite helpful, although when I am having a real headscratcher of a problem I always wish there was more detail.
    