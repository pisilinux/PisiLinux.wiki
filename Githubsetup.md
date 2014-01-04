* Install openshh: ``sudo pisi it openssh``

* Install git: ``sudo pisi it git``

* Create a github ssh-keygen: ``ssh-keygen -t rsa -C "youremailadress“``

* Open the file ~/.ssh/id_rsa.pub and add the text in this file into the ssh key of your github account.

* Create a local global user name: ``git config --global user.name "yourgithubnickname"``

* Create a local global user.email: ``git config --global user.email "yourgithubemailadress"``

* Make a map for you github sources in your home, as example 'github' and go to this new map.

* Then clone the pisilinux github: ``git clone git@github.com:pisilinux/PisiLinux.git``

* After that clone the playground folder: ``git clone git@github.com:pisilinux/playground.git``

* All the pisilinux buildfile sources are now local, so happy coding.