### Installation ###

This provider module must use a google application to access the Google Drive service. Google will then check which individual users have granted the google application access to their Google Drive. The application must first be created at google. After creation, submit the app identification and secret key below so that drupal can authenticate itself as operating on behalf of this new application. Then you will be able to connect (authorize) an individual Google Drive account to this application.

* Create an API project in the [Google APIs Console](https://code.google.com/apis/console/).
* Select the __Services__ tab in your API project, and enable the Drive API __and__ Drive SDK.
* Select the __API Access__ tab in your API project, and click __Create an OAuth 2.0 client ID__.
* In the __Branding Information__ section, provide a name for your application (e.g. "Drupal Convert File Google Drive Provider"), and click __Next__. Providing a product logo is optional.
* In the _Client ID Settings_ section, do the following:
  * Select __Web application__ for the __Application type__.
  * Click the __more options__ link next to the heading, __Your site or hostname__
  * Enter the drupal recommended value in the __Authorized Redirect URIs__ field. This must be a valid top level domain. Leave the javascript field empty.
  * Click __Create Client ID__.
* In the _API Access__ page, locate the section __Client ID for Web applications__ and note the __Client ID__ value.

### Problems ###

* [Large files will not convert.](https://support.google.com/drive/answer/37603)
