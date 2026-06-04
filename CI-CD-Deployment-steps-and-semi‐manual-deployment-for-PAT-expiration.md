> [!TIP]
> ${\color{green}Pre-running \space recommendation}$ Log using ssh to the runner machine, 10.24.80.173, perform a (docker system prune) to free hard drive space, and stop the running containers of BE and FE of this machine to free resources and reduce the possible errors of deployment.

## **Deployment for develop**
On the ERAS Repository, navigate to actions and select "Deploy process on runner"

Set the branch as Develop and the environment as develop (Default configuration)

<img width="1658" height="auto" alt="image" src="https://github.com/user-attachments/assets/e384db49-6c47-412f-b5f4-e0814f8bbeda" />

and press Run Workflow

## **Deployment for staging**

Now, ${\color{red}staging}$ has a special case because the branch of production should have a different name following the release plan. 

**IMPORTANT:** 

Due to this line in the file: `stage_deploy_runner.yml`, which expects a variable to change the name branch for example some release, or by default 'main' branch.
<img width="1567" height="auto" alt="image" src="https://github.com/user-attachments/assets/a4857755-a158-4bc3-9061-0cf1e6087df8" />

The created branch should have the same name to the branch in ERAS-FE for Front end and ERAS-BE Back end.

1.- Set the permission for the new branch of ${\color{red}staging}$ on the ${\color{red}staging}$ environment:

* Navigate to Settings/Secrets and variables/Actions

<img width="1366" height="auto" alt="image" src="https://github.com/user-attachments/assets/9c0ce88f-a223-4e2e-8d9f-ec42561a4346" />

* Click on the button Manage environment secrets

<img width="700" height="auto" alt="image" src="https://github.com/user-attachments/assets/e7766e65-a0ac-4fa9-b933-b2f086f8796c" />


* Click on ${\color{red}staging}$

<img width="700" height="auto" alt="image" src="https://github.com/user-attachments/assets/b388c8f2-e082-4c45-98e1-6bd7f07b9b4b" />

* Set the new branch for release in the list of allowed branchs

<img width="700" height="auto" alt="image" src="https://github.com/user-attachments/assets/975b0148-1bb0-4208-87fc-baca9cb0008c" />

2.- Set the name of the branch as a variable

* Navigate again to Settings/Secrets and variables/Actions and press the variables tab

<img width="808" height="auto" alt="image" src="https://github.com/user-attachments/assets/f4cdbcad-adab-48c4-abf7-834d98529f36" />

* and search the repository variables

<img width="861" height="auto" alt="image" src="https://github.com/user-attachments/assets/c0493c2a-bbb9-4df2-bea3-63983cd7593c" />

* Update the ERAS_RELEASE_BRANCH with the new branch for release

3.- Navigate the Actions of the Eras project

* Press Run Workflow and populate the information on this order: Set the branch on the new production branch, wait for some seconds and when the list is updated select the production environment

4.- Press Run Workflow

Note: The extra steps for production are required for security and confirm that only the changes on the right release branch are used for the final deployment.

The configuration should look as:

<img width="1919" height="auto" alt="image" src="https://github.com/user-attachments/assets/c79a6783-3824-4c5b-b250-b6a24cc49bdd" />

## **Deployment for Production**

Similar to develop navigate to the Github action on the ERAS Project repository but follow this order of configuration.
1. Set the branch on main (wait some seconds to have the updated list of devices).
2. Set the environment staging and click on "Run workflow".
The configuration should look as:
<img width="1885" height="auto" alt="image" src="https://github.com/user-attachments/assets/91163478-1031-4f9d-bf74-1047b2bf1cb8" />

## **Emergency semi manual deployment when the PAT is expired.**

Recommended only for Develop environments

When a PAT token expires the first symptom appears on the execution of the submodules

<img width="1537" height="auto" alt="image" src="https://github.com/user-attachments/assets/cca3f414-e7b5-42dc-9a1e-dbd29d1aba6e" />

The way to solve is copyng the information for the deploy on the same log

<img width="690" height="auto" alt="image" src="https://github.com/user-attachments/assets/2d57dda2-da20-452c-99fd-eaed7360d4b6" />

for Back end and for Front end

<img width="966" height="auto" alt="image" src="https://github.com/user-attachments/assets/20ec3b72-be62-4bb3-bf7b-a9d2a1515bab" />

The navigate to the workflow RW - Test - Package - Runner of Back end and expand Run workflow
<img width="1754" height="auto" alt="image" src="https://github.com/user-attachments/assets/bd79308b-4b6c-44c4-befa-8ff2e0e9763f" />

populate the data with the copied data from the failed attempt to deploy the BE and press the green button Run Workflow and wait until the process is completed

Do the same with the data of the failed FE deploy on the FE repository Workflows EX:

<img width="1706" height="auto" alt="image" src="https://github.com/user-attachments/assets/18a0bad4-9cf0-4ea8-bf29-0184f7cf1320" />

When you got both processes executed return to the ERAS Project execution of the workflow and Press re-run for the second job Prepare-and-Dispach

<img width="374" height="auto" alt="image" src="https://github.com/user-attachments/assets/eeffab63-6a91-481d-bb65-5086a999a94d" />

The data on the runner should be used for the release, after the workflow is completed, validate that the new versions are deployed in the docker ps command.

