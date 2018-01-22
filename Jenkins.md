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
