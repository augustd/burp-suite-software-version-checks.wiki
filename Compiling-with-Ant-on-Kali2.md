# Compiling with Ant on Kali2
These instructions will likely work on Kali 1.x as well but they have not been tested.

1. Install ant: `apt-get install ant`
1. Clone https://github.com/augustd/burp-suite-software-version-checks
1. Clone https://github.com/augustd/burp-suite-utils
1. Copy the needed files from the burp-suite-utils repo into the burp-suite-software-version-checks repo:
    1. `cp burp-suite-utils/src/burp/*.java burp-suite-software-version-checks/src/burp/`
    1. `cp -r burp-suite-utils/src/com burp-suite-software-version-checks/src/`
1. Change into the burp-suite-software-version-checks folder and compile the extension:
    1. `cd burp-suite-software-version-checks`
    1. `ant`
1. When ant is complete the compiled jar file will be in the `dist/` folder and will be named `SoftwareVersionChecks-combined.jar`.