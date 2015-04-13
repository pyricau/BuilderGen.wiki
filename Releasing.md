This page describes how to create a new BuilderGen release.

Use the following commands to create a new stable release :

    # cd to the project directory
    cd BuilderGen
    # Prepare the release
    mvn release:prepare
    # Perform the release
    mvn release:perform
    # Commit artifacts to the Github hosted Maven repository
    git add .
    git commit -m "Pushing artifacts for stable release"
    git push

Use the following commands to create a new snapshot release :

    # cd to the project directory
    cd BuilderGen
    # Build and deploy the snapshot
    mvn clean deploy -P deploy-snapshot
    # Commit artifacts to the Github hosted Maven repository
    git add .
    git commit -m "Pushing artifacts for snapshot release"
    git push

The deployment of the Maven artifacts to Github is based on [this article](http://cemerick.com/2010/08/24/hosting-maven-repos-on-github/).




