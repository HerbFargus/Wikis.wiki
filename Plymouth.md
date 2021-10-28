view in X:

dependencies:

```
sudo apt-get install gettext
sudo apt-get install autopoint
sudo apt-get install libcairo2-dev
sudo apt-get install libpango1.0-dev
sudo apt-get install build-essential libgtk-3-dev
sudo apt-get install xsltproc
```

```
git clone git://anongit.freedesktop.org/plymouth
> cd plymouth
> ./autogen.sh --prefix=/usr/ --with-system-root-install
> make
> make install
```

or maybe just sudo apt-get install plymouth-x11