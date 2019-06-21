
# Download & install broadinstitute/gatk on a personal computer

https://github.com/broadinstitute/gatk


## Build from source in a virtual environment

GATK recommends using a docker image, but (for now), I'm more comfortable building from source in a virtual environment, so this is what I did.

### Pre-reqs

- Java 8 v1.8
- git-lfs
- R

#### Install Java 8 v1.8

Determine which version of java you have

`java -version`

- You can use Open java or Oracle's java.
- I used Oracle's because it was the first to pop up in my google search.
- Get JDK because it is for developers

Download the "Java SE Development Kit 8u202" from [here](https://www.oracle.com/technetwork/java/javase/downloads/java-archive-javase8-2177648.html)
- I had to create an account and accept the license agreement 
- Download the appropriate DMG
  - for me this was Mac OS X x64	249.15 MB  	  "jdk-8u202-macosx-x64.dmg"
- I decided to download this into my base environment, so I double-clicked the DMG, followed the install instructions and it worked 

#### Install git-lfs

I decided to download git-lfs to my base environment

Download

`brew install git-lfs`

Update global git config

`git lfs install`

### Install gatk

#### Download gatk

Move into an appropriate directory

`cd Documents/work/lawson_lab/`

Clone the repo 

`git clone https://github.com/broadinstitute/gatk.git`

Move into the repo

`cd gatk`

It's always helpful to see what's inside a directory that you just downloaded

`ls`

```
AUTHORS			README.md		codecov.yml		gradle			resources_for_CI	src
Dockerfile		build.gradle		docs			gradlew			scripts			testsettings.gradle
LICENSE.TXT		build_docker.sh		gatk			jitpack.yml		settings.gradle
```

#### Create a virtual enviornment

`conda update conda` (y)

`conda create --name gatk` (y)

`conda activate gatk`

#### Build gatk

`./gradlew`

```
BUILD SUCCESSFUL
```

(Celebrate - YAY!)

Look to see your new `build/` directory. The `build/` directory should have `gatk-VERSION.zip` in it.

`ls`

```
AUTHORS			README.md		build_docker.sh		gatk			jitpack.yml		settings.gradle
Dockerfile		build			codecov.yml		gradle			resources_for_CI	src
LICENSE.TXT		build.gradle		docs			gradlew			scripts			testsettings.gradle
```

#### Test your install

`./gatk --help`

Get help on a particular tool, e.g.

`./gatk PrintReads --help`

Get a list of available tools

`./gatk --list`

#### Add R to the virtual environment

`conda install r`

