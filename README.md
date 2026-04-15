# 🧑‍🏫 Guion Clase 1 – Prework (TA)

## 🟢 Introducción

> Aquí no venimos solo a escuchar, venimos a entender.
El objetivo no es memorizar, es empezar a sentirse cómodos enfrentándose a algo nuevo.

---

## 🟢 Metodología

El flujo de trabajo es siempre el mismo:

1. Leer la lección
2. Intentar el ejercicio
3. Venir a clase con dudas ya planteadas.

> Las dudas buenas salen al intentar, no al leer.

---

## 🟢 ¿Qué es Full Stack?

Un desarrollador full stack es alguien que sabe moverse tanto en la parte visual como en la parte lógica de una aplicación.
* Frontend → lo que el usuario ve (botones, textos, diseño)
* Backend → lo que no se ve (datos, lógica, funcionamiento interno)
Esta combinación es lo que os va a dar versatilidad como desarrolladores.

> Un desarrollador completo no solo construye lo que se ve, entiende lo que hace que funcione.

---

## 🟢 GitHub

GitHub es la herramienta donde vive vuestro código. Es una mezcla entre almacenamiento y colaboración.
* Guardáis proyectos (repositorios)
* Compartís código (lo haréis)
* Trabajáis con otros desarrolladores (lo haréis)
Un repositorio es simplemente una carpeta en la nube donde está vuestro proyecto.

> Si no está en GitHub, para el mundo profesional prácticamente no existe porque no hay "pruebas"

---

## 🟢 Repo vs Codespace

Es importante diferenciar dos conceptos:
* Repositorio → donde se guarda el proyecto
* Codespace → donde escribes y editas el código
El repositorio es almacenamiento. El Codespace es tu entorno de trabajo.

---

## 🟢 Flujo de trabajo (Fork)

El flujo empieza copiando el proyecto base.
Se hace un fork, que es una copia del repositorio original en tu propia cuenta.
A partir de ahí trabajas sobre esa copia sin afectar al original.
Esto permite que todos partan del mismo punto, pero cada uno construya su propia solución.
> Es como hacer un “guardar como” en programación, pero en la nube.

---

## 🟢 README

El README es la guía del proyecto. Siempre es lo primero que hay que leer.
Ahí encontrarás:
* instrucciones
* pasos a seguir
* comandos necesarios
Ignorar el README suele ser el origen de la mayoría de errores iniciales.
> Si no lees el README, vas a ciegas.

---

## 🟢 Terminal

La terminal es donde se ejecutan los comandos que hacen que el proyecto funcione.
Aquí es donde:
* instalas dependencias
* arrancas el proyecto
* interactúas con el entorno
Cuando algo falla, el error no es el enemigo, es información.

> El error no te bloquea, te está diciendo qué falta.

---

## 🟢 HTML

HTML es el lenguaje base de la web. No es un lenguaje de programación, es un lenguaje de marcado de hipertexto. No hace "cosas" solo interpreta las etiquetas y nos las muestra en el navegador.
No ejecuta lógica, no toma decisiones, no hace cálculos.
> HTML no hace cosas, define qué es cada cosa a traves de sus identificadores, las etiquetas.

---

### 📄 Estructura básica -> codigo HTML5 -> EJEMPLO https://info.cern.ch/
---

### 🔍 HTML real vs HTML renderizado 

Cuando inspeccionamos una web, hay dos formas de ver el código:

* Inspector (Elements): muestra el HTML ya interpretado por el navegador
* View Source: muestra el HTML original

El navegador no solo muestra HTML, lo procesa, lo transforma y añade elementos visuales que no estaban en el código original.
Por eso aparecen cosas como `::marker`, que no forman parte del HTML, sino del renderizado.
> El navegador no solo lee el HTML, lo reconstruye.

---

### 🧠 Conceptos

* `DOCTYPE` define que el documento es HTML5
* `head` contiene información que el usuario no ve directamente
* `body` contiene todo lo visible en la página

> Si algo no está en el body, el usuario no lo va a ver.

---

### 🏷️ Etiquetas

Las etiquetas son los bloques con los que se construye el documento.
* Con apertura y cierre → contienen contenido
* Autocontenidas → no tienen contenido interno
> Las etiquetas definen la estructura del contenido.

---

### ⚙️ Atributos

Los atributos añaden información extra a las etiquetas.
* `src` → ruta de una imagen
* `alt` → descripción
* `class` → agrupación para estilos
* `id` → identificador único
* `href` → destino de un enlace

> Las etiquetas dicen qué es, los atributos dan detalles.


---

## 🟢 Proyecto: Postal -> python3 -m http.server (para arrancar live)

Se construye una pequeña web sencilla con HTML.
Estructura:
* título
* texto
* lista
* imagen
* enlace

> Si se ve feo pero ordenado, está bien hecho.

---

## 🟢 CSS

CSS se encarga de la apariencia.

Mientras HTML define la estructura, CSS define:

* colores
* tamaños
* posiciones
* estilos

> HTML construye, CSS transforma.

---

### 🎯 Especificidad

Cuando hay varios estilos aplicados, hay un orden de prioridad:

* etiqueta
* clase
* id

Esto determina qué estilo se aplica finalmente.

> No gana el primero, gana el más específico.

---

### 🎨 Aplicación básica

Primeros cambios visuales:

* añadir bordes
* cambiar tamaños
* centrar contenido

Aquí es donde el mismo HTML empieza a parecer una web real.

---

## 🟢 Conectar CSS

```html
<link rel="stylesheet" href="styles.css">
```

Se crea un archivo `styles.css` y se enlaza al HTML.

Esto permite separar estructura y diseño.

> Separar contenido y estilo es una de las bases del desarrollo web.

---

## 🔚 Cierre

Se ha pasado de no tener contexto a construir una primera web funcional.
No es necesario entender todo al detalle en este punto. Lo importante es haber tocado cada pieza.

> Aprender a programar no es entender todo a la primera, es no dejar de avanzar.

---

## 🚀 Extra motivación
https://archiveprogram.github.com/arctic-vault/

La primera web de la historia sigue online:
https://info.cern.ch

Es HTML puro, sin estilos, sin JavaScript.

> Todo lo que existe hoy en internet parte exactamente de esta base.

---
