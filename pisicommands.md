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

