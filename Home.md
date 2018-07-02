## Solution for key lock error occurs when we try to install something.

`sudo rm /var/lib/apt/lists/lock `

`sudo rm /var/cache/apt/archives/lock `

`sudo rm /var/lib/dpkg/lock`

`sudo dpkg --configure -a`
