## Before Deploy
Before to deploy the application, you have to take the following steps:
* Merge current branch with the master 
* Checkout master branch
* Changing the property value's debug in **false** in the following file:

  * Route is **<-app dir->/web/assets/main.js**
  * Route is **<-app dir->/lib/utils/global_constants.dart**


## Android Deploy
In this section there will be steps to release the app in Play Store. For more info [Flutter Android Release](https://flutter.dev/docs/deployment/android)
* Run this command - **flutter build appbundle**
* The result is here - **<-app dir->/build/app/outputs/bundle/release/app.aab.**
* Upload appbundle on - **https://play.google.com/console**
## iOS Deploy
In this section there will be steps to release the app in Apple Store. For more info [Flutter Ios Release](https://flutter.dev/docs/deployment/ios)
* Run this command - **flutter build ios**
* Finally, create a build archive and upload it to App Store Connect:

   * Select **Product** > **Archive** to produce a build archive.
   * In the sidebar of the Xcode Organizer window, select your iOS app, then select the build archive you just produced.
   * Click the **Validate App** button. If any issues are reported, address them and produce another build. You can reuse the same build ID until you upload an archive.
   * After the archive has been successfully validated, click Distribute App. You can follow the status of your build in the Activities tab of your app’s details page on [App Store Connect](https://appstoreconnect.apple.com/login).
## WEB Deploy
#### Firebase
In this section there will be steps to release the app WEB in Firebase. For more info [Flutter WEB Release](https://www.solutelabs.com/blog/flutter-for-web-how-to-deploy-a-flutter-web-app)
* Run this command - **flutter build web**
* Execute the command - **firebase login**
* Execute the command - **firebase init**
* Choose Firebase **“Hosting”** for Flutter web app when asked for a feature
* Select an **existing Project**
* Choose **build/web** as a directory & configure as a single-page app
* Execute the command - **firebase deploy**
## After Deploy
After to deploy the application, you have to take the following steps:
* Tagging the version of code with Android Studio
