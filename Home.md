Welcome to my ci (continuous integration) wiki!

I forked from openfrontier/ci to kfmaster/ci, created branch "docker-compose".

Following are my planned goals for this project:
1. Make this ci environment self-sustained and deplorable on a single VM for quick demo/experiment/POC purpose; 

2. Plan to integrate with a freeipa server (as a container) to support goal #1;

3. Make this project itself developed using this ci tool;
 
4. Use docker-compose (and/or crane) to compose all the containers in this project (to learn docker-composer);

5. Use Ansible playbooks to replace the shell scripts and make the Dockerfile more flexible (to learn Ansible);

6.  Investigate more use cases, create several workflow examples as demo packages that can be instantiated by this project; (for Sysadmin, Network Admin, DBA, Developers etc.)

7. Will try deploy gerrit/jenkins on wildfly; (to learn more about jboss) 

8. Will try keycloak project for single sign on intergration (to learn keycloak)

Work done so far:
* Create a docker-compose.yml, all variables are still static, but all containers can be brough up now;

* Used data containers (based on busybox) and volumes-from to replace the host volumes for gerrit and jenkins conainters

Working in progress:

 * Using ansible to replace all static variables in the docker-compose.yml;


 