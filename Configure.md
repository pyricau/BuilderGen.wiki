This page describes how to configure a java project to use BuilderGen.

Not much documentation yet, please have a look at the [working example](tree/master/buildergenexample). 

The current **stable** release is **0.2**, and the current **snapshot** release is **1.0-SNAPSHOT**.

You will need one of the following repositories in your Maven project:

	<repositories>
		<repository>
			<id>buildergen-releases</id>
			<url>https://github.com/pyricau/BuilderGen/raw/master/releases</url>
		</repository>
		<repository>
			<id>buildergen-snapshots</id>
			<url>https://github.com/pyricau/BuilderGen/raw/master/snapshots</url>
		</repository>
	</repositories>

As well as the following dependencies (replace X.X.X with the version you want to use) :
	<dependency>
		<groupId>info.piwai.buildergen</groupId>
		<artifactId>buildergen</artifactId>
		<version>X.X.X</version>
		<scope>compile</scope>
	</dependency>
	<dependency>
		<groupId>info.piwai.buildergen</groupId>
		<artifactId>buildergen-api</artifactId>
		<version>X.X.X</version>
	</dependency>

Once your project is configured, learn how to [use BuilderGen](Usage).