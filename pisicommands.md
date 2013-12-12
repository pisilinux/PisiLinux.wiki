## An overview of pisi usage on the command line

### Adding repository
``pisi add-repo repo-address http://repo.address.com/repo/directory/pisi-index.xml``
<br><br>
local adress: /home/example/pisi/repo/pisi-index.xml<br>
web adress: http://example.com/pisi/repo/pisi-index.xml
<br><br>
_Note: Default name for repository index file is pisi-index.xml, but compressing it as pisi-index.xml.bz2 can_
_also be used in order to prevent high bandwidth usage._

### Removing Repositories
remove-repo command with repo-name parameter is used in order to remove repositories.<br>
``pisi remove-repo repo-name`` 

### Listing Repositories
list-repo command is used in order to list which repositories are available.<br>
``pisi list-repo`` or ``pisi lr``

### Updating Repositories
update-repo command is used in order to update all available repositories.<br>
``pisi update-repo`` or ``pisi ur``<br><br>
One or more repo-name parameters can be used in order to update proper repositories.<br>
``pisi update-repo repo-name`` or ``pisi ur repo-name``

###Listing Components
list-components command is used in order to list all components in available repositories.<br>
``pisi list-components``<br><br>
One or more repo-name parameters can be used in order to list components in proper repositories.<br>
``pisi list-components repo-name``



