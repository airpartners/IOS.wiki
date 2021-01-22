# Getting Started (last updated in December 2020)
## Development
To modify and test the iOS application, you will need access to an apple computer that has xcode installed on it. From there, you can go ahead and clone this repository and modify and test the app as needed. If you don't have an apple device to test with, xcode supports testing in simulation. 

Currently, maintenance work associated with the app includes ensuring that changes to the [web application](https://github.com/airpartners/aq-web-client) appear and function as expected on the iOS app. We also implement navigation separately within the app, so we need to update the navigation bar every time we add a new page to the app (see [PR 1](https://github.com/airpartners/IOS/pull/1) for an example of how to do that.

The [iOS Native Development Documentation and Tips document](https://docs.google.com/document/d/13fsSqqg3KoGWxbPyZ-JqVu48GwJGamNN5JnBMMXxG5Q/edit?usp=sharing) contains more information about iOS app development and has links to many useful tutorials and resources.

### Team Macbook
The team has access to a MacBook for work on the iOS app. The local password to the MacBook is available in the team's google keep account. This device should have xcode, simulation, and the developer portal set up, but you may need to log back in to iTunes connect (the credentials are in Google Keep, and then you'll need to get two-factor authentication from Scott). 

Note that the power cable can be a little finnicky when trying to get the laptop to charge.

## Deploying to Testflight
The [iOS Native Development Documentation and Tips document](https://docs.google.com/document/d/13fsSqqg3KoGWxbPyZ-JqVu48GwJGamNN5JnBMMXxG5Q/edit?usp=sharing) has a section with information about tutorials and resources that are useful for deploying to testflight. 

In general, this [tutorial](https://www.raywenderlich.com/119-how-to-submit-an-app-to-apple-from-no-account-to-app-store-part-2) covers all of the steps necessary to deploy to Testflight. Note that the minimum iOS version the app currently supports is version 13 because of dependencies associated with some of the UI features - these should hopefully be modifiable if we need to support earlier versions of iOS. There are certificates available in the team google drive if your computer does not have them already, or you can create them manually on the device (this might be easier for new devices). You will also need to manually add the icons to the application before pushing it to Testflight - the [icon files are available in the google drive](https://drive.google.com/drive/folders/1xNUqrQFroG6l8VnmEQEJawzmNfCmfXng?usp=sharing). Be sure to increment the version number so that it is higher than any other version number currently present and document the new version number [on this page](https://github.com/airpartners/IOS/wiki/Versions). When prompted, note that we don't have any encrypted user data. After uploading and verifying the app with Testflight, you can go ahead and publish the update so testers can try out your changes. 