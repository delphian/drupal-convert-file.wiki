### Installation ###

###### Download Google PHP SDK ######

Download the [Google PHP SDK] (https://code.google.com/p/google-api-php-client/) library into sites/all/libraries directory:

1. `curl "http://google-api-php-client.googlecode.com/files/google-api-php-client-0.6.2.tar.gz" -O`
2. `tar -xvf google-api-php-client-0.6.2.tar.gz`

###### Create google application required by `Google Drive` provider ######

This provider module must use a google application to access the Google Drive service. Google will then check which individual users have granted the google application access to their Google Drive. The application must first be created at google. After creation, submit the app identification and secret key below so that drupal can authenticate itself as operating on behalf of this new application. Then you will be able to connect (authorize) an individual Google Drive account to this application.

* Create an API project in the [Google APIs Console](https://code.google.com/apis/console/).
* Select the __Services__ tab in your API project, and enable the Drive API __and__ Drive SDK.
![api](https://www.diigo.com/item/p/pqdbbaazbpqsescaqzbaordqad/c66b61fc29029a689bfc1aea4d5e02e5)
* Select the __API Access__ tab in your API project, and click __Create an OAuth 2.0 client ID__.
* In the __Branding Information__ section, provide a name for your application (e.g. "Drupal Convert File Google Drive Provider"), and click __Next__. Providing a product logo is optional.
* In the _Client ID Settings_ section, do the following:
  * Select __Web application__ for the __Application type__.
  * Click the __more options__ link next to the heading, __Your site or hostname__
  * Enter the drupal recommended value in the __Authorized Redirect URIs__ field. This must be a valid top level domain. Leave the javascript field empty.
  * Click __Create Client ID__.
* In the __API Access__ page, locate the section __Client ID for Web applications__ and note the __Client ID__ and __Client secret__ values.
![api](https://www.diigo.com/item/p/pqdbbaazbpqsoabbczbaordqob/7fb9080e753dea06e5f43a204706886c)

###### Update drupal settings ######

Navigate to the Google Drive provider settings page on drupal at /admin/config/convertfile/settings/provider/googledrive

* Enter the Client ID and Client Secret in their respective fields.
* Click __Update__.
  ![api](https://www.diigo.com/item/p/pqdbbaazbpqsoacdqzbaordqod/c484726285602f8305a66314d305d1d6)

###### Grant access of a personal Google Drive account to the new application ######

* Click __Connect Google Drive__ button.
* If a __Select an account__ page appears then select which account to 
grant access to, or sign in to a google account with an email address.
* Click __Allow access__ button.

The Google Drive settings page should now display a green __Connected__ text.

### Problems ###

* [Large files will not convert.](https://support.google.com/drive/answer/37603)