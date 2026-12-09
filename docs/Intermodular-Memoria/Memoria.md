# Entrega 1: Base de Datos — Biblioteca Intermodular
**Ciclo Formativo de Grado Superior en Desarrollo de Aplicaciones Multiplataforma (2º DAM)**  
**Curso:** 2026/2027  

**Integrantes del grupo:**
* **Integrante 1 (Usuarios y Socios):** [Alejandro] — GitHub: `@[AlejandroRobledillo]`
* **Integrante 2 (Catálogo):** [Thiago] — GitHub: `@[thiiago-de]`
* **Integrante 3 (Préstamos):** [Khaled] — GitHub: `@[kk249542]`

**Repositorio del proyecto:** https://github.com/AlejandroRobledillo/Biblioteca-Intermodular.git  

---

## 1. Parte Común: Arquitectura de Datos y Modelo Global
*(Desarrollado por todo el grupo)*

### 1.1. Resumen funcional de la base de datos
La base de datos del sistema **Biblioteca Intermodular** da soporte a la gestión de socios y personal, el catálogo bibliográfico con control individualizado de copias físicas, las categorías temáticas, las reseñas de los lectores y el ciclo de vida completo de los préstamos (`solicitado`, `activo`, `devuelto`, `retrasado` y `cancelado`).

### 1.2. Responsables de las partes comunes en Base de Datos
* **Integrante 2:** Diseño, validación (`$jsonSchema`) e integración de las colecciones comunes `categoria` y `resena`.
* **Integrante 3:** Desarrollo del script de carga inicial de datos de prueba (`seed.js`) con datos coherentes para todas las colecciones y unión del diagrama completo.
* **Todos los integrantes:** Modelado de las entidades y relaciones correspondientes a su bloque funcional para conformar el modelo E-R y relacional global.

### 1.3. Diagrama Entidad-Relación (E-R) Completo
> **[INSERTAR AQUÍ CAPTURA DEL DIAGRAMA E-R COMPLETO]**

#### Entidades y atributos principales
| Entidad       | Atributos clave                                                                                                                                                                                                              | Descripción                                                                                       |
| :------------ | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------ |
| **USUARIO**   | `id_usuario` (PK), `email` (UQ), `dni` (UQ), `num_socio` (UQ), `nombre`, `apellidos`, `password`, `fecha_nacimiento`, `telefono`, `ciudad`, `sexo`, `rol`, `imagen_perfil`, `fecha_alta`, `activo`, `sancionado_hasta`       | Almacena tanto al personal de mostrador (`admin`, `bibliotecario`) como a los lectores (`socio`). |
| **CATEGORIA** | `id_categoria` (PK), `nombre` (UQ), `descripcion`, `icono`                                                                                                                                                                   | Clasificación temática del catálogo.                                                              |
| **LIBRO**     | `id_libro` (PK), `isbn` (UQ), `id_categoria` (FK), `titulo`, `editorial`, `anio_publicacion`, `idioma`, `num_paginas`, `sinopsis`, `portada`, `novedad`, `valoracion_media`                                                  | Ficha bibliográfica de cada obra disponible en la biblioteca.                                     |
| **AUTOR**     | `id_autor` (PK), `nombre`                                                                                                                                                                                                    | Entidad conceptual para evitar atributos multivaluados en el modelo E-R (`N:M` con `LIBRO`).      |
| **EJEMPLAR**  | `codigo` (PK), `id_libro` (PK/FK), `estado`, `ubicacion`                                                                                                                                                                     | Entidad débil dependiente de `LIBRO` que representa cada copia física individual.                 |
| **RESENA**    | `id_resena` (PK), `id_usuario` (FK), `id_libro` (FK), `puntuacion`, `comentario`, `fecha`, `visible`                                                                                                                         | Valoraciones y comentarios realizados por los socios sobre libros ya devueltos.                   |
| **PRESTAMO**  | `id_prestamo` (PK), `id_usuario` (FK), `id_bibliotecario` (FK), `id_libro` (FK), `codigo_ejemplar` (FK), `fecha_solicitud`, `fecha_prestamo`, `fecha_devolucion_prevista`, `fecha_devolucion_real`, `renovaciones`, `estado` | Registro histórico y activo de las solicitudes y préstamos de ejemplares.                         |

#### Cardinalidades del modelo
* **CATEGORIA — LIBRO (`1:N`):** Una categoría agrupa varios libros (`0,N`), y cada libro pertenece a una única categoría (`1,1`). No se permite eliminar una categoría con libros asociados.
* **AUTOR — LIBRO (`N:M`):** Un autor escribe uno o varios libros (`1,N`), y un libro puede tener uno o varios autores (`1,N`).
* **LIBRO — EJEMPLAR (`1:N` - Relación de existencia):** Un libro cuenta con una o varias copias físicas (`1,N`), y cada ejemplar pertenece exclusivamente a un libro (`1,1`).
* **USUARIO — PRESTAMO (`1:N`):** Un socio realiza múltiples préstamos (`0,N`), y un bibliotecario gestiona múltiples entregas/devoluciones (`0,N`).
* **EJEMPLAR — PRESTAMO (`1:N`):** Un ejemplar físico se presta múltiples veces a lo largo del tiempo (`0,N`), pero cada préstamo afecta a un único ejemplar concreto (`1,1`).
* **USUARIO — RESENA (`1:N`) y LIBRO — RESENA (`1:N`):** Un socio puede escribir una única reseña por cada libro que haya devuelto previamente.

### 1.4. Modelo Relacional Completo (draw.io)
> ![alt text](image.png)

---

## 2. Desarrollo por Integrante

### 2.1. Bloque 1: Usuarios y Socios
*(Autor: [Nombre del Integrante 1])*

#### Modelado E-R y paso a MongoDB (`usuario`)
* **Decisión de diseño:** Se modela como colección independiente (`usuario`) ya que los lectores y el personal tienen ciclo de vida propio, credenciales de acceso y atributos de estado (`activo`, `sancionado_hasta`) que se consultan y actualizan de forma autónoma.
* **Índices únicos implementados:** `email`, `dni` y `num_socio` (con opción `sparse: true` para permitir valores nulos en administradores y bibliotecarios).
* **Validación `$jsonSchema`:** Comprobación de campos obligatorios, valores permitidos en `rol` (`admin`, `bibliotecario`, `socio`), formato regex de `email` y formato de `dni` (8 dígitos y letra sin Ñ).

> ![alt text](image-2.png)

---

### 2.2. Bloque 2: Catálogo, Categorías y Reseñas
*(Autor: [Nombre del Integrante 2])*

#### Modelado E-R y paso a MongoDB (`libro`, `categoria`, `resena`)
* **Justificación de documentos embebidos (`libro`):**
  * **Ejemplares (`ejemplares[]`):** Se embeben dentro de cada documento `libro` porque son una entidad débil que no tiene sentido fuera de su obra y siempre se consultan junto a la ficha del libro para calcular la disponibilidad en tiempo real.
  * **Autores (`autores[]`):** Se embeben como array de cadenas de texto para evitar consultas adicionales (`$lookup`) en cada listado del catálogo.
* **Justificación de colecciones referenciadas (`categoria` y `resena`):**
  * `categoria` se mantiene en colección aparte para gestionar su CRUD de forma independiente y validar que no tenga libros antes de borrarla.
  * `resena` se separa en su propia colección referenciando `id_usuario` e `id_libro` para evitar el crecimiento ilimitado del documento `libro` y facilitar la moderación desde escritorio.
* **Índices únicos implementados:** `isbn` y `ejemplares.codigo` en `libro`; `nombre` en `categoria`.

> ![alt text](image-3.png)
> ![alt text](image-4.png)
> ![alt text](image-5.png)

---

### 2.3. Bloque 3: Préstamos y Datos de Prueba
*(Autor: [Nombre del Integrante 3])*

#### Modelado E-R y paso a MongoDB (`prestamo`)
* **Justificación de referencias (`id_usuario`, `id_libro`, `codigo_ejemplar`, `id_bibliotecario`):** Los préstamos referencian al socio, al bibliotecario y al libro mediante `ObjectId` en lugar de embeberlos, ya que tanto los usuarios como los libros tienen entidad propia, evolucionan independientemente (sanciones, cambios de estado de ejemplares) y necesitan ser consultados tanto desde el historial del socio como desde el panel de administración.
* **Validación `$jsonSchema`:** Control de campos obligatorios y restricción de `estado` a los valores del ciclo de vida (`solicitado`, `activo`, `devuelto`, `retrasado`, `cancelado`).
* **Script de datos de prueba (`seed.js`):** Población inicial en MongoDB Atlas con usuarios de los tres roles (incluyendo un socio sancionado), categorías, libros con ejemplares en distintos estados (`disponible`, `prestado`, `reservado`, `deteriorado`), préstamos en diferentes fases y reseñas asociadas a libros devueltos.

> ![alt text](image-6.png)

---

## 3. División del Trabajo

| Tarea / Entregable                                                                                               | Responsable          | Estado     |
| :--------------------------------------------------------------------------------------------------------------- | :------------------- | :--------- |
| Entidad y colección `usuario`, índices únicos (`email`, `dni`, `num_socio`) y `$jsonSchema`                      | Integrante 1         | Completado |
| Entidad y colección `libro` (ejemplares embebidos), índices únicos (`isbn`, `ejemplares.codigo`) y `$jsonSchema` | Integrante 2         | Completado |
| Colecciones comunes `categoria` y `resena` con sus validaciones                                                  | Integrante 2         | Completado |
| Entidad y colección `prestamo` (referencias) y `$jsonSchema`                                                     | Integrante 3         | Completado |
| Script de datos de prueba (`seed.js`) y carga en MongoDB Atlas                                                   | Integrante 3         | Completado |
| Diagrama E-R completo y Modelo Relacional en draw.io                                                             | Todos (según bloque) | Completado |
| Redacción y maquetación de la documentación de entrega                                                           | Todos (según bloque) | Completado |
