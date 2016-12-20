## Create Jenkins Job

1. Name Job
2. Select Pipeline
3. Create
4. Enable Github project and set repo https url
5. Set build trigger
6. Under Pipeline select Pipeline script from SCM
7. Select Git as SCM
8. Set the ssh address to jenkins repo
9. Select jenkins-git as Credentials
10. Set path to the job groovy script
11. Save
12. Test building job manually

## Optional parameterized job

1. Enable This project is parameterized
2. Select Dynamic Choice Parameter (Scriptler)
3. Set name to TAG
4. Set script to Tags
5. Add parameter name as repo
6. Set Github repo https url