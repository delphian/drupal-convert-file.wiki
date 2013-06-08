### Installation ###

* [Mac OSX with PHP and MAMP](Installing-ImageMagick-on-Mac-OSX-for-PHP-and-MAMP)

### Problems ###

###### Only the first page of a pdf is converted ######

See http://www.imagemagick.org/discourse-server/viewtopic.php?f=3&t=18001

1. `find / -name "delegates.xml" 2>/dev/null`
2. `vi delegates.xml`
3. Replace pngalpha with pnmraw
