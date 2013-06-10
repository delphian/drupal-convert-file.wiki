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