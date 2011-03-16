This page describes how to create a new BuilderGen release.

The following commands should create a new release.

    # Preparing the release
    mvn release:prepare
    # Performing the release
    mvn release:perform
    # Committing artifacts to the Github hosted Maven repository
    git add *
    git commit -m "Pushing artifacts for new release"
    git push

This workflow does not work yet, since the release:perform checkouts the whole git repository and cannot find a pom.xml at the root. The solution will either be to add a parent pom (which could be nice, because it would link the example versions to the project version), to have the Maven project at the root (ugly!), or to find a way to configure the maven release plugin to checkout only a part of the repository.

The deployment of the Maven artifacts to Github is based on [this article](http://cemerick.com/2010/08/24/hosting-maven-repos-on-github/).




