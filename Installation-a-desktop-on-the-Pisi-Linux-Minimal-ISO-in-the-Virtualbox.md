# Installation a desktop on the Pisi Linux Minimal ISO installation in the Virtualbox<br />
<br />
At the first you must download the [Pisi Linux minimal ISO](http://sourceforge.net/projects/pisilinux/files/1.0/minimal/).
When the download is done, you can install the Minimal ISO in the Virtualbox.

After it was ready open in Pisi Linux a Terminal and type:<br />

`sudo pisi ur`

when the Repository has updated (the command ur is "Update Repository")<br />
can you type the next command

`sudo pisi up`<br />
(this command means upgrade)<br />
<br />
after that you must <br />

`reboot`<br />
<br />
When your Pisi Linux System has start again in the Virtualbox open a Terminal and type:<br />

`sudo pisi it -c x11.server`<br />
(this command says install complete, also the package x11.server has more than one package)<br />
<br />
give now the following command in the Terminal in<br />
<br />
`sudo pisi it xorg-video-vesa`<br />
<br />
and type further in the Terminal<br />
<br />
`sudo pisi it xorg-video-vmware`<br />
<br />
after it give you the next command in<br />
<br />
`sudo pisi it xorg-input-vmmouse`<br />
<br />
the best way is this to give in the commands step by step as next<br />
<br />
`sudo pisi it xorg-input-evdev`<br />
<br />
then the following command<br />
<br />
`sudo pisi it xorg-input-kbd`<br />
<br />
after that give in<br />
<br />
`sudo pisi it xorg-input-mouse`<br />
<br />
then the next commands<br />
<br />
`sudo pisi it xkeyboard-config`<br />
<br />
`sudo pisi it xinit`<br />
<br />
after this command you can install the Desktop of your choice which one you like (here as Example Mate)<br />
<br />
`sudo pisi it -c desktop.mate`<br />
(here found you again the -c command for install all what Mate need)<br />
<br />
after it comes the two last commands what you must give in<br />
<br />
`sudo pisi it xdm`<br />
<br />
and as last command<br />
<br />
`sudo pisi it mdm`<br />
<br />
with the last command have you installed the mdm Display Manager and now you are ready and as last do<br />
<br />
`reboot`<br />
<br />
After the reboot change at the login screen your session to Mate login and have a lot of Fun with Pisi Linux<br />