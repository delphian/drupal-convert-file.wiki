* hook_convertfile_info()
* hook_convertfile_pre_convert()
* hook_convertfile_post_convert()

### hook_convertfile_info() ###

Declare a new provider and conversion formats. Provider and associated formats will be available as options when configuring file field instances, on the inline conversion form, and on the admin convert tab. Unless a `callback` is specified, new rules must be created to perform the actual conversion.

Example implementation uses a callback for documentation only. The actual imagemagick `hook_convertfile_info()` makes use of rules and therefore does not specify a callback function.

_Example implementation:_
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
      'callback' => 'cf_imagemagick_convert',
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