# NEXTURA · Guía para recorrer el código

**Marco Antonio Fritz Díaz** · Edición de demostración multiempresa

Si quieres **instalar** NEXTURA, ve a [Instalación local](#instalación-local). Si quieres **entender cómo funciona**, sigue los pasos desde aquí. Para leer el código no necesitas instalar dependencias, crear una cuenta ni conectar la base de datos.

## Antes de empezar

1. Extrae NEXTURA_Fuentes.zip. Si lo descargaste dentro de NEXTURA-main.zip, extrae también el ZIP interior. Abre la carpeta NEXTURA que contiene backend, frontend y preparar.cjs.
2. En Visual Studio Code elige **Archivo → Abrir carpeta** y selecciona esa carpeta NEXTURA.
3. Para abrir un archivo pulsa **Ctrl+P**, pega su ruta y presiona Enter. Al abrirlo, usa **Ctrl+F** para buscar un texto solo dentro de ese archivo. Con **Ctrl+G** puedes ir directamente a la línea indicada en esta edición.

**Un ejemplo antes del recorrido.** Abre el archivo [frontend/src/App.jsx](frontend/src/App.jsx). Con App.jsx abierto, pulsa Ctrl+F y escribe `/api/registro-empresa`. Si primero encuentras un comentario, pulsa Enter hasta ver `fetch('/api/registro-empresa'`. La palabra fetch indica que el navegador envía una solicitud al servidor. **No busques una carpeta llamada api.** Esa dirección es el nombre con que el navegador pide una operación. Más abajo verás en qué archivo la recibe Express.

| Si ves esto | Cómo leerlo |
|---|---|
| `frontend/src/App.jsx` | Archivo dentro de dos carpetas. Ábrelo con Ctrl+P. |
| `/api/registro-empresa` | Dirección HTTP. Busca el texto dentro del archivo con Ctrl+F. |
| `./retencionDemo36.mjs` | Archivo vecino al que hace la importación. Dos puntos en lugar de uno indican subir una carpeta. |
| `altaDemo(...)` | Es una llamada a una función. Busca su definición en el mismo archivo o sigue la importación de arriba. |
| `tbl_empresas` | Tabla de MySQL. Para consultar sus columnas abre database/01_demo.sql y busca ese nombre. |

**Mapa para elegir el recorrido** · [Todos los módulos](MAPA.md) · [Índice HTTP](API.md) · [Python](#motores-python) · [OpenAI](#openai-y-luna) · [Mercado Pago](#mercado-pago) · [Pruebas](#comprobaciones)

Si estás preparando una instalación permanente, distingue el registro normal de empresa de la política de prueba. En la producción descrita por el autor se retiraron las confirmaciones. La copia que estás leyendo conserva las dos. Antes de distribuir una variante permanente comprueba el formulario, las validaciones, la consulta de acceso y el ciclo de borrado en conjunto. Quitar solo el aviso puede dejar una cuenta que vence sin advertencia.

## Recorrido 1 · De la pantalla al servidor

**¿Cómo llega el administrador a quedar asociado a su empresa?**

**1. Abre [frontend/src/components/javascript_xml/RegistroPage.jsx](frontend/src/components/javascript_xml/RegistroPage.jsx).** Dentro de este archivo busca `await onRegistrar({` (línea 473).

El formulario entrega dos grupos de datos y las confirmaciones de la demo. onRegistrar es una función que recibió de su componente padre. Para identificar quién la entrega, pasa al siguiente archivo.

**2. Abre [frontend/src/App.jsx](frontend/src/App.jsx).** Dentro de este archivo busca `onRegistrar={handleRegistrar}` (línea 312).

A la izquierda está el nombre que recibe el formulario. A la derecha está la función que ejecutará React al aceptar los datos.

**3. Sigue en App.jsx.** Dentro de este archivo busca `const handleRegistrar` (línea 169).

Desde aquí lee unas líneas hacia abajo. Busca dentro de esta misma función la llamada fetch.

**4. Sigue en App.jsx.** Dentro de este archivo busca `fetch('/api/registro-empresa'` (línea 178).

Detente en la dirección entre comillas. Es el destino HTTP, no una carpeta llamada api. POST envía información y JSON.stringify(datos) convierte los datos en texto para el viaje. Ahora vamos al servidor que recibe ese envío.

**5. Abre [backend/server/server.js](backend/server/server.js).** Dentro de este archivo busca `registrarAltaDemo(app, db` (línea 261).

Aquí se conecta la ruta a Express durante el arranque. Fíjate en validar: registro. Significa que la función llamada registro se entrega al siguiente archivo bajo el nombre validar.

**6. Sigue en server.js.** Dentro de este archivo busca `function registro(datos)` (línea 126).

Localiza los datos de empresa y administrador. Se revisan, entre otros, el RUT, el correo y la contraseña. El resultado se agrupa en e y a. Regresa ahora al recorrido de la petición.

**7. Abre [backend/javascript_module/registroDemo.mjs](backend/javascript_module/registroDemo.mjs).** Dentro de este archivo busca `app.post(` (línea 220).

Debajo verás la misma dirección que usaba fetch. Cuando llega una petición, req.body contiene los datos que envió React. Antes del alta se limita el número de intentos.

**8. Sigue en registroDemo.mjs.** Dentro de este archivo busca `await altaDemo(db, req.body` (línea 257).

El controlador pasa el formulario y las funciones de validación a altaDemo. La definición está más arriba en este mismo archivo.

**9. Sigue en registroDemo.mjs.** Dentro de este archivo busca `if (datos?.aceptaPoliticaDemo36` (línea 42).

En esta edición de prueba se piden dos confirmaciones. Una informa del vencimiento y la otra pide trabajar con datos ficticios. Deja los archivos confidenciales fuera de la demo. En una instalación permanente hay que revisar también el bloqueo y la limpieza antes de quitar estos avisos.

**10. Sigue en registroDemo.mjs.** Dentro de este archivo busca `const { e, a } = validar(datos)` (línea 59).

Ahora reconoces la función que llegó desde server.js. e contiene los datos comerciales y a los del administrador. La contraseña se transforma antes de guardarse.

**11. Sigue en registroDemo.mjs.** Dentro de este archivo busca `await c.beginTransaction()` (línea 67).

Aquí comienzan las escrituras que deben completarse juntas. Los controles siguientes revisan cupos, plan, ubicación y RUT. Si ves FOR UPDATE, se reserva la fila mientras se toma una decisión para que dos solicitudes simultáneas no se adelanten entre sí.

**12. Sigue en registroDemo.mjs.** Dentro de este archivo busca `const id = emp.insertId` (línea 145).

Imagina que la empresa recibió el número 42. Unas líneas más abajo, el primer valor del INSERT de tbl_usuarios será 42. Ahí se establece a qué empresa pertenece la cuenta administradora.

**13. Sigue en registroDemo.mjs.** Dentro de este archivo busca `[admin.insertId, id]` (línea 162).

Si el usuario recibió el número 107, la fila de seguridad guardará 107 como usuario y 42 como empresa. El perfil permite administrar, pero el buzón todavía debe verificarse. El administrador necesita recordar su contraseña y conservar acceso a su propio correo, que puede diferir del correo de contacto comercial.

**14. Sigue en registroDemo.mjs.** Dentro de este archivo busca `await c.commit()` (línea 192).

La empresa, su administrador, la seguridad y la vigencia ya se pueden confirmar juntos. Si algo falla antes de confirmar, el bloque catch llama a rollback. Una empresa registrada todavía debe iniciar sesión.

## Recorrido 2 · Los dos plazos y el costo de almacenar pruebas

**¿Cuándo se corta el acceso y cuándo se liberan los archivos?**

**1. Abre [backend/javascript_module/registroDemo.mjs](backend/javascript_module/registroDemo.mjs).** Dentro de este archivo busca `dias = diasDemo(env)` (línea 60).

Para averiguar de dónde viene, ve al comienzo de este mismo archivo. El import apunta a ./accesosDemo.mjs. El punto significa que ambos archivos comparten carpeta.

**2. Abre [backend/javascript_module/accesosDemo.mjs](backend/javascript_module/accesosDemo.mjs).** Dentro de este archivo busca `export function diasDemo` (línea 17).

Si no se configura NEXTURA_DEMO_DIAS se utilizan siete días. Este número sirve para la fecha heredada de tbl_pay. No es el reloj de 24 horas de la prueba.

**3. Abre [backend/javascript_module/registroDemo.mjs](backend/javascript_module/registroDemo.mjs).** Dentro de este archivo busca `await altaRetencion36(c, id)` (línea 186).

El alta envía la conexión y el identificador de la empresa. La línea siguiente obtiene la fecha que verá el cliente. Para leer el cálculo, sigue el import de retencionDemo36.mjs.

**4. Abre [backend/javascript_module/retencionDemo36.mjs](backend/javascript_module/retencionDemo36.mjs).** Dentro de este archivo busca `INTERVAL 24 HOUR` (línea 82).

El reloj de MySQL suma 24 horas al instante de registro. Si empiezas el lunes a las 18:15 UTC, el vencimiento será el martes a las 18:15 UTC. Ni la medianoche ni el primer login reinician el plazo.

**5. Abre [backend/javascript_module/accesosDemo.mjs](backend/javascript_module/accesosDemo.mjs).** Dentro de este archivo busca `export function accesosDemoSQL` (línea 13).

Lee la condición sobre vence_en. Si la prueba venció o dejó de estar activa, la consulta descarta ese acceso aunque tbl_pay tenga una fecha posterior.

**6. Abre [backend/javascript_module/retencionDemo36.mjs](backend/javascript_module/retencionDemo36.mjs).** Dentro de este archivo busca `export async function iniciarRetencion36` (línea 416).

En este archivo busca también if (!activa). En la plantilla local el borrado automático está apagado. El registro del plazo y el bloqueo pueden seguir funcionando. La demo pública exige las condiciones de aislamiento y limpieza indicadas más adelante.

**7. Sigue en retencionDemo36.mjs.** Dentro de este archivo busca `await borrarObjetos36(client` (línea 507).

Cuando la limpieza está habilitada, primero se retiran los objetos de R2. Más abajo, borrarFilas36 elimina los registros de MySQL. Si el proveedor falla, el proceso puede tardar más que el vencimiento. El objetivo es limitar la acumulación de archivos y el gasto por pruebas abandonadas. No garantiza costo cero.

## Recorrido 3 · Primer acceso del administrador

**¿Qué cambia entre guardar un correo y comprobarlo?**

**1. Abre [frontend/src/components/javascript_xml/AccesoDocumental.jsx](frontend/src/components/javascript_xml/AccesoDocumental.jsx).** Dentro de este archivo busca `await post('/api/login',` (línea 94).

El usuario envía correo y contraseña. Ahora busca cómo el servidor los relaciona con una empresa y si el acceso sigue vigente.

**2. Abre [backend/javascript/AuthCorreo.js](backend/javascript/AuthCorreo.js).** Dentro de este archivo busca `const USUARIO =` (línea 47).

Sigue las relaciones entre tbl_usuarios, tbl_empresas y tbl_pay. El servidor verifica la asociación registrada y las condiciones de acceso. Un RUT válido por sí solo no acredita una relación laboral.

**3. Abre [frontend/src/components/javascript_xml/AccesoDocumental.jsx](frontend/src/components/javascript_xml/AccesoDocumental.jsx).** Dentro de este archivo busca `await post('/api/login/verificar'` (línea 128).

La segunda solicitud envía el código temporal del desafío de acceso. En esta pantalla conviene distinguirlo de la contraseña permanente.

**4. Abre [backend/javascript/AuthCorreo.js](backend/javascript/AuthCorreo.js).** Dentro de este archivo busca `await otp.verificar(` (línea 243).

El servicio de OTP comprueba el desafío. Localiza a continuación correo_verificado=1. Solo tras la comprobación se marca el buzón como verificado.

**5. Abre [backend/javascript/portalDocumental.js](backend/javascript/portalDocumental.js).** Dentro de este archivo busca `await exigirVigencia36(` (línea 95).

Cada operación protegida que pasa por esta comprobación debe seguir autorizada. Dejar abierta una pestaña no prolonga la prueba.

## Recorrido 4 · Cargar y comparar sin perder el original

**¿Qué ocurre entre elegir un ZIP, revisarlo y guardar una versión?**

**1. Abre [frontend/src/components/javascript_xml/ImportarZip.jsx](frontend/src/components/javascript_xml/ImportarZip.jsx).** Dentro de este archivo busca `async function start(file)` (línea 65).

Se pide analizar el contenido antes de importarlo. Dentro de esa función verás el texto /api/documental/zip/analizar.

**2. Abre [backend/javascript/exploradorDocumental.js](backend/javascript/exploradorDocumental.js).** Dentro de este archivo busca `'/api/documental/zip/analizar'` (línea 613).

La ruta recibe el archivo para inspeccionarlo. Distingue el tamaño de descarga del espacio que pueden ocupar sus entradas descomprimidas.

**3. Abre [frontend/src/components/javascript_xml/ImportarZip.jsx](frontend/src/components/javascript_xml/ImportarZip.jsx).** Dentro de este archivo busca `async function importar()` (línea 129).

Después de confirmar, el cliente solicita la importación y consulta el progreso. Si la carga se interrumpe, revisa el estado antes de repetirla.

**4. Abre [backend/javascript/exploradorDocumental.js](backend/javascript/exploradorDocumental.js).** Dentro de este archivo busca `'/api/documental/zip/importar'` (línea 1147).

Sigue la operación desde el servidor. Para entender la separación entre base y almacenamiento, abre backend/javascript/reservasAlmacenamiento.js y después backend/javascript/reconciliacionR2.js. Lee el comentario inicial de cada uno.

**5. Abre [frontend/src/components/javascript_xml/Comparacion14.jsx](frontend/src/components/javascript_xml/Comparacion14.jsx).** Dentro de este archivo busca `function compareAsync` (línea 48).

El navegador delega el cálculo a un worker. Un worker es un hilo separado que permite seguir usando la interfaz mientras se compara el contenido.

**6. Abre [frontend/src/components/javascript_module/worker21.mjs](frontend/src/components/javascript_module/worker21.mjs).** Dentro de este archivo busca `self.onmessage` (línea 11).

El hilo recibe los textos y devuelve las diferencias por contenido y por líneas. En la primera importación verás que ambos cálculos vienen de diff21.mjs.

**7. Abre [frontend/src/components/javascript_xml/Comparacion14.jsx](frontend/src/components/javascript_xml/Comparacion14.jsx).** Dentro de este archivo busca `async function guardarFusion` (línea 311).

El resultado local llega aquí cuando se decide guardarlo. Dentro de esta función encuentra /api/documental/carga. Esa dirección te lleva otra vez al servidor.

**8. Abre [backend/javascript/exploradorDocumental.js](backend/javascript/exploradorDocumental.js).** Dentro de este archivo busca `'/api/documental/carga'` (línea 1481).

Aquí se recibe la carga. Distingue el documento lógico de cada revisión y del objeto físico que conserva sus bytes.

## Recorrido 5 · Seguir una consulta desde React hasta Python y OpenAI

**¿Qué parte se ejecuta en el navegador, qué parte se ejecuta localmente en el servidor y qué información puede salir a un servicio externo?**

**1. Abre [frontend/src/components/javascript_xml/BusquedaLuna33.jsx](frontend/src/components/javascript_xml/BusquedaLuna33.jsx).** Dentro de este archivo busca `const created = await request(API` (línea 105).

La consulta inicia un trabajo. Busca arriba const API para ver su dirección y observa cómo el identificador se usa después para consultar el avance.

**2. Abre [backend/javascript_module/lunaBusqueda33.mjs](backend/javascript_module/lunaBusqueda33.mjs).** Dentro de este archivo busca `export async function extraerTexto` (línea 321).

El servidor prepara un archivo temporal. La variable motor apunta al script de Python. Al leer new URL, interpreta la ruta como relativa al módulo de Node.

**3. Sigue en lunaBusqueda33.mjs.** Dentro de este archivo busca `await run(cmd,` (línea 337).

La lista de argumentos incluye el script, la ruta temporal y la extensión. stdout es el texto que Python devuelve a Node.

**4. Abre [backend/python/lunaTexto33.py](backend/python/lunaTexto33.py).** Dentro de este archivo busca `result = extract(sys.argv` (línea 298).

Los dos argumentos llegan aquí como sys.argv[1] y sys.argv[2]. Busca def extract en este mismo archivo para ver cómo se decide el lector según la extensión. Al final se imprime JSON.

**5. Abre [backend/javascript_module/lunaBusqueda33.mjs](backend/javascript_module/lunaBusqueda33.mjs).** Dentro de este archivo busca `async function embed(` (línea 454).

Aquí se piden representaciones numéricas del texto para comparar su significado. El servicio que hace la petición externa se encuentra en el siguiente archivo.

**6. Abre [backend/javascript_module/lunaProveedor.mjs](backend/javascript_module/lunaProveedor.mjs).** Dentro de este archivo busca `const r = await fetcher(` (línea 56).

La URL de OpenAI es externa. Revisa la autorización, el cuerpo de la solicitud y la señal de cancelación. Nunca incluyas la clave en React ni la muestres al grabar.

**7. Abre [backend/javascript_module/GestorConocimiento.mjs](backend/javascript_module/GestorConocimiento.mjs).** Dentro de este archivo busca `'/api/conocimiento/consultar'` (línea 479).

Para ver otro uso del proveedor, localiza dentro del controlador las llamadas a embeddings y responses. La primera ayuda a seleccionar contexto y la segunda redacta la respuesta.

**8. Abre [backend/javascript/exploradorDocumental.js](backend/javascript/exploradorDocumental.js).** Dentro de este archivo busca `app.use('/api/documental/luna25'` (línea 273).

La respuesta 403 explica por qué, aunque existan scripts de edición DOCX, el servidor demo no habilita ese recorrido. El asesor de lectura sigue otra ruta.

## Recorrido 6 · Mercado Pago en la edición anterior

**¿Por qué el código incluye órdenes de pago si esta demo se registra sin pagar?**

**1. Abre [backend/server/server.js](backend/server/server.js).** Dentro de este archivo busca `app.all(` (línea 203).

Lee la lista que aparece debajo. Las rutas de compra responden 410 en esta edición. Cambiar la credencial de pago no quita el bloqueo.

**2. Abre [frontend/src/components/javascript_xml/Planes.jsx](frontend/src/components/javascript_xml/Planes.jsx).** Dentro de este archivo busca `/api/comercial/cotizacion` (línea 26).

Esta pantalla histórica pedía una cotización. Para saber cómo se creaba la orden debes abrir el servidor antiguo del siguiente paso, sin arrancarlo.

**3. Abre [subida/javascript/server.js](subida/javascript/server.js).** Dentro de este archivo busca `'/api/crear-preferencia'` (línea 678).

Observa la validación del plan y la referencia. El nombre de la ruta local puede confundir. El código externo realmente trabaja con órdenes.

**4. Sigue en server.js.** Dentro de este archivo busca `async function generar(i)` (línea 560).

Dentro de esta función busca /v1/orders. La solicitud utiliza la referencia de la operación para que un reintento pueda identificarse.

**5. Abre [frontend/src/components/javascript_xml/PagoSeguro14.jsx](frontend/src/components/javascript_xml/PagoSeguro14.jsx).** Dentro de este archivo busca `encodeURIComponent(ref)` (línea 66).

La pantalla pregunta por el estado de la referencia. Volver desde la página de pago no basta para conceder acceso.

**6. Abre [subida/javascript/server.js](subida/javascript/server.js).** Dentro de este archivo busca `async function confirmar(i, o)` (línea 482).

El servidor valida el resultado antes de actualizar la base. Busca también res.sendStatus(204) en este archivo. El webhook histórico solo acusa recibo. Al final del manual se explica qué falta para habilitar una variante comercial.

## Instalación local

Para una primera prueba usa Node.js 24 con npm, MySQL 8.0 y una carpeta nueva. Se necesita Internet para descargar las dependencias. Los ejemplos están escritos para PowerShell en Windows. La aplicación exige MySQL al arrancar. Para completar el acceso por correo necesitarás también un remitente SMTP propio. Usa datos ficticios.

### 1. Preparar los dos proyectos

Abre PowerShell donde descomprimiste la carpeta NEXTURA, junto a `preparar.cjs`. Ejecuta

```powershell
node --version
npm --version
node preparar.cjs
```

El asistente crea `backend/.env` desde la plantilla si falta, genera secretos aleatorios para OTP y JWT, ejecuta `npm ci` en backend y frontend, compila la interfaz y copia el resultado a `backend/public`. Una segunda ejecución conserva el archivo de configuración. El paquete npm de la raíz es histórico. No necesitas instalarlo.

### 2. Preparar MySQL

En MySQL Workbench, conéctate a una instancia de prueba sin una base llamada `nexur_ia`. Si ya tienes una con ese nombre usa otra instancia. Ejecuta los archivos completos, en orden, desde File → Open SQL Script.

1. [01_demo.sql](database/01_demo.sql) crea la base, 26 tablas, catálogos geográficos, perfiles, el control de registro, el plan demo y un disparador de reservas. Se adaptó a uso local desde la estructura de la demo del autor.
2. [02_conocimiento_propuesto.sql](database/02_conocimiento_propuesto.sql) agrega tres tablas para registrar problemas, soluciones, historial y revisiones. Se reconstruyeron a partir de las consultas de `GestorConocimiento.mjs`. Valida el modelo con tus datos de prueba antes de usarlo fuera de desarrollo.

Ejecuta cada archivo una sola vez. El primero requiere permisos de creación de base, tablas y trigger. Usa para Node una cuenta de aplicación con acceso a esa base. El arranque ejecuta también `CREATE TABLE IF NOT EXISTS nx_demo36`.

```sql
SELECT COUNT(*) AS tablas FROM information_schema.tables
WHERE table_schema = 'nexur_ia' AND table_type = 'BASE TABLE';
SELECT id FROM nexur_ia.tbl_demo_control WHERE id = 1;
SELECT plan_id FROM nexur_ia.tbl_planes_almacenamiento
WHERE plan_id = 'demo' AND activo = 1;
SHOW VARIABLES LIKE 'datadir';
```

Espera 29 tablas, un control con id 1 y un plan demo activo. La última consulta indica dónde buscar la clave pública de tu propia instalación de MySQL.

### 3. Completar backend/.env

Edita las entradas existentes. En Windows usa barras hacia adelante. La ruta de ejemplo depende de la instalación.

```dotenv
DB_HOST=127.0.0.1
DB_PORT=3306
DB_NAME=nexur_ia
DB_USER=usuario_local
DB_PASSWORD=REEMPLAZAR
DB_PUBLIC_KEY_PATH=C:/ProgramData/MySQL/MySQL Server 8.0/Data/public_key.pem
PORT=3000
NEXTURA_AMBIENTE=DESARROLLO
NEXTURA_DEMO_PUBLICA=0
NEXTURA_DEMO_RETENCION_24H=0
```

`backend/javascript/db.js` lee la clave pública al iniciar. Usa la de tu servidor y asegúrate de que el proceso pueda leerla. Conserva el secreto OTP de 64 caracteres hexadecimales generado por el asistente.

| Función | Configuración propia |
|---|---|
| Verificación y recuperación por correo | SMTP_HOST, SMTP_PORT, SMTP_SECURE, SMTP_USER, SMTP_FROM y SMTP_PASSWORD_B64. EmailService.js decodifica la contraseña desde Base64. |
| Archivos y versiones | R2_ENDPOINT, R2_BUCKET_NAME, R2_REGION, R2_ACCESS_KEY_ID y R2_SECRET_ACCESS_KEY de un espacio de pruebas. |
| Búsqueda y análisis con IA | OPENAI_API_KEY y LUNA_DOCUMENTAL_MODELO. La clave queda únicamente en el backend. |
| Extracción de contenido | LUNA_PYTHON_PATH apunta al ejecutable de Python. |
| Conversión Office local opcional | LIBREOFFICE_PATH y NEXTURA_VISTA_OFFICE. Consulta vistaOfficeDisponible en exploradorDocumental.js. |

No publiques `.env`, secretos, respaldos, credenciales ni documentos de clientes. Los datos de ejemplo y las claves de servicios externos quedan a cargo de cada instalación.

### 4. Iniciar

Desde la raíz de NEXTURA ejecuta

```powershell
npm --prefix backend start
```

Abre [la portada local](http://localhost:3000) y [el estado de la API](http://localhost:3000/api/health). Si el arranque está completo, el estado incluye `ok: true` y `pagos: "DISABLED"`.

Para editar con recarga automática usa dos terminales desde la raíz, después de detener el proceso anterior.

```powershell
npm --prefix backend run dev
```
```powershell
npm --prefix frontend run dev
```

Abre [Vite](http://localhost:5173). El proxy de `frontend/vite.config.js` dirige las llamadas a /api al puerto 3000. Para actualizar la copia estática después de editar, vuelve a ejecutar `node preparar.cjs` con el servidor detenido.

## Cómo se conectan las piezas

El punto de entrada es [server.js](backend/server/server.js). Desde allí se registran los módulos de Express. Las rutas escritas en comentarios junto a las llamadas del frontend indican qué archivo abrir. El [índice de API](API.md) incluye definiciones activas e históricas.

| Acción en pantalla | Ruta | Archivo responsable |
|---|---|---|
| Dar de alta una empresa desde App.jsx | POST /api/registro-empresa | backend/javascript_module/registroDemo.mjs |
| Acceder desde AccesoDocumental.jsx | POST /api/login y /api/login/verificar | backend/javascript/AuthCorreo.js y OTPService.js |
| Cargar el repositorio desde PortalDocumental.jsx | GET /api/documental/contexto y /api/documental/documentos | backend/javascript/portalDocumental.js |
| Ver un archivo | GET /api/documental/visualizar | backend/javascript/exploradorDocumental.js |
| Consultar conocimiento | POST /api/conocimiento/consultar | backend/javascript_module/GestorConocimiento.mjs |
| Preguntar por documentos | POST /api/documental/luna24a/analizar | backend/javascript_module/lunaLectura34.mjs |

En `frontend/src/components/javascript_xml/PortalDocumental.jsx`, la función request delega en solicitudDocumental de `../javascript_module/erroresNextura.mjs`. Ahí puedes estudiar cómo se envía la sesión y cómo responde el portal cuando deja de ser válida. En Express, sigue registrarPortalDocumental hasta registrarExplorador y registrarConocimiento.

## Motores Python

Los scripts se ejecutan como procesos locales. Node prepara los argumentos, ejecuta el intérprete, lee su salida y controla el tiempo máximo. No hace falta iniciar un servidor Python adicional.

```powershell
py -3 -m venv .venv
.\.venv\Scripts\python.exe -m pip install pypdf
(Resolve-Path .\.venv\Scripts\python.exe).Path
```

Copia la última ruta en LUNA_PYTHON_PATH. Reinicia Node. Para probar el motor de forma independiente crea un archivo de prueba nuevo y pásale su ruta y su extensión.

```powershell
$prueba = New-TemporaryFile
Set-Content -LiteralPath $prueba.FullName -Value "Contrato de prueba de NEXTURA" -Encoding utf8
.\.venv\Scripts\python.exe backend/python/lunaTexto33.py $prueba.FullName txt
```

La salida JSON contiene el texto y el indicador parcial. Los PDF sin texto extraíble pueden requerir OCR fuera de este motor.

| Proceso | Punto de entrada en Node | Motor |
|---|---|---|
| Extraer texto para el buscador | lunaBusqueda33.mjs → extraerTexto | backend/python/lunaTexto33.py |
| Inventariar un DOCX y aplicar cambios | lunaArchivo25.mjs → python | backend/python/editarDocx25.py |
| Construir un DOCX a partir de un plan | lunaArchivo25.mjs → python27 | backend/python/crearDocumento27.py |

La búsqueda usa un archivo temporal y ejecuta el motor con execFile. Examina el bloque finally que retira el directorio de trabajo y el límite de 40 segundos. El mismo patrón permite probar el extractor desde consola antes de integrarlo a la interfaz.

**Edición desactivada en la demo.** En exploradorDocumental.js se registra la asesoría de lectura y se devuelve 403 para luna25. Para estudiar la edición sigue registrarArchivo25 en lunaArchivo25.mjs y las operaciones generar, guardar y descartar. Para incorporarla en una variante de desarrollo, adapta las dependencias de autorización y lectura, monta el controlador antes del bloqueo y conecta la interfaz de propuesta. Antes de permitir escrituras verifica el acceso a la versión de origen, el aislamiento entre empresas y la creación de una versión nueva.

## OpenAI y LUNA

Hay tres recorridos que conviene leer por separado.

1. **Asesoría de lectura.** En Luna24A.jsx se consulta estado y se envía analizar. El módulo activo es lunaLectura34.mjs. Busca construirEntrada, la petición a `https://api.openai.com/v1/responses` y extraerRespuesta. El servidor toma la credencial de OPENAI_API_KEY y el modelo de LUNA_DOCUMENTAL_MODELO. El valor por defecto del código es gpt-4.1-mini.
2. **Búsqueda documental.** BusquedaLuna33.jsx consulta los metadatos e inicia un trabajo con POST /api/documental/luna33/busqueda. El identificador permite consultar avance con GET y cancelar con DELETE sobre /api/documental/luna33/busqueda/:id. Sigue registrarBusqueda33 y extraerTexto en lunaBusqueda33.mjs.
3. **Conocimiento.** GestorConocimiento.jsx envía la pregunta. En GestorConocimiento.mjs busca registrarConocimiento, las llamadas a embeddings y responses y la comprobación de las fuentes. El código solicita vectores de 256 dimensiones con text-embedding-3-small. Los vectores ayudan a seleccionar contenido relevante para elaborar la respuesta.

En [lunaProveedor.mjs](backend/javascript_module/lunaProveedor.mjs), reservarConsultaLuna controla la cuota y llamarProveedorLuna prepara la petición HTTP con autorización, tiempo máximo y cancelación. Este módulo permite 10 consultas por empresa al día, 300 llamadas diarias al proveedor por proceso y 60 llamadas por trabajo. Reinicia los contadores por fecha UTC. El asesor de lectura tiene su propia llamada directa, por lo que esos límites no son una cuota global de toda la aplicación.

Para probar, usa una clave propia y documentos ficticios. Comprueba primero una consulta sencilla y luego la cancelación. El procesamiento local de Python y el envío de contenido a OpenAI son etapas distintas. Revisa qué fragmentos se envían y qué costos genera tu cuenta antes de incorporar documentos reales.

## Mercado Pago

**La edición distribuida mantiene los pagos apagados.** No hay un interruptor único para volver a cobrar. En [backend/server/server.js](backend/server/server.js) busca `app.all`. Las siete rutas heredadas devuelven HTTP 410. En [App.jsx](frontend/src/App.jsx) se registra la empresa directamente y navegacionDemo.mjs transforma #planes en #inicio.

### Seguir una orden en el código histórico

Abre [subida/javascript/server.js](subida/javascript/server.js) como referencia de integración. Ese archivo pertenece a otra edición. No reemplaces el servidor activo ni ejecutes los dos contra los mismos datos.

| Paso | Dónde leer | Qué observar |
|---|---|---|
| Cotización | Planes.jsx, GET /api/uf y GET /api/comercial/cotizacion | El catálogo viene de subida/javascript/portalDocumental.js. cotizar calcula el importe en pesos. |
| Solicitud | POST /api/crear-preferencia, registro y crearRegistro | El servidor contrasta la fecha, la UF y el importe mostrado, y persiste la referencia externa. |
| Orden | generar y mp | Aunque la ruta local dice «preferencia», la llamada externa es POST /v1/orders. mp agrega la credencial y, al crear la orden, X-Idempotency-Key para reconocer reintentos. |
| Retorno | PagoSeguro14.jsx, GET /api/pago/:ref y POST /api/pago/:ref/verificar | El cliente consulta el estado y el servidor obtiene la orden mediante GET /v1/orders/{id}. |
| Acreditación | validarOrden, confirmar y revisarPendientes | El servidor contrasta la orden con MySQL, revisa el estado y actualiza tbl_ordenes_pago y tbl_pay dentro del flujo de acreditación. |

### Cómo recuperarlo en una variante de pruebas

1. Separa una rama, una base y credenciales de prueba. Estudia el esquema de tbl_ordenes_pago y tbl_pay. El catálogo de la demo solo incluye el plan demo. Define los planes comerciales y sus permisos antes de asociarlos a las órdenes.
2. Extrae del servidor histórico el catálogo, cotización, registro comercial, cliente mp, creación, validación y conciliación. Registra las rutas elegidas en una variante de Express. Si conservas el bloqueo 410 delante de ellas nunca recibirán la solicitud. Mantén el bloqueo para las operaciones aún no implementadas.
3. En el entorno de esa variante el código histórico consulta las siguientes variables. Sustituye el valor de ejemplo únicamente en tu archivo privado de pruebas.

```dotenv
MP_ENVIRONMENT=TEST
MP_ACCESS_TOKEN_TEST=REEMPLAZAR_POR_CREDENCIAL_DE_PRUEBA
NEXUR_IA_MP_TEST_CONFIRMADO=1
```

El cliente histórico lee MP_ACCESS_TOKEN_TEST. MP_TEST_ACCESS_TOKEN es otro nombre. MP_ENVIRONMENT=PROD selecciona MP_ACCESS_TOKEN_PROD y puede implicar cobros reales. Mantén la edición de ejemplo en pruebas.

4. En el frontend recupera la navegación hacia planes, muestra Planes.jsx, conserva la cotización elegida y envía los campos empresa, admin y plan a crear-preferencia. El plan debe incluir id, fechaUF, valorUF y precioNumero. Conecta la respuesta a PagoSeguro14.jsx mediante pago, api y onEstado. El registro demo actual omite este recorrido.
5. Revisa accesosDemo.mjs y la autenticación. El acceso de demostración se basa en tbl_accesos_demo. Decide cómo autorizar a una empresa con pago acreditado y cómo suspender el acceso al vencer. Una redirección del navegador por sí sola no acredita una compra.
6. Prueba una orden pendiente, otra rechazada, una aprobada, un reintento y una notificación repetida. Comprueba que la misma referencia no active dos veces el período contratado.

**Trabajo pendiente antes de aceptar cobros.** El webhook histórico solo devuelve 204. No valida ni registra la notificación. Implementa y prueba su autenticación, consulta de la orden al proveedor y procesamiento idempotente. Conserva deshabilitada la aprobación manual de prueba. Contrasta el contrato del proveedor con su documentación vigente antes de desplegar. Estas instrucciones describen el código entregado, sin certificar una integración comercial actual.

## Comprobaciones

```powershell
node --test backend/tests35/consultas.test.mjs backend/tests36/retencion.test.mjs backend/tests36/triggers.test.mjs
Invoke-RestMethod http://localhost:3000/api/health
```

| Síntoma | Causa y solución |
|---|---|
| Node busca backend/server.js | El servidor se movió. Inicia con npm --prefix backend start. |
| ERR_MODULE_NOT_FOUND en db.js | Desde server/server.js la ruta es ../javascript/db.js. Desde javascript_module se usa la misma ruta relativa. |
| Vite no encuentra un worker | Revisa new URL en Comparacion14.jsx y Excel22C.jsx. Los módulos están en ../javascript_module/. |
| ENOENT al iniciar MySQL | Comprueba DB_PUBLIC_KEY_PATH y que la clave pública sea legible desde el proceso. |
| La portada no aparece | Verifica que exista backend/public/index.html y vuelve a compilar con el asistente. |
| Falta el código de acceso | Comprueba el secreto OTP y las credenciales SMTP. Para las invitaciones revisa también frontend/public/activar-colaborador.html, que apunta al puerto local 3000. |
| 403 en luna25 o 410 al cotizar | Son restricciones deliberadas de la demo. Revisa las secciones de integración. |

### Alcance de la verificación

Se probaron la instalación limpia con npm ci, la compilación de Vite, 28 pruebas de Node y la extracción de texto en Python. MySQL 8.0.46 creó las 29 tablas durante la inicialización de una instancia temporal. La prueba HTTP usó respuestas simuladas de la base porque el entorno de pruebas impedía abrir el socket Unix de MySQL. No se verificó una sesión completa contra MySQL activo ni se realizaron envíos de correo, operaciones remotas en R2, solicitudes reales de IA o cobros.

### Antes de publicar una instancia

La configuración local deja apagada la limpieza automática de 24 horas. El aviso de la interfaz por sí solo no asegura el borrado. Antes de abrir una demo pública estudia habilitarEntornoDemo, entornoRetencion36 e iniciarRetencion36. Se exige una base dedicada terminada en _demo, almacenamiento aislado terminado en -demo, orígenes HTTPS autorizados y validación de la política de retención. Verifica la eliminación con datos ficticios. Los scripts de limpieza y parches históricos no forman parte del arranque.

Si este proyecto te ayudó a resolver un problema, puedes [contactar al autor](mailto:marcoantoniofritzdiaz@gmail.com?subject=NEXTURA) para compartir tu experiencia, proponer trabajo o coordinar un aporte voluntario.
