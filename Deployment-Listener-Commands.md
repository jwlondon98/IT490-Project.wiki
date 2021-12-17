* sudo deploy track <filename>- takes in a file path, and adds it to the list of all tracked files
* sudo deploy untrack <filename>- takes in a file path, and removes the file from tracking so it will not be added to future packages
* sudo deploy addService <filename>- takes in a file path, and adds it to the list of services that will be restarted after a packages is installed
* sudo deploy rmService <filename>- takes in a file path, and removes it from the list of services that will be restarted after a packages is installed
* sudo deploy addScript <filename>- takes in a file path, and adds it to the list of scripts that will be ran when a packages is installed
* sudo deploy rmScript <filename>- takes in a file path, and removes it from the list of scripts that will be ran when a packages is installed