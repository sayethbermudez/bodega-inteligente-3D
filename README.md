# 📦 Bodega Inteligente 3D

Software desarrollado para la **Tercera Parte: "Desarrollo del software con inteligencia artificial"**.
Calcula la capacidad de almacenamiento de una bodega y representa visualmente —en 3D— la distribución
de las cajas dentro del espacio disponible, sin superposiciones ni salidas de los límites estructurales.

---

## 🚀 Cómo ejecutar

1. Descarga el archivo **`bodega-inteligente-3d.html`**.
2. Ábrelo con cualquier navegador moderno (Chrome, Edge, Firefox, Safari).
   **No requiere internet**: Three.js va embebido dentro del mismo archivo.
3. Inicia sesión con la cuenta demo:

   | Usuario | Contraseña |
   |---------|------------|
   | `aprendiz` | `bodega123` |

   También puedes crear tu propia cuenta con la pestaña **"Crear cuenta"**.

---

## ✅ Características obligatorias (3.1)

- [x] Registro de las dimensiones de la bodega: **largo, ancho y alto** (m).
- [x] Registro de las dimensiones de las cajas: **largo, ancho y alto** (cm o m con conversión automática).
- [x] Cálculo automático del **área del piso** y del **volumen de la bodega**.
- [x] Cálculo del **volumen individual** de las cajas.
- [x] Estimación de la **cantidad de cajas** que pueden acomodarse, considerando sus **6 orientaciones**.
- [x] Cálculo del **volumen ocupado**, **volumen disponible** y **porcentaje de ocupación**.
- [x] **Representación tridimensional** de la bodega y las cajas (Three.js).
- [x] Visualización de las cajas dentro del espacio disponible, **sin superposiciones ni salidas de los límites**.
- [x] **Validación de datos** y presentación de resultados **con sus unidades** (m, m², m³, %, cajas).

---

## 📐 Fórmulas implementadas (Evidencia 2)

| Cálculo | Fórmula | Unidad |
|---------|---------|--------|
| Área del piso | `S = L × A` | m² |
| Volumen de la bodega | `Vb = L × A × H` | m³ |
| Volumen de una caja | `Vc = l × a × h` | m³ |
| Cajas por largo | `NL = ⌊L / l⌋` | cajas |
| Cajas por ancho | `NA = ⌊A / a⌋` | cajas |
| Cajas por altura | `NH = ⌊H / h⌋` | cajas |
| Capacidad estimada | `C = NL × NA × NH` | cajas |
| Volumen ocupado | `Vo = Vc × N` | m³ |
| Porcentaje de ocupación | `%O = (Vo / Vb) × 100` | % |
| Volumen disponible | `Vd = Vb − Vo` | m³ |

> El cálculo con **parte entera (⌊·⌋)** y la comparación de las **seis orientaciones posibles**
> evitan superposiciones y salidas fuera de los límites de la bodega.

---

## ✅ Pruebas obligatorias (3.4)

Dentro de la pestaña **"Pruebas"** se ejecutan con un clic y comparan el resultado del software
contra el cálculo matemático manual:

| Prueba | Procedimiento |
|--------|---------------|
| **Prueba 1** | Cambiar las dimensiones de la bodega y verificar los cambios en el área y la capacidad. |
| **Prueba 2** | Modificar las dimensiones de las cajas y verificar la distribución tridimensional. |
| **Prueba 3** | Cambiar la cantidad de cajas y comprobar el volumen ocupado y el porcentaje de ocupación. |
| **Complemento** | Caso completo de la Evidencia 2: compara **7 magnitudes** con los valores manuales. |

### Caso de comprobación (Evidencia 2)

- Bodega: **L = 12 m, A = 8 m, H = 4 m**
- Caja: **60 × 40 × 50 cm** → 0,60 × 0,40 × 0,50 m
- **N = 1.200 cajas**

| Magnitud | Valor manual | Valor del software |
|----------|-------------:|-------------------:|
| S | 96 m² | 96 m² ✅ |
| Vb | 384 m³ | 384 m³ ✅ |
| Vc | 0,12 m³ | 0,12 m³ ✅ |
| C (orientación óptima) | 3.200 cajas | 3.200 cajas ✅ |
| Vo | 144 m³ | 144 m³ ✅ |
| %O | 37,5 % | 37,5 % ✅ |
| Vd | 240 m³ | 240 m³ ✅ |

---

## 🧊 Visualización 3D

- **Three.js** (r128) embebido en el archivo — funciona sin conexión.
- Controles: **arrastrar** para rotar, **rueda** para zoom, **botón derecho** para desplazar.
- Botones: reiniciar cámara, mostrar/ocultar paredes, rotación automática, reconstruir escena.
- Las cajas se colocan en la **rejilla de la orientación óptima** (NL × NA × NH) centrada en la
  bodega: es geométricamente imposible que se superpongan o salgan de los límites.
- Límite de render: 5.000 cajas en pantalla (el cálculo siempre usa la cantidad total).

---

## 🗂 Estructura del software

| Pestaña | Contenido |
|---------|-----------|
| **Dashboard** | Indicadores (KPI), anillo de ocupación, tabla de las 6 orientaciones, verificación paso a paso y comparación con la Evidencia 2. |
| **Configuración** | Formulario de dimensiones de bodega, cajas (cm/m) y cantidad N, con validación. |
| **Visualización 3D** | Escena interactiva con bodega, rejilla y cajas. |
| **Pruebas** | Pruebas obligatorias 1, 2, 3 + caso de la evidencia. |
| **Fórmulas** | Tabla de fórmulas y caso de comprobación manual. |

---

## 🛠 Tecnologías

- **HTML5 + CSS3 + JavaScript** (vanilla, sin build ni dependencias externas)
- **Three.js r128** (embebido) para la representación tridimensional
- **localStorage** para sesión de usuarios y persistencia de datos
- Diseño responsivo y tema oscuro estilo dashboard IoT

## 📁 Archivos del proyecto

```
bodega-inteligente-3d.html   ← Aplicación completa (un solo archivo, ~710 KB)
README.md                    ← Este archivo
```

## 🧪 Validación

El software fue probado con **48 automatizaciones en navegador real** cubriendo:
login/registro, cálculos del caso de la evidencia (7/7), validación de datos,
las 3 pruebas obligatorias, reconstrucción de la escena 3D, persistencia de sesión
y ausencia de errores de JavaScript.
