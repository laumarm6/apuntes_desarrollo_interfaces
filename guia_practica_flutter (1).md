# Guía Práctica: Añadir Funcionalidades a Flutter App Chat

Esta guía te enseña paso a paso cómo añadir:
1. Un nuevo botón
2. Un nuevo apartado en el menú
3. Un test unitario
4. Un test de widget

---

## 📋 Índice

1. [Añadir un Nuevo Botón](#1-añadir-un-nuevo-botón)
2. [Añadir un Nuevo Apartado en el Menú](#2-añadir-un-nuevo-apartado-en-el-menú)
3. [Crear un Test Unitario](#3-crear-un-test-unitario)
4. [Crear un Test de Widget](#4-crear-un-test-de-widget)
5. [Empaquetar un Componente Reutilizable](#5-empaquetar-un-componente-reutilizable)
6. [Generar Documentación con DartDoc](#6-generar-documentación-con-dartdoc)

---

## 1. Añadir un Nuevo Botón

### ✅ Paso 1.1: Decidir dónde añadir el botón

Identifica en qué pantalla quieres añadir el botón. Por ejemplo, en `pantalla_chat.dart`.

### ✅ Paso 1.2: Usar el widget BotonPersonalizado existente

El proyecto ya tiene un widget reutilizable en `lib/widgets/boton_personalizado.dart` que encapsula un botón circular con icono.

**Ejemplo de uso:**

```dart
// Importar el widget
import '../widgets/boton_personalizado.dart';

// Dentro del build() de tu pantalla
BotonPersonalizado(
  icono: Icons.camera_alt, // Elige el icono que necesites
  onPressed: () {
    // Aquí va la acción al pulsar el botón
    print('Botón de cámara presionado');
  },
  colorFondo: const Color(0xFF008069), // Opcional, usa el color por defecto si no lo especificas
)
```

### ✅ Paso 1.3: Añadir el botón a la interfaz

Ubica el botón en el layout de tu pantalla. Por ejemplo, añadirlo junto a otros botones en un Row:

```dart
Row(
  mainAxisAlignment: MainAxisAlignment.end,
  children: [
    BotonPersonalizado(
      icono: Icons.attach_file,
      onPressed: _adjuntarArchivo,
    ),
    const SizedBox(width: 8),
    BotonPersonalizado(
      icono: Icons.camera_alt,
      onPressed: _abrirCamara, // Nueva funcionalidad
    ),
    const SizedBox(width: 8),
    BotonPersonalizado(
      icono: Icons.send,
      onPressed: _enviarMensaje,
    ),
  ],
)
```

### ✅ Paso 1.4: Implementar la función del botón

Define el método que se ejecutará al pulsar el botón:

```dart
void _abrirCamara() {
  // Implementa aquí la lógica para abrir la cámara
  print('Abriendo cámara...');
  // Podrías usar un paquete como image_picker
}
```

### ✅ Paso 1.5: Añadir accesibilidad (Opcional pero recomendado)

Envuelve el botón en un widget Semantics para mejorar la accesibilidad:

```dart
Semantics(
  label: 'Tomar foto con la cámara',
  button: true,
  child: BotonPersonalizado(
    icono: Icons.camera_alt,
    onPressed: _abrirCamara,
  ),
)
```

---

## 2. Añadir un Nuevo Apartado en el Menú

### ✅ Paso 2.1: Crear la nueva pantalla

Crea un nuevo archivo en `lib/screens/` para tu nueva pantalla. Por ejemplo, `pantalla_configuracion.dart`:

```dart
import 'package:flutter/material.dart';
import '../widgets/menu.dart';

/// Pantalla de configuración de la aplicación.
class PantallaConfiguracion extends StatelessWidget {
  /// Crea una instancia constante de [PantallaConfiguracion].
  const PantallaConfiguracion({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      drawer: const MenuLateral(),
      appBar: AppBar(
        title: const Text('Configuración'),
        backgroundColor: const Color(0xFF008069),
        foregroundColor: Colors.white,
      ),
      body: Center(
        child: Semantics(
          label: 'Pantalla de configuración de la aplicación',
          child: const Text('Aquí irán las opciones de configuración'),
        ),
      ),
    );
  }
}
```

### ✅ Paso 2.2: Registrar la ruta en main.dart

Abre `lib/main.dart` y añade:

**a) Importar la nueva pantalla** (arriba del archivo):

```dart
import 'screens/pantalla_configuracion.dart';
```

**b) Añadir la ruta** en el mapa de `routes`:

```dart
routes: {
  '/': (context) => const PantallaListaChats(), 
  '/chat': (context) => const PantallaChat(),   
  '/informes': (context) => const PantallaInformes(),
  '/ayuda': (context) => const PantallaAyuda(),
  '/configuracion': (context) => const PantallaConfiguracion(), // Nueva ruta
},
```

### ✅ Paso 2.3: Añadir el elemento al menú lateral

Abre `lib/widgets/menu.dart` y añade un nuevo `ListTile` en el `ListView`:

```dart
// Después del Divider() o donde quieras ubicarlo
Semantics(
  label: "Ir a la pantalla de Configuración",
  button: true,
  child: ListTile(
    leading: const Icon(Icons.settings, color: Color(0xFF008069)),
    title: const Text('Configuración'),
    onTap: () => Navigator.pushReplacementNamed(context, '/configuracion'),
  ),
),
```

**Resultado completo del archivo `menu.dart` con la nueva opción:**

```dart
import 'package:flutter/material.dart';

class MenuLateral extends StatelessWidget {
  const MenuLateral({super.key});

  @override
  Widget build(BuildContext context) {
    return Drawer(
      backgroundColor: Colors.white,
      child: ListView(
        children: [
          // CABECERA (sin cambios)
          DrawerHeader(
            decoration: const BoxDecoration(
              color: Color(0xFF008069),
            ),
            child: Semantics(
              label: "Perfil de usuario: Laura. Estado actual: Programando.",
              header: true,
              child: const Column(
                crossAxisAlignment: CrossAxisAlignment.start,
                children: [
                  CircleAvatar(
                    backgroundColor: Colors.white,
                    radius: 28,
                    child: Text("E", style: TextStyle(fontSize: 24, color: Color(0xFF008069))),
                  ),
                  SizedBox(height: 10),
                  Text(
                    "Laura",
                    style: TextStyle(color: Colors.white, fontSize: 18, fontWeight: FontWeight.bold),
                  ),
                  Text(
                    "Estado: Programando...",
                    style: TextStyle(color: Colors.white70, fontSize: 14),
                  ),
                ],
              ),
            ),
          ),

          // OPCIONES EXISTENTES
          Semantics(
            label: "Ir a la pantalla de Chats",
            button: true,
            child: ListTile(
              leading: const Icon(Icons.chat, color: Color(0xFF008069)),
              title: const Text('Chats'),
              onTap: () => Navigator.pushReplacementNamed(context, '/'),
            ),
          ),

          Semantics(
            label: "Ir a la pantalla de Estadísticas e Informes",
            button: true,
            child: ListTile(
              leading: const Icon(Icons.bar_chart, color: Color(0xFF008069)),
              title: const Text('Informes'),
              onTap: () => Navigator.pushReplacementNamed(context, '/informes'),
            ),
          ),

          const Divider(),

          Semantics(
            label: "Ir a la pantalla de Ayuda y Tutoriales",
            button: true,
            child: ListTile(
              leading: const Icon(Icons.help, color: Color(0xFF008069)),
              title: const Text('Ayuda'),
              onTap: () => Navigator.pushReplacementNamed(context, '/ayuda'),
            ),
          ),

          // NUEVA OPCIÓN: CONFIGURACIÓN
          Semantics(
            label: "Ir a la pantalla de Configuración",
            button: true,
            child: ListTile(
              leading: const Icon(Icons.settings, color: Color(0xFF008069)),
              title: const Text('Configuración'),
              onTap: () => Navigator.pushReplacementNamed(context, '/configuracion'),
            ),
          ),
        ],
      ),
    );
  }
}
```

### ✅ Paso 2.4: Verificar

Ejecuta la app con `flutter run` y verifica que:
- El nuevo elemento aparece en el menú lateral
- Al hacer clic, navega a la nueva pantalla
- La nueva pantalla tiene el menú lateral funcionando

---

## 3. Crear un Test Unitario

Los tests unitarios verifican la lógica de negocio sin interfaz gráfica.

### ✅ Paso 3.1: Identificar qué probar

Por ejemplo, probar el modelo `Mensaje` o alguna función del `ChatViewModel`.

### ✅ Paso 3.2: Crear el archivo de test

Crea un nuevo archivo en `test/` siguiendo la estructura del proyecto. Por ejemplo, para probar un nuevo modelo:

**Archivo:** `test/models/usuario_test.dart`

### ✅ Paso 3.3: Escribir el test

Estructura básica siguiendo el patrón del proyecto:

```dart
import 'package:flutter_app_chat/models/usuario.dart'; // Ajusta según tu modelo
import 'package:flutter_test/flutter_test.dart';

void main() {
  test('Usuario se crea correctamente', () {
    // Arrange (Preparar)
    const nombre = 'Juan';
    const edad = 25;
    
    // Act (Actuar)
    final usuario = Usuario(
      id: '1',
      nombre: nombre,
      edad: edad,
    );
    
    // Assert (Verificar)
    expect(usuario.id, '1');
    expect(usuario.nombre, nombre);
    expect(usuario.edad, edad);
  });

  test('Usuario tiene email válido', () {
    final usuario = Usuario(
      id: '2',
      nombre: 'Ana',
      email: 'ana@example.com',
    );
    
    expect(usuario.tieneEmailValido(), true);
  });
}
```

### ✅ Paso 3.4: Ejecutar el test

Desde la terminal:

```bash
flutter test test/models/usuario_test.dart
```

O para ejecutar todos los tests:

```bash
flutter test
```

### ✅ Ejemplo siguiendo el patrón del proyecto

Basándonos en `mensaje_test.dart`:

```dart
import 'package:flutter_app_chat/models/mensaje.dart';
import 'package:flutter_test/flutter_test.dart';

void main() {
  test('Mensaje de tipo voz se crea correctamente', () {
    // Arrange
    final fecha = DateTime(2024, 1, 15);

    // Act
    final mensaje = Mensaje(
      id: '123',
      texto: '',
      soyYo: false,
      timestamp: fecha,
      tipo: 'voz', // Probamos un tipo diferente
    );

    // Assert
    expect(mensaje.id, '123');
    expect(mensaje.soyYo, false);
    expect(mensaje.tipo, 'voz');
    expect(mensaje.timestamp, fecha);
  });
}
```

---

## 4. Crear un Test de Widget

Los tests de widget verifican que la interfaz se construye correctamente.

### ✅ Paso 4.1: Identificar el widget a probar

Por ejemplo, probar que la nueva pantalla de configuración se muestra correctamente.

### ✅ Paso 4.2: Crear el archivo de test

**Archivo:** `test/screens/pantalla_configuracion_test.dart`

### ✅ Paso 4.3: Escribir el test

Estructura siguiendo el patrón del proyecto:

```dart
import 'package:flutter/material.dart';
import 'package:flutter_app_chat/screens/pantalla_configuracion.dart';
import 'package:flutter_test/flutter_test.dart';

void main() {
  testWidgets('PantallaConfiguracion se muestra correctamente', (tester) async {
    // Act: Construir el widget
    await tester.pumpWidget(
      const MaterialApp(
        home: PantallaConfiguracion(),
      ),
    );

    // Assert: Verificar elementos en pantalla
    expect(find.text('Configuración'), findsOneWidget);
    expect(find.text('Aquí irán las opciones de configuración'), findsOneWidget);
    expect(find.byType(AppBar), findsOneWidget);
  });

  testWidgets('PantallaConfiguracion tiene el menú lateral', (tester) async {
    // Act
    await tester.pumpWidget(
      const MaterialApp(
        home: PantallaConfiguracion(),
      ),
    );

    // Assert: Verificar que existe el Drawer (menú lateral)
    expect(find.byType(Drawer), findsOneWidget);
  });
}
```

### ✅ Paso 4.4: Test de widget con Provider (si usa estado)

Si tu widget depende de un Provider (como `PantallaChat`), debes incluirlo:

```dart
import 'package:flutter/material.dart';
import 'package:flutter_app_chat/screens/pantalla_chat.dart';
import 'package:flutter_app_chat/viewmodels/chat_view_model.dart';
import 'package:flutter_test/flutter_test.dart';
import 'package:provider/provider.dart';

void main() {
  testWidgets('PantallaChat se muestra correctamente', (tester) async {
    // Act: Envolver en el Provider necesario
    await tester.pumpWidget(
      ChangeNotifierProvider<ChatViewModel>(
        create: (_) => ChatViewModel(),
        child: const MaterialApp(
          home: PantallaChat(),
        ),
      ),
    );

    // Assert
    expect(find.text('Laura'), findsOneWidget);
    expect(find.byType(TextField), findsOneWidget);
  });
}
```

### ✅ Paso 4.5: Ejecutar los tests de widget

```bash
flutter test test/screens/pantalla_configuracion_test.dart
```

---

## 📦 Estructura de Archivos Final

Después de seguir esta guía completa, tu proyecto debería tener esta estructura:

```
lib/
├── main.dart (rutas actualizadas)
├── models/
│   ├── mensaje.dart
│   └── usuario.dart (nuevo modelo de ejemplo)
├── screens/
│   ├── pantalla_chat.dart (con nuevo botón)
│   ├── pantalla_ayuda.dart
│   ├── pantalla_informes.dart (usando GraficoSemanal)
│   ├── pantalla_lista_chats.dart
│   └── pantalla_configuracion.dart (nueva pantalla)
├── viewmodels/
│   └── chat_view_model.dart
├── widgets/
│   ├── boton_personalizado.dart
│   ├── menu.dart (con nuevo elemento)
│   ├── message_bubble.dart
│   └── grafico_barra.dart
└── components/
    └── grafico/
        ├── barra_grafico.dart (widget base)
        └── grafico_semanal.dart (widget compuesto)

test/
├── models/
│   ├── mensaje_test.dart
│   └── usuario_test.dart (nuevo test unitario)
├── screens/
│   ├── pantalla_chat_test.dart
│   └── pantalla_configuracion_test.dart (nuevo test de widget)
└── components/
    └── grafico_semanal_test.dart (test del componente compuesto)

doc/
└── api/
    ├── index.html (documentación generada con dart doc)
    └── ... (más archivos de documentación)
```

---

## 🎯 Resumen de Comandos Útiles

```bash
# Ejecutar la aplicación
flutter run

# Ejecutar todos los tests
flutter test

# Ejecutar un test específico
flutter test test/models/usuario_test.dart

# Ver cobertura de tests
flutter test --coverage

# Generar documentación DartDoc
dart doc

# Abrir documentación generada (según tu sistema operativo)
# Windows:
start doc/api/index.html
# macOS:
open doc/api/index.html
# Linux:
xdg-open doc/api/index.html

# Analizar el código
flutter analyze

# Formatear el código
flutter format .

# Actualizar dependencias
flutter pub get
```

---

## ✅ Checklist de Verificación

### Al añadir un botón:
- [ ] He usado `BotonPersonalizado` o creado un widget reutilizable
- [ ] He implementado la función `onPressed`
- [ ] He añadido el widget Semantics para accesibilidad
- [ ] He probado que el botón responde al clic

### Al añadir una pantalla al menú:
- [ ] He creado el archivo de la pantalla en `lib/screens/`
- [ ] He registrado la ruta en `main.dart`
- [ ] He añadido el `ListTile` en `menu.dart`
- [ ] He verificado la navegación funciona correctamente
- [ ] La nueva pantalla incluye el `MenuLateral`

### Al crear un test unitario:
- [ ] He seguido el patrón Arrange-Act-Assert
- [ ] He usado `expect()` para verificar resultados
- [ ] El test se ejecuta sin errores con `flutter test`
- [ ] He usado nombres descriptivos para los tests

### Al crear un test de widget:
- [ ] He usado `testWidgets()` en lugar de `test()`
- [ ] He incluido `MaterialApp` en el widget tree
- [ ] He añadido Providers si son necesarios
- [ ] He usado `find.text()`, `find.byType()` para buscar elementos
- [ ] He ejecutado `await tester.pumpWidget()`
- [ ] El test pasa correctamente

---

## 📚 Recursos Adicionales

- [Documentación oficial de Flutter Testing](https://docs.flutter.dev/testing)
- [Widget Testing en Flutter](https://docs.flutter.dev/cookbook/testing/widget/introduction)
- [Unit Testing en Flutter](https://docs.flutter.dev/cookbook/testing/unit/introduction)
- [Buenas prácticas de accesibilidad](https://docs.flutter.dev/ui/accessibility-and-internationalization/accessibility)

---

## 5. Empaquetar un Componente Reutilizable

Cuando tienes un widget que se usa repetidamente, es mejor crear un componente compuesto que encapsule toda su lógica.

### ✅ Paso 5.1: Identificar la necesidad

Por ejemplo, si usas múltiples `BarraGrafico` para mostrar estadísticas semanales, puedes crear un widget `GraficoSemanal` que las agrupe.

**Problema actual (código repetitivo):**

```dart
Row(
  children: [
    BarraGrafico(dia: 'L', porcentaje: 0.3, cantidad: '30'),
    BarraGrafico(dia: 'M', porcentaje: 0.5, cantidad: '50'),
    BarraGrafico(dia: 'X', porcentaje: 0.8, cantidad: '80'),
    BarraGrafico(dia: 'J', porcentaje: 0.4, cantidad: '40'),
    BarraGrafico(dia: 'V', porcentaje: 0.9, cantidad: '95'),
    BarraGrafico(dia: 'S', porcentaje: 0.6, cantidad: '60'),
    BarraGrafico(dia: 'D', porcentaje: 0.2, cantidad: '20'),
  ],
)
```

### ✅ Paso 5.2: Crear la estructura del componente

Organiza tus componentes en una carpeta específica:

```
lib/
├── components/
│   └── grafico/
│       ├── barra_grafico.dart (widget base)
│       └── grafico_semanal.dart (widget compuesto)
```

### ✅ Paso 5.3: Implementar el componente compuesto

**Archivo:** `lib/components/grafico/grafico_semanal.dart`

```dart
import 'package:flutter/material.dart';
import 'barra_grafico.dart';

/// Widget compuesto que muestra un gráfico de barras semanal.
///
/// Este componente encapsula múltiples [BarraGrafico] y gestiona
/// su disposición y espaciado automáticamente.
///
/// Ejemplo de uso:
/// ```dart
/// GraficoSemanal(
///   datos: [
///     {'dia': 'L', 'porcentaje': 0.3, 'cantidad': '30'},
///     {'dia': 'M', 'porcentaje': 0.5, 'cantidad': '50'},
///   ],
/// )
/// ```
class GraficoSemanal extends StatelessWidget {
  /// Lista de datos para cada barra del gráfico.
  ///
  /// Cada mapa debe contener:
  /// - 'dia': String con la abreviatura del día
  /// - 'porcentaje': double entre 0.0 y 1.0 para la altura
  /// - 'cantidad': String con el valor numérico a mostrar
  final List<Map<String, dynamic>> datos;

  /// Crea una instancia de [GraficoSemanal].
  const GraficoSemanal({
    super.key,
    required this.datos,
  });

  @override
  Widget build(BuildContext context) {
    return Semantics(
      label: 'Gráfico de barras mostrando estadísticas de la semana',
      child: Row(
        mainAxisAlignment: MainAxisAlignment.spaceBetween,
        crossAxisAlignment: CrossAxisAlignment.end,
        children: datos.map((dato) {
          return BarraGrafico(
            dia: dato['dia'] as String,
            porcentaje: dato['porcentaje'] as double,
            cantidad: dato['cantidad'] as String,
          );
        }).toList(),
      ),
    );
  }
}
```

### ✅ Paso 5.4: Usar el componente en tu pantalla

**Antes (en `pantalla_informes.dart`):**

```dart
Row(
  children: [
    BarraGrafico(dia: 'L', porcentaje: 0.3, cantidad: '30'),
    BarraGrafico(dia: 'M', porcentaje: 0.5, cantidad: '50'),
    // ... más barras ...
  ],
)
```

**Después (mucho más limpio):**

```dart
import '../components/grafico/grafico_semanal.dart';

// ...

GraficoSemanal(
  datos: const [
    {'dia': 'L', 'porcentaje': 0.3, 'cantidad': '30'},
    {'dia': 'M', 'porcentaje': 0.5, 'cantidad': '50'},
    {'dia': 'X', 'porcentaje': 0.8, 'cantidad': '80'},
    {'dia': 'J', 'porcentaje': 0.4, 'cantidad': '40'},
    {'dia': 'V', 'porcentaje': 0.9, 'cantidad': '95'},
    {'dia': 'S', 'porcentaje': 0.6, 'cantidad': '60'},
    {'dia': 'D', 'porcentaje': 0.2, 'cantidad': '20'},
  ],
)
```

### ✅ Paso 5.5: Ventajas del empaquetado

- ✨ **Código más limpio**: Menos repetición
- 🔄 **Reutilizable**: Puedes usarlo en múltiples pantallas
- 🛠️ **Mantenible**: Cambios en un solo lugar
- 📝 **Mejor documentación**: Comentarios centralizados
- 🧪 **Fácil de probar**: Un solo widget para testear

### ✅ Paso 5.6: Crear un test para el componente compuesto

**Archivo:** `test/components/grafico_semanal_test.dart`

```dart
import 'package:flutter/material.dart';
import 'package:flutter_app_chat/components/grafico/grafico_semanal.dart';
import 'package:flutter_test/flutter_test.dart';

void main() {
  testWidgets('GraficoSemanal muestra todas las barras correctamente', (tester) async {
    // Arrange
    final datos = [
      {'dia': 'L', 'porcentaje': 0.5, 'cantidad': '50'},
      {'dia': 'M', 'porcentaje': 0.7, 'cantidad': '70'},
    ];

    // Act
    await tester.pumpWidget(
      MaterialApp(
        home: Scaffold(
          body: GraficoSemanal(datos: datos),
        ),
      ),
    );

    // Assert
    expect(find.text('L'), findsOneWidget);
    expect(find.text('M'), findsOneWidget);
    expect(find.text('50'), findsOneWidget);
    expect(find.text('70'), findsOneWidget);
  });
}
```

---

## 6. Generar Documentación con DartDoc

DartDoc genera documentación HTML profesional a partir de tus comentarios `///`.

### 🧾 ¿Qué es DartDoc?

Es una herramienta que convierte tus comentarios de documentación en un sitio web navegable, similar a la documentación oficial de Flutter.

### ✅ Paso 6.1: Asegurarse de tener comentarios correctos

**✅ Comentarios válidos (ya los estás usando):**

```dart
/// ViewModel que gestiona la lógica del chat.
///
/// Proporciona métodos para enviar mensajes y gestionar
/// el reconocimiento de voz.
class ChatViewModel extends ChangeNotifier {
  /// Lista de mensajes del chat.
  final List<Mensaje> mensajes = [];
  
  /// Envía un mensaje de texto al chat.
  void enviarMensaje(String texto) {
    // ...
  }
}
```

**❌ Comentarios que NO generan documentación:**

```dart
// Esto es un comentario normal, no genera doc
/* Esto tampoco */
```

### ✅ Paso 6.2: Generar la documentación

Desde la raíz del proyecto (donde está `pubspec.yaml`):

```bash
dart doc
```

⏳ El proceso puede tardar unos segundos o minutos dependiendo del tamaño del proyecto.

### ✅ Paso 6.3: Ver la documentación generada

La documentación se genera en:

```
doc/api/index.html
```

Abre este archivo en tu navegador:

```bash
# En Windows
start doc/api/index.html

# En macOS
open doc/api/index.html

# En Linux
xdg-open doc/api/index.html
```

🎉 Verás una página web profesional con toda tu documentación organizada por clases, métodos y propiedades.

### ✅ Paso 6.4: Solucionar problemas comunes

#### ⚠️ Error: "No dartdoc comments found"

Esto es solo una advertencia. La documentación se genera igual, simplemente no encontró comentarios en algunos archivos.

#### ⚠️ Error por dependencias

Si `dart doc` no está instalado o da error:

```bash
# 1. Actualizar dependencias
flutter pub get

# 2. Activar dartdoc globalmente
dart pub global activate dartdoc

# 3. Generar documentación
dart doc
```

### ✅ Paso 6.5: Buenas prácticas de documentación

#### 1️⃣ Documenta clases y métodos públicos

```dart
/// Botón circular personalizado con icono y fondo de color.
///
/// Este widget encapsula un [IconButton] dentro de un contenedor
/// para darle una forma circular con un color de fondo específico.
///
/// Se utiliza comúnmente para las acciones principales del chat.
///
/// Ejemplo:
/// ```dart
/// BotonPersonalizado(
///   icono: Icons.send,
///   onPressed: () => print('Enviando...'),
/// )
/// ```
class BotonPersonalizado extends StatelessWidget {
  // ...
}
```

#### 2️⃣ Documenta parámetros importantes

```dart
/// Crea una instancia de [BotonPersonalizado].
///
/// El parámetro [icono] es obligatorio y define el ícono visual.
/// El parámetro [onPressed] ejecuta una acción al presionar.
/// El [colorFondo] es opcional y usa el verde corporativo por defecto.
const BotonPersonalizado({
  super.key,
  required this.icono,
  required this.onPressed,
  this.colorFondo = const Color(0xFF008069),
});
```

#### 3️⃣ Usa referencias a otras clases con corchetes

```dart
/// Utiliza [MenuLateral] para la navegación.
/// 
/// Gestiona el estado con [ChatViewModel] mediante Provider.
class PantallaChat extends StatefulWidget {
  // ...
}
```

#### 4️⃣ Incluye ejemplos de código

````dart
/// Muestra un gráfico de barras.
///
/// Ejemplo básico:
/// ```dart
/// BarraGrafico(
///   dia: 'L',
///   porcentaje: 0.5,
///   cantidad: '50',
/// )
/// ```
class BarraGrafico extends StatelessWidget {
  // ...
}
````

#### 5️⃣ Documenta excepciones o comportamientos especiales

```dart
/// Envía un mensaje al chat.
///
/// Lanza [ArgumentError] si [texto] está vacío.
/// Añade automáticamente un timestamp al mensaje.
void enviarMensaje(String texto) {
  if (texto.isEmpty) {
    throw ArgumentError('El texto no puede estar vacío');
  }
  // ...
}
```

### ✅ Paso 6.6: Estructura de la documentación generada

```
doc/api/
├── index.html                    # Página principal
├── index.json                    # Índice de búsqueda
├── categories.json               # Categorías
├── main/                         # Documentación del main
├── models_mensaje/               # Documentación del modelo Mensaje
├── screens_pantalla_chat/        # Documentación de PantallaChat
├── widgets_boton_personalizado/  # Documentación de widgets
└── static-assets/                # CSS, JS, imágenes
```

### ✅ Paso 6.7: Añadir la documentación al .gitignore

La documentación generada no debe subirse a Git:

```gitignore
# Añadir en .gitignore
doc/api/
```

Para compartir la documentación, genera en local o usa CI/CD para publicarla automáticamente.

### 🎯 Ejemplo completo de clase bien documentada

```dart
import 'package:flutter/material.dart';

/// Widget compuesto que muestra un gráfico de barras semanal.
///
/// Este componente encapsula múltiples [BarraGrafico] y gestiona
/// su disposición y espaciado automáticamente. Es especialmente útil
/// para visualizar estadísticas de actividad semanal.
///
/// ## Características
/// 
/// - Disposición automática de barras
/// - Soporte para accesibilidad con [Semantics]
/// - Diseño responsive que se adapta al espacio disponible
///
/// ## Uso básico
///
/// ```dart
/// GraficoSemanal(
///   datos: [
///     {'dia': 'L', 'porcentaje': 0.3, 'cantidad': '30'},
///     {'dia': 'M', 'porcentaje': 0.5, 'cantidad': '50'},
///   ],
/// )
/// ```
///
/// ## Formato de datos
///
/// Cada elemento de [datos] debe ser un Map con:
/// - `dia`: String con la abreviatura del día (ej: 'L', 'M', 'X')
/// - `porcentaje`: double entre 0.0 y 1.0 que define la altura relativa
/// - `cantidad`: String con el valor numérico a mostrar
///
/// Ver también: [BarraGrafico], [PantallaInformes]
class GraficoSemanal extends StatelessWidget {
  /// Lista de datos para cada barra del gráfico.
  ///
  /// No debe estar vacía. Cada mapa debe contener las claves
  /// 'dia', 'porcentaje' y 'cantidad'.
  final List<Map<String, dynamic>> datos;

  /// Crea una instancia de [GraficoSemanal].
  ///
  /// El parámetro [datos] es obligatorio y no debe estar vacío.
  ///
  /// Ejemplo:
  /// ```dart
  /// const GraficoSemanal(
  ///   datos: [
  ///     {'dia': 'L', 'porcentaje': 0.5, 'cantidad': '50'},
  ///   ],
  /// )
  /// ```
  const GraficoSemanal({
    super.key,
    required this.datos,
  }) : assert(datos.length > 0, 'La lista de datos no puede estar vacía');

  @override
  Widget build(BuildContext context) {
    return Semantics(
      label: 'Gráfico de barras mostrando estadísticas de la semana',
      child: Row(
        mainAxisAlignment: MainAxisAlignment.spaceBetween,
        crossAxisAlignment: CrossAxisAlignment.end,
        children: datos.map((dato) {
          return BarraGrafico(
            dia: dato['dia'] as String,
            porcentaje: dato['porcentaje'] as double,
            cantidad: dato['cantidad'] as String,
          );
        }).toList(),
      ),
    );
  }
}
```

---

## 💡 Consejos Finales

1. **Mantén la consistencia**: Sigue los patrones existentes en el código
2. **Documenta tu código**: Usa comentarios /// para documentación DartDoc
3. **Prueba siempre**: Crea tests para nuevas funcionalidades
4. **Accesibilidad**: Usa widgets Semantics para mejorar la experiencia
5. **Reutiliza componentes**: Aprovecha widgets existentes como `BotonPersonalizado`
6. **Nomenclatura clara**: Usa nombres descriptivos en español (siguiendo el patrón del proyecto)
7. **Empaqueta componentes**: Crea widgets compuestos para reducir repetición
8. **Genera documentación**: Ejecuta `dart doc` regularmente para mantener la documentación actualizada

---

## 📋 Checklist Final Extendido

### Al empaquetar un componente:
- [ ] He identificado código repetitivo que puede componerse
- [ ] He creado una carpeta organizada en `lib/components/`
- [ ] He documentado el componente con comentarios `///`
- [ ] He añadido ejemplos de uso en la documentación
- [ ] He creado tests para el componente compuesto
- [ ] El componente recibe datos como parámetros (no hardcodeados)
- [ ] He añadido Semantics para accesibilidad

### Al documentar con DartDoc:
- [ ] Todos los elementos públicos tienen comentarios `///`
- [ ] He incluido ejemplos de código con ````dart```
- [ ] He usado `[NombreClase]` para referencias
- [ ] He documentado parámetros, excepciones y comportamientos especiales
- [ ] He generado la documentación con `dart doc` sin errores
- [ ] La documentación es clara y útil para otros desarrolladores
- [ ] He añadido `doc/api/` al `.gitignore`

---

¡Ahora estás listo para extender la aplicación Flutter Chat con componentes profesionales y documentación completa! 🚀
