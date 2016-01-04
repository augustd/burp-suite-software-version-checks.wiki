## Release Notes

Updates to match rules are [here](https://github.com/augustd/burp-suite-software-version-checks/commits/master/src/burp/match-rules.tab). 

### January 4, 2015
* Extension now auto-saves the URL for loading match rules
* Added a button to reload the default match rules

### October 1, 2015
* Match rules are loaded from a remote tab delimited file at extension startup. This allows updating match rules without having to update the BApp
* Users can also load their own match rules from a local file
* Match rules can be added, edited or removed using the BApp GUI
* Overall issue confidence and severity are now computed from match rules instead of hard coded