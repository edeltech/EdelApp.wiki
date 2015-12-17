## Jenkins CI Setup

This page will describe how to setup Jenkins to build EdelApp as well as run tests. It is assumed that Jenkins will be run in a protected environment i.e. the instance won't be accessed from outside.

The OS of choice will be OS X. However, the setup itself can be reproduced on other operating systems. The major differences will be the tools setup, however the configuration of Jenkins itself won't change except for the paths handling.

Note that in this case, the Jenkins master will also be the build machine. Depending on the project and infrastructure needs, the master should only dispatch work and not build anything.

## Hardware:

Mac Mini running OS X 10.10

The machine used doesn't need to be extremely beefy unless the project is big and takes long time to compile and/or run the tests. 

## Software:

* [Xcode](https://itunes.apple.com/en/app/xcode/id497799835?mt=12)
* [git](http://git-scm.com)
* [CMake](http://www.cmake.org/download/)
* [Qt](http://www.qt.io/download/)
* [Jenkins](https://jenkins-ci.org)
* [shenzhen](https://github.com/nomad/shenzhen)

Xcode can either be downloaded through the App Store or from the Apple developer site. 

git and cmake can also be easily installed through [MacPorts](https://www.macports.org) or [Homebrew](http://brew.sh). This guide will use MacPorts so the installation sums up to:

    sudo port install git cmake

Qt's installation is done through the Online Installer provided by The Qt Company. There's also Qt available through MacPorts however, depending on the project to build, there might be a need for a specific Qt version or a licensed Qt version which is provided by the Qt Company.

Jenkins itself offers an easy to install package. On OS X, it's a standard installer package.

## Configuration

Since EdelApp is a cmake project hosted on github containing tests, some additional plugins must be installed. The process itself is painless as described [here](https://wiki.jenkins-ci.org/display/JENKINS/Plugins).
The following set of plugins must be added:
* [Git Plugin](https://wiki.jenkins-ci.org/display/JENKINS/Git+Plugin)
* [cmakebuilder Plugin](https://wiki.jenkins-ci.org/display/JENKINS/cmakebuilder+Plugin)
* [xUnit Plugin](https://wiki.jenkins-ci.org/display/JENKINS/xUnit+Plugin)
* [Publish Over FTP](https://wiki.jenkins-ci.org/display/JENKINS/Publish+Over+FTP+Plugin)

## Jenkins Setup

### git

The setup is simple, the git executable being in a folder that can be found in the PATH environment variable, just write git in the line edit. If it was installed in an exotic place or several versions are available, the full path to the right version should be entered.

### CMake

Just the same as the git setup

### Jenkins location

Both fields here are used in e-mail notifications. The Jenkins URL is used to generate URLs that will allow people receiving e-mails to directly go to the right place and the System Admin e-mail address will be used as sender of these notifications.

### E-Mail notifications

Setup access to the smtp server to use. Can be a local server, gmail etc.

### Publish over FTP

Setup the FTP servers that can be used by the various build projects. Not providing credentials here means that each project wanting to publish files will have to provide valid credentials.

## Project setup

### Source Code Management
Since EdelApp is a public repository, there's only two things to do:

1. Select git
2. Enter the URL for the repository, e.g. https://github.com/edeltech/EdelApp.git

### Build Triggers
To simplify the setup, repository polling is used. It means that Jenkins will regularly check the state of the repository and if something has changed, trigger a new build. Note that a build can be triggered at any time even if there was no change done to the sources. That can be useful if a project has external dependencies that must be update regularly.

Webhooks are also an alternative, however it means that you must make your Jenkins server accessible from the outside which result in a more complex security setup that is outside the scope of this guide.

### CMake build
Add a build step and select CMake Build. Since the path are relative to the workspace, the source dir must be "." . To keep things clean, the build dir has been named _build_ and install dir _install_. That keeps things properly separated. To avoid problem with leftovers, "Clean Build" and "Wipeout Install Dir" are checked.

Since Qt's not installed in a location known to CMake (usually `/Users/<TheUser>/Qt` on OS X), it's necessary to tell CMake where to find it.
Click on Advanced and in the _Other CMake Arguments_ text box add

    -DCMAKE_PREFIX_PATH=/Users/<TheUser>/Qt/5.4/clang_64

### Unit tests
Add an Execute shell job step and enter the following shell script in the Command box:

*nix:

    cd build
    /opt/local/bin/ctest --no-compress-output -T Test || /usr/bin/true

Windows:

    cd build
    "C:\Program Files (x86)\cMake\bin\ctest.exe" --no-compress-output -T Test || verify > NUL

Running ctest with the option -T Test will make CTest generate an XML output file in a sub-folder Testing inside the build folder, which can be picked up by the xUnit plug-in in a post-build action afterward. The `|| /usr/bin/true` is necessary to prevent Jenkins from aborting the build prematurely (without running the xUnit plug-in) if some tests fail.

Finally the xUnit plug-in must be configured in the following way:

Add a Publish xUnit test result report post-build action and then use the plug-in's Add button to create a CTest-Version test result report. In the CTest-Version (default) Pattern enter the file pattern build/Testing/**/Test.xml

More details about the xUnit plugin setup for CTest can be found in this [stackoverflow entry](http://stackoverflow.com/a/21688776)

### E-Mail Notification
Add a post-build action and select "E-Mail Notification", there you can add a white-space separated list of email addresses from people who shall be notified when something goes wrong with the build.

### Upload installer to FTP
Add a post-build action and select "Send build artifacts over FTP", there you can add a FTP Publisher, select one of the publisher you configured in Jenkins main configuration page. If needed add the corresponding credentials (username/password).
Next step is to write the path to the files that should be uploaded. In the case of a cmake project with a build directory named "build": build/MyApp.exe
Set the remove prefix to build, this way it won't be added to the path on the FTP.
The remote directory can be either absolute or relative. If absolute, the credentials used must provide enough access privilege to write to the target directory. 

## iOS Considerations

### Signing/Certificate

This guide assume that you have installed Jenkins using the OS X prebuilt package as a user with an other username.

#### Setting up a keychain for Jenkins

1. Start Keychain Access and create a new Keychain for Jenkins (The password used can be stored using e.g. the Parameterised build option of the project)
2. Copy your **iPhone Developer** and **iPhone Distribution** certificates to the new keychain
3. Copy the iTunes Connect password (this will allow shenzhen to run without the need to explicitly pass the password) or it can also be stored as a parameter in the Parameterised build option

The following uses the default path scanned by Jenkins:

1. Copy the new keychain in /Library/Keychains
2. Call `security list-keychains -s /Library/Keychains/<name_of_keychain>.keychain`

If the default paths should not be used, the keychain handling can be moved in the project itself.

#### Handling in a project

If using the "default" keychain like described above adding

    security unlock-keychain -p "$KEYCHAIN_PWD" "/Library/Keychains/<name_of_keychain>.keychain"

before the build step is enough.

Otherwise:

    <Setup build>
    #Load keychain, and unlock it
    security list-keychain -s "/<path_to>/<name_of_keychain>.keychain"
    security unlock-keychain -p "$KEYCHAIN_PWD" "/<path_to>/<name_of_keychain>.keychain"

    <Build>

    #Reset keychain
    security list-keychain -s "<original_value>"

The KEYCHAIN_PWD environment variable can be stored through the "This build is parameterized" option of Jenkins.

**Note**
There are other options like e.g. the [Keychains and Provisioning Profiles Plugin](https://wiki.jenkins-ci.org/display/JENKINS/Keychains+and+Provisioning+Profiles+Plugin) that handles that when used e.g. in conjunction of the Xcode plugin.

### ipa build

Command line:

    /usr/bin/xcrun -sdk iphoneos PackageApplication -v "$RELEASE_BUILDDIR/$APPLICATION_NAME.app" -o "$IPA_OUTPUT_DIR/$APPLICATION_NAME.ipa" --sign "$SIGNING_IDENTITY" --embed "$PROVISONING_PROFILE”

Since Yosemite the --resource-rules parameter is deprecate and will fail the ipa build update the PackageApplication script like this:

    /Applications/Xcode.app/Contents/Developer/Platforms/iPhoneOS.platform/Developer/usr/bin
     % diff PackageApplication PackageApplicationFixed 
    155,157c155,156
    <     my @codesign_args = ("/usr/bin/codesign", "--force", "--preserve-metadata=identifier,entitlements,resource-rules",
    <                          "--sign", $opt{sign},
    <                          "--resource-rules=$destApp/ResourceRules.plist");
    ---
    >     my @codesign_args = ("/usr/bin/codesign", "--force", "--preserve-metadata=identifier,entitlements",
    >                          "--sign", $opt{sign});

## iTunes connect

To send the package to iTunes connect, the current recommended way is to use shenzhen

    ipa distribute:itunesconnect -a $APPLE_ITUNESCONNECT_USER_ID -i $APPLE_APPLICATION_ID --upload $PATH_TO/$SOFTWARE_NAME.ipa

The password will be retrieved from the keychain you setup earlier. 

The APPLE_ITUNESCONNECT_USER_ID is the Apple id used to setup iTunes Connect and the APPLE_APPLICATION_ID can be retrieved in the "About this app" dialog under "More" on the application description web page.

Add --verbose to ensure a meaning full error message is returned in case something goes wrong.

**IMPORTANT** It seems that shenzhen has currently a problem handling absolute file path so a relative path is mandatory. 

Workaround: cd in the folder containing the ipa before uploading it.

## The rest

More information can be found directly in Jenkin's [documentation](https://wiki.jenkins-ci.org/display/JENKINS/Use+Jenkins)