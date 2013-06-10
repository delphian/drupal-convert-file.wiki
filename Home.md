A Drupal 7 module to automatically or manually convert existing or newly uploaded files into different formats. Conversion is done with a plugin system; "providers" each contribute various "formats" to which a file may be converted. The core module comes with providers: Google Drive, and ImageMagick.

Please submit all questions or issues to the [Issue Queue](issues/new).

#### [Features](wiki/Features) ####

* [Inline conversion of existing files](wiki/Features#inline-conversion-of-existing-files)
* [Automatic conversion of uploaded files](wiki/Features#automatic-conversion-of-uploaded-files)
* [Custom field formatters](wiki/Features#field-formatters)
* [File conversion based on rules](wiki/Features#file-conversion-is-based-on-rules)
* [Programmatic file conversion](wiki/Features#programmatic-file-conversion)
* [File conversion done inside validators](wiki/Features#file-conversion-done-inside-validators)

#### Default Providers ####

* [Convert File](wiki/Convert-File) _.gz_
* [Google Drive](wiki/Google-Drive) _.docx .odt .pdf .txt_
* [ImageMagick](wiki/ImageMagick) _.jpg .png .pdf_

#### Requirements ####

* Rules
* Entity tokens
* Entity API

#### Installation ####

Clone the repository into the sites/all/modules/custom directory:

*  `git clone --recursive git://github.com/delphian/drupal-convert-file.git`

Download the Google PHP SDK library 
(https://code.google.com/p/google-api-php-client/) into sites/all/libraries
directory:

1. `curl "http://google-api-php-client.googlecode.com/files/google-api-php-client-0.6.2.tar.gz" -O`
2. `tar -xvf google-api-php-client-0.6.2.tar.gz`

Enable modules:

1. `drush en convertfile cf_googledrive cf_convertfile cf_imagemagick -y`

Configure providers:

* [Configure Google Drive](https://github.com/delphian/drupal-convert-file/wiki/Google-Drive)

Create a new file field on content and assign `Convert File` widget:

1. Visit /admin/structure/types/manage/page/fields
2. Add new field: `test file`, Field type: `file`, Widget: `Convert File`, Click Save.
3. Click <b>Save field settings</b> on next page.
4. Near the middle of <b>Basic Page Settings</b>:
5. Add the `pdf` format to <b>Allowed file extensions</b>.
6. At the bottom of <b>Basic Page Settings</b>:
7. select `Google Drive` from the <b>Convert using provider</b> dropdown.
8. Select `.pdf (application/pdf)` from __Convert to format__ dropdown.
9. Click __Save settings__.
