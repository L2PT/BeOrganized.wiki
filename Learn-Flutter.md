* [Documentazione ufficiale](https://flutter.dev/docs)
* [Progetto di todo list con tutti i pattern](https://fluttersamples.com/)
* [Implementazioni navigator](https://medium.com/@larsenthomasj/from-flutter-to-flight-3-navigation-8d567d2cb011)
* [5 Progetti di sample per MVP-Navigation](https://github.com/NikitaKozlov/MVP-Navigation)
* [Online builder (non è un gran chè)](https://flutterappbuilder.club/flutter/index.html)

[Spiegazione Navigator](https://www.freecodecamp.org/news/how-to-handle-navigation-in-your-flutter-apps-ceaf2f411dcd/):

Serve per _navigare_ tra le pagine. E' uno stack (LIFO) di viste. Fai push per passare da una vista ad un'altra, fai pop per tornare indietro.

Il push può essere diretto indicando la classe

`Navigator.push(context, new MaterialPageRoute(builder: (BuildContext context) => new EventView(event: ev) ));`

 o per nome indicando la route /route che viene risolta nel main

`Navigator.of(context).pushNamed(global.Constants.EventViewRoute,(Route<dynamic> route) => true);`


