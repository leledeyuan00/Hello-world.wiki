添加源

`sudo add-apt-repository ppa:rabbitvcs/ppa`

更新源

`sudo apt-get update`

安装rabbitvcs

`sudo apt-get install rabbitvcs-*`

安装依赖项

`sudo apt-get install python-nautilus python-configobj python-gtk2 python-glade2 python-svn python-dbus python-dulwich subversion meld python3-tk`

将 etc/apt/resource.list 更改为下面中的内容

https://paste.ubuntu.com/16140883/

sudo apt update

`git clone https://github.com/rabbitvcs/rabbitvcs.git`

`cd ~/rabbitvcs`

安装

`sudo python setup.py install --install-layout=deb`

`nautilus -q  `

重启

`sudo reboot`

如果出现"Meld requires pygobject vision 3.30 or higher"

`sudo pip install --upgrade PyGObject`