### Installation

* Download [cygwin](https://cygwin.com/install.html) and start the installation. Follow the on-screen instructions.

* **Note** - When asked to "Select packages to install", do select `wget` & `imagemagick` (check the following screenshots)

* Once `cygwin` is installed with `wget` & `imagemagick` packages, run `Cygwin Terminal`.

* Download the script using `wget` -
`wget -O dezoom.sh "https://raw.githubusercontent.com/lovasoa/dezoom.sh/master/dezoom.sh"`

* And make it executable -
`chmod +x dezoom.sh`

* Download your desired image, using the script as -
`./dezoom.sh template_url`

* For advanced functions of this script - [README.md](https://github.com/lovasoa/dezoom.sh/blob/master/README.md) 

* **Note** - If using proxy, run the following command in `Cygwin Terminal` before using the script (replace your proxy settings accordingly) - 
`export http_proxy=http://username:password@host:port/`


### Access downloaded image

* You can see your downloaded image at following location (relative to the location selected during installation of cygwin) -
`C:\cygwin\home\<user-name>\`


### Screenshots
* Select packages to install
![installation](./screenshot-0.PNG)

* Search `wget` package
![installation](./screenshot-1.PNG)

* Select `wget` package to install
![installation](./screenshot-2.PNG)

* Similarly search and select `imagemagick` package
![installation](./screenshot-3.PNG)


### Complete installation process -


![installation](https://cloud.githubusercontent.com/assets/586934/21274798/fb76a0e2-c3ef-11e6-8679-0598c29da32f.gif)