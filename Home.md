## Features ##

#### Inline conversion of existing files ####

Existing managed files can be converted while editing the containing node.

![Drupal convert file inline conversion form](https://www.diigo.com/item/p/pqdbbaazbpqodcaqazbaoeprrb/0f3b0d3174ece12fa472ebbc49409c2f)

#### Automatic conversion of uploaded files ####

Manage fields page of a content type. Showing a new file field using the Convert File widget:

![Manage fields configuration](https://www.diigo.com/item/p/pqdbbaazbpqodccopzbaoepsao/b650c4b14ed67c2ab231e89a1ebfffa0)

Convert File widget exposes two new configuration elements to the field settings:

![Convert File widget field settings](https://www.diigo.com/item/p/pqdbbaazbpqodcesczbaoepsdd/c82d0496edf85c8107661e84dc9f5811)

#### Field formatters ####

Display the current converted file, as well as all backups of previous versions.

Configuration:

![Field formatter configuration](https://www.diigo.com/item/p/pqdbbaazbpqodbepqzbaoeprce/09ccfa83e251458156b4549bfe006d57)

Display (this file was uploaded as .txt, auto converted to .odt, then later via inline conversion form to .pdf):

![Field formatter display](https://www.diigo.com/item/p/pqdbbaazbpqodbcsazbaoeprbb/6204c303d42fb1651508b3de6b129693)

#### All file conversion is based on rules ####

While editing the reaction rule "CF Google Drive convert to PDF"

![File conversion is based on rules](https://www.diigo.com/item/p/pqdbbaazbpqodecaezbaoeqacc/b76537c4a24da398d7ccb6af4524a488)

Code may also provide file conversion by calling the following function `convertfile_convert_file()`, though rules still provide the ultimate functionality.

```php
/**
 * Programmatic wrapper for convertfile_validate_conversion().
 *
 * Call this function directly to perform a programmatically based conversion.
 *
 * @param int|stdClass $file
 *   The FID or file object to convert. This object may be modified.
 * @param string $provider
 *   The machine name of the provider.
 * @param string $format
 *   The machine name of the format to convert to.
 *
 * @return bool
 *   TRUE on successful conversion, FALSE otherwise. See watchdog for error
 *   details.
 */
function convertfile_convert_file($file, $provider, $format, $extensions = NULL) {
  $report = FALSE;

  $file = (is_object($file)) ? $file : file_load($file);
  if ($file) {
    $instance = array(
      'widget' => array(
        'settings' => array(
          'convertfile_provider' => $provider,
          'convertfile_format' => $format,
          'convertfile_extensions' => $extensions,
        ),
      ),
    );
    $result = convertfile_validate_conversion($file, $instance);
    if (is_array($result) && empty($result)) {
      $report = TRUE;
    }
  }

  return $report;
}
```

#### All file conversion done inside validators ####

Any failed conversion happening during an upload will fail the entire upload via validation form errors.
