* [Developing with Hooks](Developer-Hooks)
  * [hook_convertfile_info()](Developer-Hooks#hook_convertfile_info)
  * [hook_convertfile_info_alter()](Developer-Hooks#hook_convertfile_info_alter)
  * [hook_convertfile_pre_convert()](Developer-Hooks#hook_convertfile_pre_convert)
  * [hook_convertfile_post_convert()](Developer-Hooks#hook_convertfile_post_convert)
* [Developing with Rules](Developer-Rules)
  * [Events](Developer-Rules#events)
  * [Conditions](Developer-Rules#conditions)
  * [Actions](Developer-Rules#actions)
  * [Chaining Actions](Developer-Rules#chaining-actions)

### Form API Element ###

Convert file can be initiated while using the Form API by specifying the
custom element type `convertfile_file`

```php
$form['test_conversion'] = array(
  '#type' => 'convertfile_file',
  '#title' => 'Test file conversion',
  '#convertfile_provider' => 'cf_googledrive',
  '#convertfile_format' => 'pdf',
  '#description' => 'Test out the Form API element type convertfile_file by ' . 
    'specifying the googledrive provider and pdf format',
);
```