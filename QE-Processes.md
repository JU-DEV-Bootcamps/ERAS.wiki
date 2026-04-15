# Purpose
Explain how QE work is done day-to-day

🚀 Deployment Process

Standardize QE responsibilities during deployment of changes to Development environment



### Requirements:
1. Have installed Ubuntu
2. Have Installed DBeaver

## Deployment steps (step-by-step):

1. Open Github and Navigate to ERAS Project Dashboard
https://github.com/orgs/JU-DEV-Bootcamps/projects/2
2. Check that Ready for 'Testing > testing' column display any item(s)
3. Verify that there are pull requests pending to be deployed
4. Open DBeaver
5. Recreate eras_db.Delete eras_db and recreate it with the same name(This steps is done only if Data is corrupted or DB changes)
1. Ubuntu should be already installed
2. Open file explorer and type \\wsl$
2. Navigate to \\wsl.localhost\Ubuntu\home\lenny
3. Copy the test_act.pem key to this folder 
6. Open Ubuntu terminal
	6.1 Set Permissions:  
		Chmod 600  test_act.pem
	6.2 Connect to the Dev environment:  
		ssh -i test_act.pem ubuntu@10.24.80.173
	6.3 List the containers:
		docker ps 
	6.4 Stop docker containers of both Frontend and Backend
		docker stop  <Container ID> ==> Frontend
		docker stop  <Container ID> ==> Backend
	6.5 Clean the containers stopped
		docker system prune 
7. Go back to GitHub 
8. Navigate to Repositories and search for ERAS: https://github.com/JU-DEV-Bootcamps/ERAS
9. Click on Actions
10. Select Deploy process on runner
https://github.com/JU-DEV-Bootcamps/ERAS/actions/workflows/stage_deploy_runner.yml

11. Expand 'Run Workflow' dropdown and set development branch
Use Workflow from: develop
Select the environment: develop
12. Click Run Workflow
13. Wait until deployment is completed successfully 12-20 mins approximately
14. Open the development environment and verify it works as expected

**If any issues:**
If deployment failed, inform to Technical Lead
