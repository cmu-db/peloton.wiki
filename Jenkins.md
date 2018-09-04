As of [a70c7d4](https://github.com/cmu-db/peloton/commit/a70c7d4cd295243bf7b326b2ef17aa0bcf15e9e5), Jenkins operation is driven by the Jenkinsfile in the tree.  In order to create (or re-create) the project on the Jenkins server, the following initial steps must be performed:

1. Login to your GitHub account and then use it to login to the Jenkins server.

1. Select [New Pipeline](http://jenkins.db.cs.cmu.edu:8080/blue/organizations/jenkins/create-pipeline) in the Blue Ocean interface and answer the following:

   1. Select "**GitHub**" for "Where do you store your code?"

   1. Select "**cmu-db**" for "Which organization does the repository belong to?"

   1. Select the "**peloton**" repository and "**Create Pipeline**"

1. Once the pipeline is created, navigate to the [project page](http://jenkins.db.cs.cmu.edu:8080/job/peloton/), and select "**Configure**" from the left sidebar and adjust the following:

* **Branch Sources**
   * **GitHub**
      * **Behaviors** -> **Add**
         * **Discover pull requests from forks**
            * **Strategy**: Merging the pull request with the current target branch revision
            * **Trust**: Contributors
         * **Discover pull requests from origin**
            * **Strategy**: Merging the pull request with the current target branch revision

4. Click "**Save**" at the bottom of the page.

## Preparing new nodes to host Jenkins workers
Our Jenkins environment supports the [Self-Organizing Swarm Modules](https://plugins.jenkins.io/swarm) plugin which makes it very easy to bootstrap new nodes (physical machines or VMs) as Jenkins workers.  Assuming an Ubuntu or Debian host, perform the following steps as ```root``` on the host:

1. Install the JDK
   ```
   apt-get update && apt-get install -y default-jdk-headless
   ```
1. Add a ```jenkins``` user that will run the swarm client
   ```
   useradd -m -s /bin/bash -c jenkins jenkins && echo 'jenkins ALL=(ALL)       NOPASSWD: ALL' > /etc/sudoers.d/jenkins
   ```
1. Create a startup entry for the swarm agent script. **NOTE: adjust ${EXECUTORS} and ${LABELS} accordingly**
   ```
   cat > /etc/systemd/system/jenkins.service << __EOF__
   [Unit]
   Description=Jenkins
   After=network.target
   
   [Service]
   User=jenkins
   Restart=always
   Type=simple
   ExecStart=/home/jenkins/swarm.sh -executors ${EXECUTORS} -labels "${LABELS}" -disableClientsUniqueId
   
   [Install]
   WantedBy=multi-user.target
   __EOF__
   systemctl enable jenkins
   ```
1. Perform the next steps as user ```jenkins```
   ```
   su - jenkins
   ```
1. Create the ```swarm.sh``` script to run the agent
   ```
   cat > $HOME/swarm.sh << __EOF__
   TODO
   __EOF__
   chmod 755 $HOME/swarm.sh
   ```
1. Ensure that old files get cleaned up
   ```
   echo '20 4 * * * find /tmp/workspace -mtime +1 -delete 2> /dev/null' | crontab
   ```
1. Finally, enable the swarm agent as a service
   ```
   sudo systemctl enable jenkins
   ```

## Preparing Docker images to run as Jenkins workers
The following steps (required, unless specified otherwise) describe the preparation of images from the Docker hub as build workers since the default images from are so minimal:

1. pull and run an image of the type you want to configure, e.g.,
   ```
   docker run -it --name jenkins-prep ubuntu:xenial
   ```
1. install any prerequisite packages that are needed for `script/installation/packages.sh` to run, e.g.
   ```
   apt-get -qq update && apt-get -qq -y --no-install-recommends install python-dev lsb-release sudo
   ```
   Some trial and error might be required to determine this list of prerequisites for a particular platform.
1. add a user and group `jenkins` and grant all `sudo` privileges
   ```
   groupadd -g 115 jenkins && useradd -u 106 -g 115 -c jenkins jenkins && echo 'jenkins ALL=(ALL)       NOPASSWD: ALL' > /etc/sudoers.d/jenkins
   ```
   **NOTE: the numbers specified above must exactly match the actual uid and gid of the jenkins user on the server system in order for the Docker containers to work when invoked from Jenkins**
1. *(optional)* prepopulate the image with prerequisite software packages from `packages.sh` do avoid delays fetching software or errors from unavailability of mirrors.  This can be accomplished by either cut and pasting the appropriate sections from `packages.sh` or simply creating a copy of that script in the container and running it there.  The latter option has the benefit of revealing problems before Jenkins attempts to run the script in a real build.
1. *(optional)* clean up any residual package files to save a little on disk space, e.g.,
   ```
   apt-get clean
   ```
1. exit the container and save your work, e.g.,
   ```
   docker commit jenkins-prep ubuntu:xenial
   ```
