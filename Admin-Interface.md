The Drupal Convert File administrative interface contains five tabs:

* Settings
* Rules
* Convert
* Logs
* Providers

### Settings ###

![Drupal Convert File admin settings](https://www.diigo.com/item/p/pqdbbaazbprapaaoezbaosdobe/8b18cfb646f9e024bbf17ba2dbf54091)

* Private download of backup files. Drupal normally determines the access permissions of a file based on the content it is associated with. When backup files are made they are not attached to any content, this will present a problem when the backup file is located in a private file system. Because no content is associated with the file Drupal will be unable to determine which user's have access to the backup file, and access will be denied to all. This behavior can be altered by checking the `Private download` checkbox. When this is checked Convert File module will inform Drupal if the current user has access to the backup or not. Access is granted if the current user's id matches the user id associated with the file, if the user is the admin user, or if the user has been granted the `download private backup files` permission.

### Rules ###

![Drupal Convert File admin rules](https://www.diigo.com/item/p/pqdbbaazbprapadadzbaosdoca/44589b7f8c952907a200f638b67c9796)

### Convert ###

![Drupal Convert File admin convert](https://www.diigo.com/item/p/pqdbbaazbprapaeddzbaosdocr/2f5ef8b9604721f6b734df549e81bb75)

### Logs ###

![Drupal Convert File admin logs](https://www.diigo.com/item/p/pqdbbaazbprapapqczbaosdodq/dc3d2f1b34c08a3fcab6d4fadf3ab934)

### Providers ###

![Drupal Convert File admin providers](https://www.diigo.com/item/p/pqdbbaazbprapaqobzbaosdoea/821d5dcf6d5311788a58935153605db0)