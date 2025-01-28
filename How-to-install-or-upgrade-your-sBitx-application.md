This procedure identifies the reinstallation and upgrade process to use the optimized, 64 bit, sBitx application on your transceiver. You must have the 64 bit sBitx Raspberry Pi image installed on your system first.


### What's required?
* USB mouse
* Valid internet connection
* sBitx





### To upgrade your sBitx application with new features:



* Open the web browser on your sBitx to this wiki page.
* Open terminal and copy/paste this line below.

```console
cd $HOME && cd sbitx && ./update
```




### To reinstall on your existing 64 bit system:



* Open the web browser on your sBitx to this wiki page.
* Open terminal and copy/paste this line below. Please note that the first startup of sBitx will take 60 seconds to generate the wisdom files!!

```console
cd $HOME && rm -rf sbitx && cd $HOME && git clone https://github.com/drexjj/sbitx.git && cd sbitx && ./update
```