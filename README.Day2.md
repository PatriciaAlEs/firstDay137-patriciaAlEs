# 🧑‍🏫 Guion Clase 2 – Prework (TA)

## 🟢 Introducción

> La diferencia entre alguien que empieza y alguien que avanza rápido no es saber más… es saber buscar errores.

---

## 🟢 Debugging (Inspector)

El navegador no es solo donde ves la web.
Es tu herramienta principal para entender qué está pasando.

---

### 🔍 ¿Qué es el Inspector?

Permite:

* Ver el HTML real (renderizado)
* Ver los estilos aplicados
* Modificar cosas en tiempo real

👉 Click derecho → **Inspeccionar**

> Si algo no funciona, NO adivines. Inspecciona.

---

### 🧠 ¿Qué estamos viendo realmente?

Cuando inspeccionas una web:

* No ves el HTML original
* Ves el HTML ya procesado por el navegador

El navegador interpreta, corrige y reconstruye.

> El navegador no solo lee el HTML, lo rehace.

---

### 💥 Ejemplo (especificidad)

```html
<p class="text">Hola</p>
```

```css
p {
  color: red;
}

.text {
  color: blue;
}
```

👉 Resultado: **azul**

> No gana el primero, gana el más específico.

---

### 🔧 Error típico

```css
.container {
  justify-content: center;
}
```

❌ No funciona

👉 Falta:

```css
display: flex;
```

> CSS no falla. Tú te has dejado algo.

---

## 🟢 Box Model

Todo en la web es una caja.

---

### 📦 Partes

* Content
* Padding
* Border
* Margin

---

### 💥 Ejemplo

```css
.box {
  width: 200px;
  padding: 20px;
  border: 5px solid black;
  margin: 10px;
}
```

👉 Esa caja NO mide 200px reales.

> Lo que ves no siempre es lo que mide.

---

### ⚠️ Problema típico

“¿Por qué se descuadra todo?”

👉 Porque no estás contando padding + border.

---

### ✅ Solución habitual

```css
* {
  box-sizing: border-box;
}
```

> Esto te ahorra muchos dolores de cabeza.

---

## 🟢 Flexbox

Flexbox sirve para alinear elementos sin sufrir.

---

### 🧠 Activación

```css
.container {
  display: flex;
}
```

Si no haces esto → nada funciona.

---

### 🎯 Eje principal

```css
justify-content: center;
```

👉 Horizontal (por defecto)

---


### 🎯 Eje secundario

```css
align-items: center;
```

👉 Vertical

---

### 💥 Ejemplo completo

```css
.container {
  display: flex;
  justify-content: center;
  align-items: center;
  height: 100vh;
}
```

👉 Centrado perfecto

> Esto lo vais a usar constantemente.

---

### ⚠️ Error típico

“align-items no funciona”

👉 Porque el contenedor no tiene altura.

---

## 🟢 Layouts (pensar antes de escribir)

Antes de escribir CSS:

👉 piensa la estructura

Ejemplo mental (Instagram):

* Header
* Feed (columna)
* Post (repetido)

> Si no sabes cómo estructurarlo, no empieces a escribir.

---

## 🟢 Proyecto: Instagram Feed

Se construye un feed usando HTML + CSS.

---

### 🎯 Objetivo

* Crear varios posts
* Aplicar estilos
* Usar Flexbox
* Debuggear con inspector

---

### 🧠 Enfoque

* Haz un post bien
* Luego repite
* No copies sin entender

> El problema no es hacer uno, es hacerlo bien varias veces.

---

## 🟢 Debugging aplicado

Durante el proyecto:

* No se centra → inspector
* No aplica estilos → inspector
* Se rompe todo → inspector

👉 TODO pasa por el inspector

---

## 🔚 Cierre

Hoy ya no estás solo escribiendo HTML y CSS.

Estás:

* Entendiendo cómo funciona el navegador
* Detectando errores
* Construyendo layouts reales

> Programar no es escribir código perfecto. Es saber arreglar el imperfecto.

---

## 🚀 Extra

> Si algo funciona a la primera… sospecha.

---
