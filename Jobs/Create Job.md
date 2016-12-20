## Create Jenkins Job

1. Name Job
1. Select Pipeline
1. Create
1. Enable Github project and set repo https url
1. Enable discard old builds
1. Specify number of days and/or max number of builds to keep
1. Set build trigger
1. Under Pipeline select Pipeline script from SCM
1. Select Git as SCM
1. Set the ssh address to jenkins repo
1. Select jenkins-git as Credentials
1. Set path to the job groovy script
1. Save
1. Test building job manually

## Optional parameterized job

1. Enable This project is parameterized
2. Select Dynamic Choice Parameter (Scriptler)
3. Set name to TAG
4. Set script to Tags
5. Add parameter name as repo
6. Set Github repo https url