1. Download X.tar.bz2 of the software, rename it to X.orig.tar.bz2
2. Uncompress. cd X
3. debuild -jX -S
4. This will generate a .dsc package located in X/..
5. dput ppa:dartsim/ppa <source.changes>

External links:
[Tutorial](https://wiki.debian.org/IntroDebianPackaging)