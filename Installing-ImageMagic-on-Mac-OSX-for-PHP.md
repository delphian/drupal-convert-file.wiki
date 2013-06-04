`brew install ghostscript`
`brew install ImageMagic --with-ghostscript`
`pecl install imagick`
Force MAMP to use system libraries. This may be helpful if you encounter errors such as `Symbol not found: __cg_jpeg_resync_to_restart`
`vi /Applications/MAMP/Library/bin/envvars`
Make sure Apache has access to ghostscript. Only if `convert` runs fine from the command line but fails under php.
`ln -s /usr/local/bin/gs /usr/bin/gs`
