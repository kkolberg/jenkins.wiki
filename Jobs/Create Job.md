## Create Jenkins Job

1. Name Job
1. Select Pipeline
1. Create
1. Enable Github project and set repo https url
1. Enable discard old builds
1. Specify number of days and/or max number of builds to keep
1. Set build trigger
1. Enable This project is parameterized

    * add Readonly String Parameter
    * name it SSH_REPO
    * set repo's ssh url

1. Under Pipeline select Pipeline script from SCM

    * Select Git as SCM
    * Set the ssh address to jenkins repo
    * Select jenkins-git as Credentials
    * Set path to the job groovy script
    
1. Save
1. Test building job manually

## Optional Deploy specific tag

1. Enable This project is parameterized
2. Select Dynamic Choice Parameter (Scriptler)
3. Set name to TAG
4. Set script to TagBranches
5. Add parameter

    * set name to repo
    * set value as Github repo https url

6. Add parameter

    * set name to type
    * set value to tags

## Optional Deploy specific branch

1. Enable This project is parameterized
2. Select Dynamic Choice Parameter (Scriptler)
3. Set name to BRANCH
4. Set script to TagBranches
5. Add parameter

    * set name to repo
    * set value as Github repo https url

6. Add parameter

    * set name to type
    * set value to heads