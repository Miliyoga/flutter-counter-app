# hello_word_app

A new Flutter project.

## Getting Started

This project is a starting point for a Flutter application.

A few resources to get you started if this is your first Flutter project:

- [Learn Flutter](https://docs.flutter.dev/get-started/learn-flutter)
- [Write your first Flutter app](https://docs.flutter.dev/get-started/codelab)
- [Flutter learning resources](https://docs.flutter.dev/reference/learning-resources)

For help getting started with Flutter development, view the
[online documentation](https://docs.flutter.dev/), which offers tutorials,
samples, guidance on mobile development, and a full API reference.



#  Flutter Counter App

Aplicación desarrollada con Flutter como parte de mi proceso de aprendizaje en desarrollo móvil.
Este proyecto va más allá de un contador básico, incorporando lógica personalizada, reutilización de componentes y buenas prácticas iniciales de arquitectura.

---

##  Funcionalidades

* Contador dinámico
*  Incremento del valor
*  Decremento con validación (no permite valores negativos)
*  Reset del contador
*  Lógica condicional para pluralización (`Click / Clicks`)
*  Reutilización de componentes con `CustomButton`


# Estructura del Proyecto

```bash
lib/
└── presentation/
    └── screens/
        ├── counter_screen.dart
        └── counter_functions_screen.dart
```

* **presentation/**: manejo de UI
* **screens/**: pantallas principales de la app

## Componentes clave

###  CustomButton

Se creó un widget reutilizable para evitar duplicación de código:

* Basado en `FloatingActionButton`
* Permite pasar íconos y acciones (`onPressed`)
* Mejora la mantenibilidad y escalabilidad del código


## Gestión de estado

Se utilizó:

dart
setState()

Para actualizar la UI de forma reactiva.
### Flujo:

1. El usuario interactúa con un botón
2. Se modifica el estado (`clickCounter`)
3. Se ejecuta `setState()`
4. Flutter reconstruye la interfaz automáticamente

##  Conceptos aplicados

* Stateful vs Stateless Widgets
* Manejo de estado básico
* Operador ternario para lógica UI
* Re-renderizado reactivo
* Separación de responsabilidades
* Reutilización de widgets

##  Decisiones técnicas

* Se limitó el contador a valores ≥ 0 para evitar estados inválidos
* Se centralizó la lógica en un solo estado (`clickCounter`)
* Se priorizó claridad sobre complejidad (ideal para escalabilidad futura)


##  Mejoras futuras

* Animaciones sincronizadas entre botones
* Cambio dinámico de colores según el valor
* Migración a un gestor de estado más robusto (Provider / Riverpod)
* Tests unitarios
* Diseño UI más avanzado (Material 3)

## Sobre este proyecto

Este proyecto refleja mi evolución entendiendo:

* Cómo funciona realmente Flutter internamente
* Cómo estructurar una app desde cero
* Cómo pasar de “que funcione” a “que esté bien hecho”

No es solo un contador , es una base para construir aplicaciones más complejas.



## Cómo ejecutar

```bash
flutter pub get
flutter run


## Autor: Milianny Perdomo Cova

Desarrollado por mí como parte de mi aprendizaje en Flutter
