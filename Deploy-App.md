## Before Deploy
Before to deploy the application, you have to take the following steps:
* Merge current branch with the master 
* Checkout master branch
* Changing the property value's debug in **false** in the following file:

  * Route is **<-app dir->/web/assets/main.js**
  * Route is **<-app dir->/lib/utils/global_constants.dart**


## Android Deploy
In this section there will be steps to release the app in Play Store. For more info [Flutter Android Release](https://flutter.dev/docs/deployment/android)
* Run this comand - **flutter build appbundle**
* The result is here - **<-app dir->/build/app/outputs/bundle/release/app.aab.**
## iOS Deploy
## WEB Deploy
## After Deploy
After to deploy the application, you have to take the following steps:
* Tagging the version of code with Android Studio
