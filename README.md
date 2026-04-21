# 📝 Lista de Tareas — Android con Kotlin

App Android desarrollada en el taller de introducción a Kotlin y Android Studio.
Permite agregar, completar y eliminar tareas con una interfaz simple y funcional.

---

## ✨ Funcionalidades

- Agregar tareas escribiendo texto y presionando **Agregar**
- Marcar tareas como completadas (el texto se tacha automáticamente)
- Eliminar tareas con el botón de basura
- Contador de tareas pendientes en tiempo real
- Validación: no permite agregar tareas vacías

---

## 🛠️ Tecnologías usadas

| Herramienta | Versión |
|---|---|
| Lenguaje | Kotlin |
| IDE | Android Studio |
| Minimum SDK | API 24 (Android 7.0) |
| View Binding | Activado |
| RecyclerView | androidx.recyclerview |

---

## 🚀 Cómo correr el proyecto

1. Clonar el repositorio
   ```bash
   git clone https://github.com/TU_USUARIO/ListaDeTareas.git
   ```
2. Abrir el proyecto en **Android Studio**
3. Esperar a que Gradle sincronice
4. Crear un emulador o conectar un dispositivo físico
5. Presionar **▶ Run** o `Shift + F10`

---

## 🏗️ Estructura del proyecto

```
app/src/main/
├── java/com/example/listadetareas/
│   ├── MainActivity.kt       ← Lógica principal de la app
│   ├── Tarea.kt              ← Data class del modelo
│   └── TareaAdapter.kt       ← Adapter para el RecyclerView
└── res/
    └── layout/
        ├── activity_main.xml ← Layout principal
        └── item_tarea.xml    ← Layout de cada fila
```

---

## 📸 Capturas

> *(Agregar capturas del emulador aquí)*

---

## 📖 Preguntas de cierre — Taller

**1. ¿Cuál es la diferencia entre `val` y `var`?**

`val` declara una variable inmutable, es decir, una vez asignado su valor no se puede cambiar (equivalente a `final` en Java). `var` declara una variable mutable que sí puede reasignarse. En Kotlin se recomienda usar `val` siempre que sea posible para evitar efectos secundarios no deseados.

---

**2. ¿Para qué sirve el operador `?:` (Elvis)?**

El operador Elvis sirve para proporcionar un valor por defecto cuando una expresión es `null`. Por ejemplo:

```kotlin
val longitud: Int = apellido?.length ?: 0
```

Si `apellido` es `null`, en lugar de lanzar una excepción retorna `0`. Es una forma concisa de evitar los clásicos `NullPointerException` de Java.

---

**3. ¿Qué genera automáticamente una `data class` que una clase normal no?**

Una `data class` genera automáticamente los siguientes métodos basándose en las propiedades declaradas en el constructor primario:

- `toString()` — representación legible del objeto
- `equals()` — comparación por valor, no por referencia
- `hashCode()` — consistente con `equals()`
- `copy()` — crea una copia del objeto pudiendo modificar solo algunas propiedades

Esto evita tener que escribir ese código repetitivo manualmente.

---

**4. ¿Qué hace el Adapter en un RecyclerView?**

El Adapter actúa como intermediario entre la lista de datos (los objetos `Tarea`) y las vistas que se muestran en pantalla. Se encarga de inflar el layout de cada fila, vincular los datos del objeto con los elementos visuales (TextView, CheckBox, botón), y gestionar los eventos de interacción como marcar como completada o eliminar. Sin el Adapter el RecyclerView no sabe cómo ni qué mostrar.

---

**5. ¿Por qué usar View Binding en lugar de `findViewById`?**

View Binding genera automáticamente una clase de binding para cada archivo XML, lo que permite acceder a las vistas de forma directa y segura en tipos. Las ventajas principales son:

- **Type-safe**: el tipo de cada vista es el correcto, no hace falta hacer cast manual
- **Null-safe**: si una vista no existe en el layout, el código no compila, evitando errores en tiempo de ejecución
- **Menos código**: no hay que escribir `findViewById` repetidamente para cada vista

---

## 👨‍💻 Autor

Desarrollado como parte del taller de Android con Kotlin — 6° semestre, Ingeniería Informática. 
Joiner Pineda Torres
