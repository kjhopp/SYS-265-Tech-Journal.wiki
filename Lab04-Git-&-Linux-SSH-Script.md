## Computers Used in the Lab:
* docker01
* mgmt01
* web01

## GitHub used
* username: kjhopp
* email: kathryn.hopkins@mymail.champlain.edu
* SYS-265-Tech-Journal Repository

# Git
* make sure that git is installed on docker01-katie you can install with this command: `sudo apt install git`
* how to pull down the private repo to docker01 (use the correct repo and email):
![image](https://user-images.githubusercontent.com/56058382/110716711-ab7c4f80-81d5-11eb-9267-8cdd85329c23.png)
* create a directory structure with the files, 50-cloud-init.yaml, cloud.cfg, docker-compose.yml, docker.txt, and hosts
* add and commit and push with the following commands:
![image](https://user-images.githubusercontent.com/56058382/110718691-8093fa80-81d9-11eb-9ed3-58bd7d6dd6ce.png)
* once pushing the files should be in your github
* delete the README.md with the following commands 
> `rm README.md`
> `git checkout .`

# Git on Windows
* install git on the mgmt01 machine
* clone the repo used above on mgmt01 with the git code that was used earlier in the lab
* create a mgmt01 directory that has a READ.me file
![image](https://user-images.githubusercontent.com/56058382/110888153-9b3da080-82b9-11eb-9f49-9316b95052ef.png)
* do the commands used above to add, commit, and push what you did to the github
#Git pull
* on docker01 -- need to update what was changed on mgmt01 with the following code:
![image](https://user-images.githubusercontent.com/56058382/110888483-48b0b400-82ba-11eb-91c0-bcfc391da0ba.png)

#
# Part 2: Hardening SSH
* on web01

