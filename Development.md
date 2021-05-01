# Development
To modify and test the iOS application, you will need access to an apple computer that has xcode installed on it. From there, you can go ahead and clone this repository and modify and test the app as needed. If you don't have an apple device to test with, xcode supports testing in simulation. 

Currently, maintenance work associated with the app includes ensuring that changes to the [web application](https://github.com/airpartners/aq-web-client) appear and function as expected on the iOS app. We also implement navigation separately within the app, so we need to update the navigation bar every time we add a new page to the app (see [PR 1](https://github.com/airpartners/IOS/pull/1) for an example of how to do that.

The [iOS Native Development Documentation and Tips document](https://docs.google.com/document/d/13fsSqqg3KoGWxbPyZ-JqVu48GwJGamNN5JnBMMXxG5Q/edit?usp=sharing) contains more information about iOS app development and has links to many useful tutorials and resources.

## Team Macbook
The team has access to a MacBook for work on the iOS app. The local password to the MacBook is available in the team's google keep account. This device should have xcode, simulation, and the developer portal set up (with all of the certificates and everything), but you may need to log back in to iTunes connect (the credentials are in Google Keep, and then you'll need to get two-factor authentication from Scott). 

Note that the power cable can be a little finnicky when trying to get the laptop to charge, and it can be a little slow to start up.

## Testing the App with a Local Page
To test using a local build of the app (instead of the [official and live AQ Web Client](https://airpartners-ade.web.app/)), modify the [line specifying the web page to pull from](https://github.com/airpartners/IOS/blob/1d2784f90fc74e610f571c2a0cc58f9014c5fa9f/EBAirQuality/ViewController.swift#L75) to the local version's URL. You may need to specify the port number or otherwise modify your local setup if you have any issues with the simulator accessing localhost, but it should generally work as expected.

## Adding Links to the Navbar
A very common iOS task requires adding links to new pages and removing stale pages from the navigation bar. Adding and removing links to named pages of the web app requires modifying two sections of the ViewController page. See this [PR](https://github.com/airpartners/IOS/pull/12) for an example.