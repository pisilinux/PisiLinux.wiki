## An overview of Pisi on the command line

### Adding repository
``pisi add-repo repo-address http://repo.address.com/repo/directory/pisi-index.xml``
<br><br>
local adress: /home/example/pisi/repo/pisi-index.xml<br>
web adress: http://example.com/pisi/repo/pisi-index.xml
<br><br>
_Note: Default name for repository index file is pisi-index.xml, but compressing it as pisi-index.xml.bz2 can_
_also be used in order to prevent high bandwidth usage._

### Removing Repositories
Remove-repo command with repo-name parameter is used in order to remove repositories.<br>
``pisi remove-repo repo-name`` 

### Listing Repositories
list-repo command is used in order to list which repositories are available.<br>
``pisi list-repo`` or ``pisi lr``

### Updating Repositories
Update-repo command is used in order to update all available repositories.<br>
``pisi update-repo`` or ``pisi ur``<br><br>
One or more repo-name parameters can be used in order to update proper repositories.<br>
``pisi update-repo repo-name`` or ``pisi ur repo-name``

###Listing Components
List-components command is used in order to list all components in available repositories.<br>
``pisi list-components``<br><br>
One or more repo-name parameters can be used in order to list components in proper repositories.<br>
``pisi list-components repo-name``

###Creating Repository Index
Index command in the repo directory is used in order to create the repository index (pisi-index.xml).<br>
``pisi index``

###Installing Packages
Install command with package-name parameter is used in order to install packages. Multiple packages can be
installed by separating the package names by a space.<br>
``pisi install package-name`` or ``pisi it package-name``<br>
``pisi install package-name1 package-name2`` or ``pisi it package-name1 package-name2``<br>
<br>
Installing just one package without installing all the upgradable packages available<br>
``pisi install package-name –ignore-safety`` or ``pisi it package-name –ignore-safety``

###Removing packages
Remove command with package-name parameter is used in order to remove packages. Multiple packages can
be removed by separating the package names by a space.<br>
``pisi remove package-name`` or ``pisi rm package-name``<br>
``pisi remove package-name1 package-name2`` or ``pisi rm package-name1 package-name2``

###Upgrading Packages
upgrade command with package-name parameter is used in order to upgraded packages. Multiple packages
can be upgraded by separating the package names by a space.<br>
``pisi upgrade package-name``<br>
``pisi upgrade package-name1 package-name2``<br>

All available packages can be upgraded by using upgrade command without any parameters.<br>
``pisi upgrade``<br>

Updating just one package without updating the others<br>
``pisi upgrade package-name –ignore-safety``

###Excluding Packages from upgrade
To update all the updatable packages except firefox:<br>
``pisi upgrade -x firefox``<br>

Similarly, if you don't want to update the packages that are part of the desktop.kde system component, do:<br>
``pisi upgrade -x desktop.kde``<br>

###Getting Package Information
Info command with package-name parameter is used in order to get information about a package. Getting
information for multiple packages can be achieved by separating the packages names by a space.<br>
``pisi info package-name``<br>
``pisi info package-name1 package-name2``

###Building Packages from Source
Build command with package-address parameter is used in order to build packages from source.<br>
``pisi build /home/example/pisi/repo/package/pspec.xml``

###Building Packages from Source Repository
Emerge command with package-name parameter is used in order to build a package and all dependencies from the source repository.<br>
``pisi emerge package-name``

###Listing Packages
List-available command with repo-name parameter is used in order to list all packages in the proper repository<br>
``pisi list-available repo-name``<br>

List-available command is used in order to list all packages in the all repositories.<br>
``pisi list-available``

###Listing Upgrades
List-upgrades command is used in order to list upgrades in all repositories.<br>
``pisi list-upgrades``

###Listing Upgrades from repo
List-upgrades command with repo-name parameter is used in order to list upgrades in a proper repository.<br>
``pisi list-upgrades repo-name``

###Listing Installed Packages
List-installed command is used in order to list installed packages.<br>
``pisi list-installed``<br>

List-installed command with repo-name parameter is used in order to list installed packages from a proper repository<br>
``pisi list-installed repo-name``

###Listing Pending Packages
List-pending command is used for listing pending package operations.<br>
``pisi list-pending``

###Configuring Pending Packages
Configure-pending command is be used in order to configure packages which are not already configured by COMAR<br>
``pisi configure-pending``

###Searching Packages
``pisi search search-key1 search-key2``

###Checking Packages
Check command with package-name parameter is used for checking if the package is installed correctly.<br>
``pisi check package-name``

###Rebuilding PiSi Database
Rebuild-db command is used in order to rebuild pisi package database.<br>
``pisi rebuild-db``

###Deleting Files in Cache
Delete-cache command is used in order to delete files( packages, source codes etc.) stored in cache.<br>
``pisi delete-cache``

###Searching Files
Search-file command with file-name parameter is used in order to find which package does a file belong to.<br>
``pisi search-file /path/file``

###Getting Package Relations
Graph command with package-name parameter is used for getting package relations via graphviz.<br>
``pisi graph package-name``

###Removing Locks
Clean command is used in order to delete outdated locks.<br>
``pisi clean``

###Displaying history
history command displays the history of installations/deinstallations/updates of packages.<br>
``pisi history``

###Getting Help
Help command is used in order to get help about pisi.<br>
``pisi help``<br>

Help command with command-name parameter can be used for getting help about a specific command.<br>
``pisi help command-name``
