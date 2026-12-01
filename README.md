# Cart-o-de-visita-flutter-2
import 'package:material_ui/material_ui.dart';


void main() {
  runApp(
    MaterialApp(
      home: Scaffold(
        appBar: AppBar(title: Text("Meu Cartão")),
        body: Center(
          child: Column(
            mainAxisAlignment: MainAxisAlignment.center,
            children: [
              Icon(Icons.person, size: 100, color: Colors.teal),
              SizedBox(height: 16),
              Text(
                "Seu nome",
                style: TextStyle(fontSize: 28, fontWeight: FontWeight.bold),
              ),
              Text(
                "Desenvolvedor Flutter",
                style: TextStyle(fontSize: 18, color: Colors.grey),
              ),
            ],
          ),
        ),
      ),
    ),
  );
}


// Icons.email, Icons.phone
Widget linhaContato(IconData icone, String texto) {
  return Row(
    mainAxisAlignment: MainAxisAlignment.center,
    children: [
      Icon(icone, color: Colors.teal),
      SizedBox(width: 8),
      Text(texto, style: TextStyle(fontSize: 16)),
    ],
  );
}
