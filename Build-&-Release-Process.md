## Table of Contents

  * [General Rules and Best Practices](#general-rules-and-best-practices)
  * [Testing and Development Environments](#testing-and-development-environments)
  * [Story Completion and Acceptance Process](#story-completion-and-acceptance-process)
  * [Weekly RC Testing and Deploy Schedule](#weekly-rc-testing-and-deploy-schedule)
  * [Patch Release VS RC Followup](#patch-release-vs-rc-followup)
  * [Helpful Links](#helpful-links)

***

### General Rules and Best Practices

* Doubletap ALL PR’s
* ALL devs with contributing code must PR RC branch
* A review is only valid at the time it is done, if added commits or changes are made reviews will need to be redone
* Please be SURE your branch is on staging and any dependencies are also documented and configured 
* If there are failing elements in a story the story will not be retested until it is reviewed by Shannon and/or Johnny to make sure failing tests are relevant and indeed failing 

***

### Testing and Development Environments 
	
* [STAGING](https://onboarder-staging.g5devops.com) - Development and Branch Testing, used by both Tech Team
* [PRODUCTION](https://onboarder.g5marketingcloud.com/) - The Real Deal, only used for Smoke Testing


***


### Story Completion and Acceptance Process
_Stories that have Product Requirements and are ready to go will be in the `Ready for Dev` pool_

1. Grab story, assign to yourself and mark as `In Development`
2. Create branch based off Master and complete per story requirements
3. Once done QA the branch locally and create a pull request 
5. Once passing tests socialize and get 2 peer reviews
6. Push branch to staging and mark story code complete

***

### Weekly RC Testing and Deploy Schedule

* **Thursday:** Code Cutoff - ONLY stories that have been fully tested, accepted and marked `Done` by EOD will be eligible for the RC proposal

* **Friday:** RC Review and Risk Assessment - Create Release Story & Branch and deploy to `STAGING` for Regression

* **Wednesday:** RC Deployed to `PRODUCTION` & Smoke Tested 

***

### RC Build and Deploy Process
* [Steps to Build and Deploy the RC](TBD)

***

### Patch Release VS RC Followup

**Patch Release (hotfix):** An unforeseen bug fix that has been deemed urgent and/or important Team - only change in normal process is hotfix will be unit tested on STAGING on it's own and then released in the same fashion as above (just with more heat on it) 

**RC Followup:** Anything that is flushed out during regression testing that needs to be added to or amended on the RC

* Should we need this course of action these details will be included with normal release communication 

***


### Helpful Links
* [Project Dashboard](https://stratypus.tk/dev/dashboard)
* [Project Queue](https://stratypus.tk/queues)