### Installation ###

This module must use a google application to access the Google Drive service. Google will then check which individual users have granted the google application access to their Google Drive. The application must first be created at google. After creation, submit the app identification and secret key below so that drupal can authenticate itself as operating on behalf of this new application. Then you will be able to connect (authorize) an individual Google Drive account to this application.

* Create an API project in the [Google APIs Console](https://code.google.com/apis/console/).
* Select the _Services_ tab in your API project, and enable the Drive API _and_ Drive SDK.
* Select the _API Access_ tab in your API project, and click _Create an OAuth 2.0 client ID_.
* In the _Branding Information_ section, provide a name for your application (e.g. "Drupal Convert File Google Drive Provider"), and click _Next_. Providing a product logo is optional.
* In the _Client ID Settings_ section, do the following:
  * Select _Web application_ for the _Application type_.
  * Click the _more options_ link next to the heading, _Your site or hostname_
  * Enter the drupal recommended value in the _Authorized Redirect URIs_ field. This must be a valid top level domain. Leave the javascript field empty.
  * Click _Create Client ID_.
* In the <b>API Access</b> page, locate the section <b>Client ID for Web applications</b> and note the _Client ID_ value.

### Problems ###

* [Large files will not convert.](https://support.google.com/drive/answer/37603)
