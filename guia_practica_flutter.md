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

Después de seguir esta guía, tu proyecto debería tener esta estructura:

```
lib/
├── main.dart (rutas actualizadas)
├── models/
│   ├── mensaje.dart
│   └── usuario.dart (nuevo modelo de ejemplo)
├── screens/
│   ├── pantalla_chat.dart (con nuevo botón)
│   ├── pantalla_ayuda.dart
│   ├── pantalla_informes.dart
│   ├── pantalla_lista_chats.dart
│   └── pantalla_configuracion.dart (nueva pantalla)
├── viewmodels/
│   └── chat_view_model.dart
└── widgets/
    ├── boton_personalizado.dart
    ├── menu.dart (con nuevo elemento)
    ├── message_bubble.dart
    └── grafico_barra.dart

test/
├── models/
│   ├── mensaje_test.dart
│   └── usuario_test.dart (nuevo test unitario)
└── screens/
    ├── pantalla_chat_test.dart
    └── pantalla_configuracion_test.dart (nuevo test de widget)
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

# Analizar el código
flutter analyze

# Formatear el código
flutter format .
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

## 💡 Consejos Finales

1. **Mantén la consistencia**: Sigue los patrones existentes en el código
2. **Documenta tu código**: Usa comentarios /// para documentación
3. **Prueba siempre**: Crea tests para nuevas funcionalidades
4. **Accesibilidad**: Usa widgets Semantics para mejorar la experiencia
5. **Reutiliza componentes**: Aprovecha widgets existentes como `BotonPersonalizado`
6. **Nomenclatura clara**: Usa nombres descriptivos en español (siguiendo el patrón del proyecto)

---

¡Ahora estás listo para extender la aplicación Flutter Chat! 🚀
