Setting up Xdx to work with the sBitx is somewhat straightforward. Here are some tips for using Xdx with your sBitx.


## Manual:
here is a link to the manual - [https://github.com/N0NB/xdx/blob/master/MANUAL](https://github.com/N0NB/xdx/blob/master/MANUAL)


## To allow click and tune functionality:

Go to settings then preferences..
* Place a checkmark next to **Enable Hamlib**
* Copy and paste this command for the rigctl string

```console
rigctl -m2 -r localhost:4532 F %d
```

