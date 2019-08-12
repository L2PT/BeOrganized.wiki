Per settare l'icona dell'app bisogna utilizzare un plugin chiamato "flutter_launcher_icons", quindi dentro al pubspec.yaml bisogna inserire le seguenti righe:

  `flutter_launcher_icons: "^0.7.0"`

le righe qui dotto vanno sempre inserite dentro al file .yaml e fanno riferimento ai parametri del plugin che abbiamo importato li sopra.

`flutter_icons:`
  `ios: true`
  `android: true`
  `image_path_ios: "assets/launcher/icon.png"`
  `image_path_android: "assets/launcher/icon.png"`
  `adaptive_icon_background: "assets/launcher/background.png"`
  `adaptive_icon_foreground: "assets/launcher/foreground.png"`


Link alla documentazione online:

[Settare icona in un app Flutter](https://medium.com/@psyanite/how-to-add-app-launcher-icons-in-flutter-bd92b0e0873a)