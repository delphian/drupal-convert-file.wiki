The Drupal Convert File administrative interface contains five tabs:

* Settings
* Rules
* Convert
* Logs
* Providers

### Settings ###

![Drupal Convert File admin settings](https://www.diigo.com/item/p/pqdbbaazbprapaaoezbaosdobe/8b18cfb646f9e024bbf17ba2dbf54091)

###### Help text ######

* Module File will try to offer helpful tips and navigable links at the top of various pages. These can be turned off by disabling this checkbox.

###### Private download ######

* Drupal normally determines the access permissions of a file based on the content it is associated with. When backup files are made they are not attached to any content, this will present a problem when the backup file is located in a private file system. Because no content is associated with the file Drupal will be unable to determine which user's have access to the backup file, and access will be denied to all. This behavior can be altered by checking the `Private download` checkbox. When this is checked Convert File module will inform Drupal if the current user has access to the backup or not. Access is granted if the current user's id matches the user id associated with the file, if the user is the admin user, or if the user has been granted the `download private backup files` permission.

###### Inline convert ######

* Any managed file element, regardless of its field instance configuration, can have small convert selection drop downs and button directly underneath. This inline form is made to facilitate the conversion of existing files on an individual basis. The inline form will only be available if this option is checked. Additionally, a user must have the `convertfile use inline conversion` permission to see the form.

###### Inline revert ######

* This feature is not yet implemented.

###### Convert to backup ######

* The default operation is to __replace__ the existing current file with a converted version. All content that point to this file continue to point at the same file identifier. The file itself is changed on disk and its new properties updated in the database. Before the file is changed on disk, a managed copy is made. This copy is an exact duplicate of the original before conversion and saved with a different file identifier in the database. The connection between the newly converted original file identifier and the newly created backup file identifier is maintained with a conversion entry in a the `conversion_backup` table. The default option can be made to perform the conversion on the backup file made, rather than the original if the _Convert to backup_ is checked. When this option is checked drupal would seem to handle and display files just as normal. Only special field formatters or programmatic functions will allow access to the backup file that is now in a new format from the original.

### Rules ###

![Drupal Convert File admin rules](https://www.diigo.com/item/p/pqdbbaazbprapadadzbaosdoca/44589b7f8c952907a200f638b67c9796)

### Convert ###

![Drupal Convert File admin convert](https://www.diigo.com/item/p/pqdbbaazbprapaeddzbaosdocr/2f5ef8b9604721f6b734df549e81bb75)

### Logs ###

![Drupal Convert File admin logs](https://www.diigo.com/item/p/pqdbbaazbprapapqczbaosdodq/dc3d2f1b34c08a3fcab6d4fadf3ab934)

### Providers ###

![Drupal Convert File admin providers](https://www.diigo.com/item/p/pqdbbaazbprapaqobzbaosdoea/821d5dcf6d5311788a58935153605db0)