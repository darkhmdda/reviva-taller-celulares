<div align="center">

<img src="docs/readme/banner.svg" alt="Reviva: Taller de Celulares. Tu taller de celulares bajo control, de la recepción a la entrega." width="100%">

<br>

[![Descargar el proyecto](https://img.shields.io/badge/Descargar-ZIP%20del%20proyecto-FC6608?style=for-the-badge&logo=github&logoColor=white&labelColor=111512)](https://github.com/darkhmdda/reviva-taller-celulares/archive/refs/heads/main.zip)
[![Instalar en 3 pasos](https://img.shields.io/badge/Instalar-en%203%20pasos-87C24E?style=for-the-badge&labelColor=111512)](#instalacion)

[![Licencia](https://img.shields.io/badge/licencia-por%20definir-465347?style=flat-square&labelColor=111512)](#licencia)
[![Python 3](https://img.shields.io/badge/Python-3-D87932?style=flat-square&logo=python&logoColor=white&labelColor=111512)](requirements.txt)
[![Flask 3](https://img.shields.io/badge/Flask-3-F0A04B?style=flat-square&logo=flask&logoColor=white&labelColor=111512)](requirements.txt)
[![MySQL / MariaDB](https://img.shields.io/badge/MySQL%20%2F%20MariaDB-XAMPP-91A477?style=flat-square&logo=mariadb&logoColor=white&labelColor=111512)](LEEME_XAMPP.md)
[![SQLite](https://img.shields.io/badge/SQLite-alternativa-526B4D?style=flat-square&logo=sqlite&logoColor=white&labelColor=111512)](database/schema.sql)
[![Pruebas](https://img.shields.io/badge/pruebas-36%20autom%C3%A1ticas-87C24E?style=flat-square&labelColor=111512)](tests)

**Sistema web para la recepción, el diagnóstico, el seguimiento y la entrega de reparaciones de celulares.**<br>
Cada equipo entra con folio, checklist, fotos y patrón de desbloqueo; avanza por un tablero Kanban,
y el cliente lo sigue desde su propio celular con el QR de su ticket, donde aprueba el presupuesto y deja su reseña.

</div>

<img src="docs/readme/separador.svg" alt="" width="100%">

## 📸 Vitrina

<p align="center">
  <img src="docs/readme/vitrina.webp" alt="Tablero Kanban de Reviva en una ventana de escritorio, con la pantalla de finanzas detrás y dos teléfonos que muestran el portal de seguimiento del cliente" width="100%">
</p>

<img src="docs/readme/separador.svg" alt="" width="100%">

## ✨ Lo que lo hace especial

<table>
<tr>
<td width="50%" valign="top">

### 🗂️ Tablero Kanban con semáforo
Cinco columnas, de **Recibido** a **Entregado**. Cada tarjeta avisa si la fecha prometida
ya venció, es hoy o es mañana, si la orden lleva **3 días sin moverse** y cuánto debe el cliente.

</td>
<td width="50%" valign="top">

### 📲 Portal del cliente con QR
El ticket trae un QR con un enlace firmado (HMAC). Desde ahí el cliente ve el avance,
**autoriza o rechaza el presupuesto**, consulta su garantía y califica el servicio.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🧾 Recepción a prueba de reclamos
Checklist del estado físico, **patrón de desbloqueo de 9 puntos** o PIN y hasta 8 fotos
por orden. Si el IMEI tiene una garantía vigente, la app lo avisa al recibir el equipo.

</td>
<td width="50%" valign="top">

### 💬 Mensajes de WhatsApp en un clic
Un mensaje listo para cada etapa, con variables como `{nombre}`, `{folio}`, `{enlace}`
o `{saldo}`. El administrador edita los textos y el botón abre la conversación con el cliente.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🖨️ PDF listos para imprimir
Ticket de **80 mm** para impresora térmica con QR, etiqueta de **50 × 30 mm** para pegar
en el equipo y recibo con todos los pagos, anticipos y el saldo pendiente.

</td>
<td width="50%" valign="top">

### 🛡️ Reglas que cuida la propia base
**13 triggers**: los estados avanzan en orden, no se repara sin presupuesto aprobado,
un pago no supera el total y la bitácora no se puede editar.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 📊 Cortes financieros
Ingresos, costo de refacciones, ganancia, margen y ticket promedio por periodo, con una
gráfica que el servidor dibuja en SVG sin librerías. Se exporta a CSV.

</td>
<td width="50%" valign="top">

### 📦 Inventario que se descuenta solo
Al aprobarse el presupuesto se descuenta la refacción **una sola vez**. El tablero
avisa cuando hay piezas por debajo del stock mínimo.

</td>
</tr>
</table>

<img src="docs/readme/separador.svg" alt="" width="100%">

## 🔁 Del mostrador al celular del cliente

<p align="center">
  <img src="docs/readme/portal-cliente.webp" alt="Ticket de recepción con código QR y dos teléfonos con el portal del cliente: uno para autorizar el presupuesto y otro con la garantía vigente y la reseña" width="100%">
</p>

1. **Recepción.** Se imprime el ticket con el folio (por ejemplo `TC-20261214-0001`) y un QR.
2. **Diagnóstico.** El técnico captura el presupuesto y el cliente lo autoriza o lo rechaza desde el enlace, sin ir al local.
3. **Entrega.** El portal muestra la garantía y sus días restantes, y el cliente deja de 1 a 5 estrellas.

> Sin el QR, el cliente entra a `/consulta` con su folio y solo ve el avance. Para ver el presupuesto
> confirma los últimos 4 dígitos de su teléfono, con un límite de intentos.

<img src="docs/readme/separador.svg" alt="" width="100%">

## 🧩 Qué puedes hacer y con qué se integra

| Área | Qué resuelve |
| :-- | :-- |
| **Recepción** | Alta del cliente y del equipo, folio diario, checklist, patrón o PIN, fotos |
| **Tablero** | Kanban por estado, filtro en vivo, semáforo, botón de siguiente etapa |
| **Órdenes** | Búsqueda sin importar acentos, filtros por estado, presupuesto, técnico y fechas, exportación a CSV |
| **Portal** | Seguimiento, aprobación del presupuesto, garantía y reseña. Para el cliente, sin cuenta |
| **Administración** | Finanzas, mensajes de WhatsApp, respaldos y usuarios. Solo para el administrador |

| Se integra con | Cómo |
| :-- | :-- |
| 🐬 **MySQL / MariaDB (XAMPP)** | Motor por defecto. Al arrancar crea la base `taller_celulares` y la puedes revisar en vivo en phpMyAdmin. |
| 🪶 **SQLite** | Alternativa con `DB_ENGINE=sqlite`, con respaldo automático diario. |
| 💬 **WhatsApp** | Enlaces `wa.me` con el mensaje de la etapa ya escrito. No requiere ninguna API. |
| 🖨️ **Impresora térmica** | Ticket de 80 mm y etiqueta de 50 × 30 mm en PDF. |
| 📑 **Hojas de cálculo** | CSV en UTF-8 con BOM, para que los acentos se vean bien, y protegido contra fórmulas inyectadas. |
| 🌐 **Red local** | `HOST=0.0.0.0` para usarlo desde otros equipos del taller. |

<details>
<summary><b>📋 Lista completa de funciones</b></summary>

<br>

**Recepción y órdenes**
- Folio automático por día (`TC-AAAAMMDD-0001`).
- Validación de teléfono (10 dígitos o más) e IMEI (de 14 a 16 dígitos). Si el cliente o el IMEI ya existen, se reutilizan.
- Checklist: pantalla estrellada, tapa rota, equipo mojado y sin bandeja SIM, más observaciones.
- Patrón de desbloqueo de 9 puntos (con mouse, pantalla táctil o lápiz) o PIN.
- Hasta 8 fotos por orden, que se guardan siempre como un JPEG nuevo de 1400 px como máximo.
- Aviso automático si el equipo tiene una garantía vigente de una reparación anterior.
- Asignación a un técnico. El técnico también puede tomar una orden sin asignar.
- Notas internas y una bitácora que registra quién hizo qué y cuándo.

**Diagnóstico, presupuesto y pagos**
- Diagnóstico, refacción del inventario, mano de obra y días de garantía (30 por defecto).
- Presupuesto **Pendiente / Aprobado / Rechazado**. Si se rechaza, el equipo se devuelve sin reparar y sin garantía.
- Pagos en tres tipos (anticipo, abono y pago final) y tres métodos (efectivo, tarjeta y transferencia); nunca superan el total.
- No se entrega con saldo pendiente, salvo que el administrador lo autorice, y queda anotado en la bitácora.
- Fecha prometida de entrega con semáforo (vencida, hoy, mañana o en N días).

**Portal del cliente**
- Línea de avance con las 5 etapas.
- Enlace firmado con HMAC. Sin él, se confirma con los últimos dígitos del teléfono (máximo 5 intentos en 10 minutos).
- Aprobación o rechazo del presupuesto, con registro en la bitácora como «Cliente (portal)».
- Garantía con fecha de vencimiento y días restantes.
- Reseña de 1 a 5 estrellas con comentario, solo cuando el equipo ya se entregó.

**Inventario y garantías**
- Refacciones por categoría (batería, centro de carga, pantalla y otro) con costo del proveedor y precio de venta.
- Alerta de stock bajo en el tablero y alta, edición y baja de refacciones (solo el administrador).
- Historial de reparaciones y garantías por IMEI.

**Administración**
- Cortes financieros con atajos (hoy, últimos 7 días, este mes, mes anterior y este año), gráfica por día, semana o mes, desglose por técnico y por refacción, y equipos y fallas más frecuentes.
- Resumen de reseñas con promedio y distribución por estrellas.
- Editor de mensajes de WhatsApp por etapa, con opción para restablecer el texto original.
- Respaldo: copia diaria automática al arrancar (conserva 14) y descarga de la base en SQLite; exportación a CSV o ZIP de órdenes, clientes, inventario, reseñas y bitácora; ZIP con las fotos.
- Usuarios con rol de **Administrador** o **Técnico**, activación y desactivación, y protección para que siempre quede un administrador activo.

**Seguridad y comodidad**
- Contraseñas con hash, sesión que expira por inactividad (30 minutos por defecto) y aviso si sigues usando la contraseña inicial.
- Límite de intentos de inicio de sesión por correo y por IP.
- Token CSRF en los formularios y cabeceras de seguridad (CSP, `X-Frame-Options` y `nosniff`).
- El técnico solo ve sus órdenes y las que no tienen técnico.
- Modo oscuro y modo claro, que se recuerdan en cada navegador, y diseño adaptado a celular.

**Base de datos**
- 14 tablas, 9 vistas, 13 triggers, 6 procedimientos almacenados y 1 función (MySQL).
- El mismo esquema para SQLite en [`database/schema.sql`](database/schema.sql).

</details>

<img src="docs/readme/separador.svg" alt="" width="100%">

<a id="instalacion"></a>

## 🚀 Instalación

<table>
<tr>
<td width="80" align="center" valign="middle"><b>1️⃣</b></td>
<td>

**Descarga.** [Descarga el ZIP](https://github.com/darkhmdda/reviva-taller-celulares/archive/refs/heads/main.zip)
y descomprímelo en una carpeta. Necesitas **Python 3** y **XAMPP**.

</td>
</tr>
<tr>
<td width="80" align="center" valign="middle"><b>2️⃣</b></td>
<td>

**Enciende MySQL.** Abre el panel de XAMPP y pulsa **Start** en **MySQL**
(y en **Apache** si quieres usar phpMyAdmin).

</td>
</tr>
<tr>
<td width="80" align="center" valign="middle"><b>3️⃣</b></td>
<td>

**Arranca Reviva.** Haz doble clic en **`iniciar_mysql.bat`**: crea el entorno, instala las dependencias
y arranca la app. Ábrela en **http://127.0.0.1:5000**.

</td>
</tr>
</table>

La primera vez entra con **`admin@taller.local`** y la contraseña **`admin123`**. La app te pedirá cambiarla
desde **Mi cuenta**. Para usarla desde otros equipos de la misma red: `set HOST=0.0.0.0`, luego
`python app.py`, y los demás entran a `http://IP-DE-ESTE-EQUIPO:5000`.

Más detalles en [`LEEME_XAMPP.md`](LEEME_XAMPP.md).

<details>
<summary><b>🛠️ Desarrollo</b></summary>

<br>

```bash
python -m venv venv
source venv/bin/activate        # en Windows: venv\Scripts\activate
pip install -r requirements.txt

# Opción rápida, sin servidor de base de datos
DB_ENGINE=sqlite python app.py
# en cmd de Windows: set DB_ENGINE=sqlite
#                    python app.py

# Pruebas automáticas (usan una base SQLite temporal)
python -m unittest discover -s tests -v
```

**Variables de entorno**

| Variable | Para qué sirve · valor por defecto |
| :-- | :-- |
| `DB_ENGINE` | `mysql` o `sqlite` · por defecto `mysql` |
| `MYSQL_HOST`, `MYSQL_PORT` | Servidor MySQL/MariaDB · `127.0.0.1` y `3306` |
| `MYSQL_USER`, `MYSQL_PASSWORD` | Credenciales · `root` y contraseña vacía, como en XAMPP |
| `MYSQL_DB` | Nombre de la base · `taller_celulares` |
| `SECRET_KEY` | Firma de sesiones y enlaces del portal · si falta, se genera en `database/.secret_key` |
| `SESSION_MINUTOS` | Minutos de inactividad antes de cerrar la sesión · `30` |
| `BASE_URL` | Dominio para los QR y los mensajes de WhatsApp · por defecto, el del navegador |
| `HOST` | `0.0.0.0` para abrirlo a la red local · `127.0.0.1` |
| `FLASK_DEBUG` | Recarga automática · activa solo en local |

**Estructura**

| Ruta | Contenido |
| :-- | :-- |
| [`app.py`](app.py) | Rutas, reglas de negocio, PDF, WhatsApp y respaldos |
| [`db_mysql.py`](db_mysql.py) | Conector MySQL con la misma interfaz que `sqlite3` |
| [`database/`](database) | Esquema completo para MySQL y SQLite |
| [`templates/`](templates) · [`static/`](static) | Pantallas Jinja2, estilos y JavaScript |
| [`tests/`](tests) | Pruebas del flujo completo y de la capa MySQL |
| [`pruebas_mysql.sql`](pruebas_mysql.sql) | Pruebas de triggers y procedimientos para phpMyAdmin |
| [`migrar_a_mysql.py`](migrar_a_mysql.py) | Pasa los datos de SQLite a MySQL |

La arquitectura está explicada en [`docs/ARQUITECTURA.md`](docs/ARQUITECTURA.md).

</details>

<img src="docs/readme/separador.svg" alt="" width="100%">

## 🎨 Identidad visual

<table>
<tr>
<td width="45%" align="center" valign="middle">
  <img src="docs/readme/imagotipo.png" alt="Imagotipo de Reviva: una mano que sale de un celular roto dentro de un aro naranja" width="230">
</td>
<td width="55%" valign="middle">

Una mano que **sale de un celular roto**, dentro de un aro naranja: el equipo que llega «muerto»
al taller y vuelve a la vida. El nombre se escribe con **RE** en naranja y **VIVA** en verde.
La interfaz usa tonos de la misma familia sobre un fondo verde muy oscuro, con un modo claro opcional.


</td>
</tr>
</table>

<p align="center">
  <img src="docs/readme/paleta.svg" alt="Paleta: Naranja Reviva #FC6608, Verde Reviva #87C24E, Acento #D87932, Acento claro #F0A04B, Verde salvia #91A477, Fondo #111512 y Texto #F1F0E7" width="100%">
</p>

| Archivo | Uso |
| :-- | :-- |
| [`imagotipo_520.png`](static/img/imagotipo_520.png) | Logo completo con el lema |
| [`logotipo_reviva.png`](static/img/logotipo_reviva.png) | Solo el nombre |
| [`isotipo_192.png`](static/img/isotipo_192.png) · [`isotipo_96.png`](static/img/isotipo_96.png) | Ícono de la barra superior |
| [`isotipo_ticket.png`](static/img/isotipo_ticket.png) | Ícono impreso en el ticket y el recibo |
| [`favicon.ico`](static/img/favicon.ico) · [`apple-touch-icon.png`](static/img/apple-touch-icon.png) | Pestaña del navegador y acceso directo |

<a id="licencia"></a>

## 📄 Licencia

Este repositorio todavía **no incluye un archivo de licencia**. Mientras no se agregue uno, el código no
concede permisos de uso, copia ni modificación más allá de consultarlo en GitHub.

Proyecto del examen final de **Base de Datos II**, **Ingeniería de Software I** y **Teleprocesos y Redes**.

<img src="docs/readme/separador.svg" alt="" width="100%">

<div align="center">

<img src="static/img/isotipo_96.png" alt="Reviva" width="56">

**Reviva** · *Aquí ningún celular se queda en el cementerio.* 🧟📱

<sub>Las capturas usan datos de demostración inventados: personas, teléfonos, IMEI, marcas y modelos de celular, y fotos generadas con código.</sub>

</div>
