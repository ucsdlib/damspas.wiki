**JSON configuration:**

bower.json file is created in damspas root directory. 
To specify your dependencies under lib or vendor name to install 
them into the corresponding directories.
use [Defining a package in bower.json](http://bower.io/#defining-a-package) as reference.

**Once you are done with bower.json, you can run:**

```
rake bower:install to install packages
rake bower:update to update packages
rake bower:update:prune to update components and uninstall extraneous packages
rake bower:list to list all packages
rake bower:clean to remove all files not listed as main files (if specified)
rake bower:resolve to resolve relative asset paths in components
```

