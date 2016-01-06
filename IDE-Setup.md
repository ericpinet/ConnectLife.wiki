## IDE Setup

### Install plugin and prerequisites ###

* Install eclipse ([https://eclipse.org/downloads/](https://eclipse.org/downloads/))
* Build and Install GRPC : [https://code.google.com/p/protobuf-dt/wiki/Installing](https://code.google.com/p/protobuf-dt/wiki/Installing)
* Intall this Acceleo Plugin. [https://eclipse.org/acceleo/](https://eclipse.org/acceleo/)
* LaunchPI - Plugin use to run and debug java application on RaspberryPI : [http://tsvetan-stoyanov.github.io/launchpi/](http://tsvetan-stoyanov.github.io/launchpi/)

### Setup eclipse Code Template ###
* Setup eclipse with codes template contained in the eclipse-codetemplate directory present in the repository.

![Setup eclipse code template](https://raw.githubusercontent.com/ericpinet/connectlife/develop/wiki-documents/idesetup/1.png)

---------------------------------------
### Setup eclipse for Local debugging ###
Setup the debug configuration for local execution
For the local execution of the project

1.Enter in "**Debug Configurations...**"

![Debug configuration](https://raw.githubusercontent.com/ericpinet/connectlife/develop/wiki-documents/idesetup/2.png)

2.Create "**New**" configuration on Java Application

![New configuration](https://raw.githubusercontent.com/ericpinet/connectlife/develop/wiki-documents/idesetup/3.png)

3.Enter "**Coreserver**" as name and Select the main class 

![Select the main class](https://raw.githubusercontent.com/ericpinet/connectlife/develop/wiki-documents/idesetup/4.png)

4.Select the "**Debug**" and "**Run**" mode to show this configuration in Eclipse debug and run menu

![debug and run](https://raw.githubusercontent.com/ericpinet/connectlife/develop/wiki-documents/idesetup/5.png)


---------------------------------------
### Setup eclipse for Remote debugging ###
Setup the debug configuration for RaspberryPI debugging. The LaunchPI - Plugin use to run and debug java application on RaspberryPI : [http://tsvetan-stoyanov.github.io/launchpi/](http://tsvetan-stoyanov.github.io/launchpi/) is needed to remote debugging.

1.Enter in "**Debug Configurations...**"

![Debug configurations](https://raw.githubusercontent.com/ericpinet/connectlife/develop/wiki-documents/idesetup/6.png)

2.Create "**New**" configuration on Raspberry PI

![Configuration raspberry pi](https://raw.githubusercontent.com/ericpinet/connectlife/develop/wiki-documents/idesetup/7.png)

3.Enter the "Coreserver-Remote" name and the raspberry pi config. (Uncheck the **Run java as root**)

![Run as root](https://raw.githubusercontent.com/ericpinet/connectlife/develop/wiki-documents/idesetup/8.png)

4.Select the main class.

![Select main class](https://raw.githubusercontent.com/ericpinet/connectlife/develop/wiki-documents/idesetup/9.png)

5.Select the "**Debug**" and "**Run**" mode to show this configuration in Eclipse debug and run menu

![Eclipse debug and run](https://raw.githubusercontent.com/ericpinet/connectlife/develop/wiki-documents/idesetup/10.png)