
## Install plugin and prerequisites ##

* Install eclipse ([https://eclipse.org/downloads/](https://eclipse.org/downloads/))
* Build and Install GRPC : [https://code.google.com/p/protobuf-dt/wiki/Installing](https://code.google.com/p/protobuf-dt/wiki/Installing)
* LaunchPI - Plugin use to run and debug java application on RaspberryPI : [http://tsvetan-stoyanov.github.io/launchpi/](http://tsvetan-stoyanov.github.io/launchpi/)


## Setup eclipse Code Template ##
* Setup eclipse with codes template contained in the eclipse-codetemplate directory present in the repository : **./documents/eclipse-codetemplate/**

![Setup eclipse code template](https://raw.githubusercontent.com/ericpinet/connectlife/master/documents/wiki/idesetup/1.png)


## Setup eclipse for Local debugging ##
Setup the debug configuration for local execution
For the local execution of the project

1.Enter in "**Debug Configurations...**"

![Debug configuration](https://raw.githubusercontent.com/ericpinet/connectlife/master/documents/wiki/idesetup/2.png)

2.Create "**New**" configuration on Java Application

![New configuration](https://raw.githubusercontent.com/ericpinet/connectlife/master/documents/wiki/idesetup/3.png)

3.Enter "**Coreserver**" as name and Select the main class 

![Select the main class](https://raw.githubusercontent.com/ericpinet/connectlife/master/documents/wiki/idesetup/4.png)

4.Select the "**Debug**" and "**Run**" mode to show this configuration in Eclipse debug and run menu

![debug and run](https://raw.githubusercontent.com/ericpinet/connectlife/master/documents/wiki/idesetup/5.png)


## Setup eclipse for Remote debugging ##
Setup the debug configuration for RaspberryPI debugging. The LaunchPI - Plugin use to run and debug java application on RaspberryPI : [http://tsvetan-stoyanov.github.io/launchpi/](http://tsvetan-stoyanov.github.io/launchpi/) is needed to remote debugging.

1.Enter in "**Debug Configurations...**"

![Debug configurations](https://raw.githubusercontent.com/ericpinet/connectlife/master/documents/wiki/idesetup/6.png)

2.Create "**New**" configuration on Raspberry PI

![Configuration raspberry pi](https://raw.githubusercontent.com/ericpinet/connectlife/master/documents/wiki/idesetup/7.png)

3.Enter the "Coreserver-Remote" name and the raspberry pi config. (Uncheck the **Run java as root**)

![Run as root](https://raw.githubusercontent.com/ericpinet/connectlife/master/documents/wiki/idesetup/8.png)

4.Select the main class.

![Select main class](https://raw.githubusercontent.com/ericpinet/connectlife/master/documents/wiki/idesetup/9.png)

5.Select the "**Debug**" and "**Run**" mode to show this configuration in Eclipse debug and run menu

![Eclipse debug and run](https://raw.githubusercontent.com/ericpinet/connectlife/master/documents/wiki/idesetup/10.png)


## Continous Integration ##
This project is automaticaly build with Travis CI and the code coverage is managed by Coveralls. 

* Travis : [https://travis-ci.org/ericpinet/ConnectLife](https://travis-ci.org/ericpinet/ConnectLife)
	* Compilation
    * Tests Execution
    * Javadoc (generation/publishing)
* Codecov : [https://codecov.io/github/ericpinet/ConnectLife](https://codecov.io/github/ericpinet/ConnectLife)

## Protocol Buffer ##
To change the CLApi protocol for client/server:
 
 * Change the file `clapi/proto/clapi.proto`. (See the [https://developers.google.com/protocol-buffers/](https://developers.google.com/protocol-buffers/)
 * Run the script `clapi/proto/runProtoc.sh`.
 * Refresh package `com.clapi.protocol` in Eclipse.

## Translation ##
To manage translation:

1. Run `coreserver/po/1-CreatePot.sh` to generate the `keys.pot` file. 
2. Import `keys.pot` file in POEdit or in the web site : [POEditor](https://poeditor.com/join/project/GQRWqACDD2)
3. Generate the `en_CA.po` and `en_CA.mo` for the English Canadian with POEdit or POEditor.
4. Run `coreserver/po/2-CreateBundleMessage.sh` to generate the translated class in `coreserver/src/main/resources/i18n/`
5. Run `mvn compile` to compile project and copy resources files.
