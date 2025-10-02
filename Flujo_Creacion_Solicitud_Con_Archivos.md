
# Documentación del Flujo de Carga de Archivos y Creación de Solicitud

**Pantalla:** `IngresoSolColombianosExt`

## 1. Descripción General

Este flujo permite al usuario crear una solicitud en el sistema y adjuntar archivos de soporte, los cuales se cargan al servidor en **chunks (porciones)** para mejorar la eficiencia y evitar problemas de tamaño en la transferencia.
Posteriormente, los archivos se convierten a un **TIFF multipágina** y la solicitud se registra en la base de datos.

El flujo se compone de las siguientes etapas principales:

1. Confirmación de creación de solicitud en la UI.
2. Carga de archivos por chunks al servidor.
3. Ensamblaje de chunks en archivos completos.
4. Conversión de archivos PDF/TIFF a TIFF multipágina.
5. Creación de la solicitud en base de datos.

---

## 2. Flujo en la Capa UI (`.razor`)

### Método `CrearSolicitud()`

* **Función:** Dispara la creación de la solicitud y la carga de archivos.
* **Pasos principales:**

  1. Muestra una **ventana de confirmación** usando SweetAlert.
  2. Si el usuario confirma, obtiene los datos del usuario (`UsuarioService.ObtenerDatosUsuario()`).
  3. Prepara los parámetros de la solicitud (`parametrosEntradaSolicitud`) con información de sesión y usuario.
  4. Llama a `EnviarArchivosPorChunksAsync()` para subir los archivos al servidor.
  5. Una vez completada la carga, limpia el formulario y actualiza la lista de solicitudes.

```csharp
bool solCreada = await EnviarArchivosPorChunksAsync(Oficina, "0", datosUsuario.LoginUsuario);
if (!solCreada) return;
```

> **Nota:** Aquí se maneja la lógica de carga de archivos, que se ejecuta de forma asincrónica y por chunks.

---

## 3. API: Recepción de Chunks

### Endpoint: `POST /chunk`

```csharp
public async Task<IActionResult> UploadChunk([FromForm] ChunkUploadRequest request, [FromForm] string? solicitudColExterior)
```

* Recibe:

  * `ChunkUploadRequest` con la información del chunk y metadata del archivo.
  * `solicitudColExterior` en formato JSON con los datos de la solicitud.
* Procesa:

  1. Deserializa `solicitudColExterior` si existe.
  2. Llama a `GestorDocumentos.ProcesarChunks(request)` para guardar el chunk.
* Retorna:

  * `Ok()` si el chunk se recibe correctamente.
  * `500` si ocurre un error interno.

---

## 4. Clase `GestorDocumentos`: Procesamiento de Chunks

### Método `ProcesarChunks()`

* **Objetivo:** Ensamblar los chunks en el archivo final y preparar para conversión a TIFF.
* **Flujo:**

  1. Determina rutas base y temporal según configuración.
  2. Si `request.FinalizaDocs == "S"`:

     * Genera rutas de salida TIFF.
     * Envía trabajo al **channel** para procesamiento en background service.
  3. Si no es el último chunk:

     * Guarda el chunk en un archivo temporal.
     * Si se han recibido todos los chunks:

       * Ensambla el archivo final.
       * Marca como procesado con un archivo `.processed`.
       * Borra los chunks temporales.

> Se utiliza `SemaphoreSlim` para evitar conflictos en escritura concurrente de chunks del mismo archivo.

---

## 5. Background Service: Unión de Archivos y Conversión

### Flujo `ExecuteAsync()`

* Escucha un **channel** donde `GestorDocumentos` publica trabajos de unión TIFF.
* Para cada trabajo:

  1. Espera turno con semáforo (`_semaforo.WaitAsync()`).
  2. Convierte PDFs a TIFF multipágina llamando a `ConvertidorPdfToTiff.Main()`.
  3. Envía notificaciones de estado al cliente vía SignalR (`_hubContext.Clients.Group`).
  4. Maneja errores y libera semáforo al finalizar.

---

## 6. Conversión PDF a TIFF Multipágina

### Clase `ConvertidorPdfToTiff`

* **Método principal:** `ConvertPdfsToMultiPageTiff()`
* **Pasos:**

  1. Lee archivos PDF/TIFF de la carpeta temporal.
  2. Convierte cada PDF a TIFF usando `MagickImageCollection`.
  3. Combina todos los TIFF en un **TIFF multipágina**.
  4. Guarda la ruta relativa en `solicitudColExterior.RutaImagenSucursal`.
  5. Llama a `CrearSolicitud()` en el servicio de solicitudes para registrar la solicitud en base de datos.
  6. Elimina archivos temporales de PDF/TIFF.

---

## 7. Creación de la Solicitud en Base de Datos

### Método `CrearSolicitud()`

* Valida parámetros.
* Genera consecutivos para:

  * Envío
  * Solicitud
  * Tula
* Inserta datos de solicitantes, tula y solicitud.
* Utiliza **transacción SQL** para garantizar consistencia.
* Retorna un objeto `ResultadoIngresoSolicitudesColExt` con:

  * `NumeroSolicitud`
  * `NumeroEnvio`
  * Estado de la operación

---

## 8. Resumen del Flujo

```mermaid
flowchart TD
    A[Usuario confirma creación] --> B[UI: Obtener datos usuario]
    B --> C[UI: Enviar archivos por chunks]
    C --> D[API: UploadChunk]
    D --> E[GestorDocumentos: Guardar chunk]
    E --> F[Todos chunks recibidos?] -->|Sí| G[Ensambla archivo final]
    G --> H[Publicar trabajo al Background Service]
    H --> I[ConvertidorPdfToTiff: PDF/TIFF -> TIFF multipágina]
    I --> J[Servicio: Crear solicitud en BD]
    J --> K[UI: Notificar éxito al usuario]
```
