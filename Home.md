These are my notes so far:

So I've basically got it working so far as I remember it back in 1996, which is the last time I used it and I wrote [[Getting started with Tkined]]. 

Platform:
Debian 7.8 64 Bit running in an Oracle Virtualbox VM
ActiveState ActiveTcl 8.6
apt-get install libX11-dev

ln -s /opt/Activestate-8.6/lib/libtcl8.6.so /lib/libtcl8.6.so
ln -s /opt/Activestate-8.6/lib/libtk8.6.so /lib/libtk8.6.so

./configure
make
make install

cp -r /usr/local/lib/scotty* /opt/Activestate-8.6/lib
cp -r /usr/local/lib/tnm*    /opt/Activestate-8.6/lib
cp -r /usr/local/lib/tkined* /opt/Activestate-8.6/lib

added export TCLLIBPATH=/opt/Activestate-8.6/lib to .bashrc

made sure the 'scotty' could be found in the path when executed as root
