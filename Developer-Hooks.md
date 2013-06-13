* hook_convertfile_info()
* hook_convertfile_pre_convert()
* hook_convertfile_post_convert()

###### hook_convertfile_info() ######

Declare a new provider and conversion formats.

Example implementation:

```php
/**
 * Implements hook_convertfile_info().
 *
 * Register our provider and formats with convertfile module.
 */
function cf_imagemagick_convertfile_info() {
  return array(
    'cf_imagemagick' => array(
      'name' => 'ImageMagick',
      'types' => array(
        'png' => '.png (image/png)',
        'jpg' => '.jpg (image/jpeg)',
      ),
      'options' => 'cf_imagemagick_options',
      'exposed_options' => 'cf_imagemagick_options_exposed',
      'help' => array(
        'url' => 'https://github.com/delphian/drupal-convert-file/wiki/ImageMagick',
      ),
    ),
  );
}
```

###### hook_convertfile_pre_convert() ######

###### hook_convertfile_post_convert() ######