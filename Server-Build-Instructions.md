[[images/gp-banner.jpg]]

The GitPitch server is a [Play Framework 2.5.x](https://playframework.com/) Web application open-sourced under an MIT License.

### Prerequisites

Play requires Java 1.8. To check that you have the latest JDK, please run:

```
java -version
```

### Build and launch server from the source

First create a copy of the GitPitch repo by cloning it to your local drive:

```
git clone https://github.com/gitpitch/gitpitch.git
```

To build the GitPitch server we recommend using the [sbt build tool](http://www.scala-sbt.org/), the default Scala and Java build tool for Play Framework applications. If you do not have `sbt` installed on your local system, please go ahead and [install it now](http://www.scala-sbt.org/).

By default, the `sbt` build tool will look for a build configuration file called `build.sbt` in the root directory of the project. This file is provided within the GitPitch repo.

Make sure you have changed directory into the GitPitch repository that you just created when you cloned the repo. Then to build and launch the GitPitch server in `development mode` do the following:

```
sbt run
``` 

If this is the first time you have built the GitPitch server this could take a few minutes as all of the build must resolve and download all of dependencies. Once the build has completed and the server has been launched you can test it by attempting to open the [GitPitch Kitchen Sink](https://gitpitch.com/gitpitch/kitchen-sink) slideshow presentation in your browser as follows:

```
http://localhost:9000/gitpitch/kitchen-sink
```

To build a distribution bundle for the GitPitch server in a `production environment` do the following:

```
sbt dist
```

A self-contained release bundle for the GitPitch server can then be found here:

```
target/universal/server-{release}.zip
```

Additional details regarding Play application deployment for production environments can be found [here](https://playframework.com/documentation/2.5.x/Production).

