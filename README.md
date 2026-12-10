# NutriExpert - Gestor Nutricional Agricola
## Integrantes del equipo
* Lucas Araya
* Elikya Condore
* Marcelo Antiguay
* Martin Ramirez

## Contexto del Proyecto

**Consultora Gestión y Proyectos Limitada** brinda asesoría técnica y transferencia tecnológica a empresas de fruticultura y horticultura intensiva en la Región de Valparaíso.

### Situación Actual y Problemática
* **Registro manual en terreno:** Los asesores anotan en libretas de papel el estado fenológico, deficiencias foliares y mediciones de suelo y agua.
* **Cálculo diferido:** Las dosis de fertilización y programas de fertirriego se calculan posteriormente en oficina usando planillas estáticas.
* **Impacto:** Alta demora en la entrega de recomendaciones, riesgo de pérdida de datos o errores de digitación y falta de ajustes en tiempo real según la etapa del cultivo.

### Solución Propuesta
Desarrollamos una aplicación móvil que funciona tanto offline como online que digitaliza los datos agronómicos en terreno, permitiendo:
1. Registrar de forma guiada análisis de suelo y tejido foliar.
2. Estimar programas básicos de fertirriego directamente en el predio.
3. Mantener la trazabilidad nutricional por cada predio sin depender de conexión a internet.

## Capturas de pantalla.

### Logo de la aplicacion
<img src="./.imagenes/logo_delineado_pizarra.png" alt="Logo delineado en pizarra" width="400" />

### Pagina de login
<img src="./.imagenes/login.jpg" alt="pagina de login" width="400" />

### Pagina de registro
<img src="./.imagenes/registro.jpg" alt="pagina de registro" width="400" />

### Pagina de predio
esta es la pagina a la que entra una vez el login.

<img src="./.imagenes/predios.jpg" alt="pagina de predios" width="400" />

#### Registro de predios
en esta pagina se pueden registrar nuevos predios, se accede a traves del boton de registrar predio de la vista anterior

<img src="./.imagenes/registro_predios.jpg" alt="pagina de registro de predios" width="400" />

### Ejemplo de carga
En caso de haber falta o poca conexion aparece esta ventana de carga para indicar que se estan cargando los datos
<img src="./.imagenes/loading_predios.jpg" alt="pagina de carga" width="400" />

### Recoleccion de datos
En esta pagina se pueden ingresar datos tanto de manera manual como a travez de un escaneo por camara, y esta la opcion de agregar una foto del estado foliar
al momento que se recolectaron los datos.

<img src="./.imagenes/recoleccion.jpg" alt="pagina de recoleccion" width="400" />

### Ejemplo de escaneo
<img src="./.imagenes/scaneo.jpg" alt="pagina de escaneo" width="400" />

aqui se puede apreciar el resultado del escaneo en este caso de una foto de la galeria (tambien se puede scanear capturas de pantalla y fotos tomadas al momento)

<img src="./.imagenes/resultado_scaneo.jpg" alt="resultado de scaneo" width="400" />

### Historial de informes
En esta vista se ve el historial de los informes de los datos nutricionales recolectados en la vista anterior

<img src="./.imagenes/historial_informe.jpg" alt="detalles de informe" width="400" />

### Detalle informe
a travez de la vista anterior al clickear un informe del historial se puede acceder a los detalles de dicho informe

<img src="./.imagenes/detalle_informe.jpg" alt="detalles de informe" width="400" />

### Programa nutricional
En este apartado se pueden ingresar los parametros para emitir un calculo de deficiencias en la planta y cuales serian los nutrientes faltantes para regular el estado

<img src="./.imagenes/programa_nutricional.jpg" alt="programa nutricional" width="400" />

### Calculo de dosis
Este es el resultado del calculo emitido en la vista anterior

<img src="./.imagenes/calculo_dosis.jpg" alt="calculo dosis" width="400" />

### Lista de fertilizantes recomendados
<img src="./.imagenes/base_fertilizantes.jpg" alt="base de fertilizantes" width="400" />

## Diagramas

### Arquitectura del Sistema (Offline-First)
```mermaid
flowchart TD
    UI["Jetpack Compose UI<br/>(Screens & NavigationDrawer)"] --> State["AppState<br/>(Estado y Lógica de Negocio)"]
    UI --> MLKit["Google ML Kit<br/>(Document Scanner & OCR)"]
    MLKit -.->|Valores extraídos| UI

    State --> Room["Room Database<br/>(AppDatabase)"]
    State --> Prefs["UserSessionManager<br/>(SharedPreferences)"]
    Room --> DAOs["PredioDao / InformeNutricionalDao"]

    State --> NetMon["NetworkMonitor<br/>(Estado de Red)"]
    NetMon -->|Conexión disponible| Worker["WorkManager<br/>(SyncWorker)"]
    Worker <-->|DTOs / Multipart| Retrofit["RetrofitClient & ApiService"]
    Retrofit <--> Backend[("API REST Remota")]
```

### Modelo de Persistencia Local (Room)
```mermaid
erDiagram
    PREDIOS ||--o{ INFORMES_NUTRICIONALES : "posee"
    PREDIOS {
        Long id PK
        Long usuarioId
        String uuid
        Long remoteId
        String nombre
        String cultivo
        Double superficie
        Boolean isDirty
        Boolean pendienteEliminar
    }
    INFORMES_NUTRICIONALES {
        Long id PK
        Long predioID FK
        String uuid
        Long remoteId
        Double nitrogeno
        Double fosforo
        Double potasio
        Double calcio
        Double magnesio
        String fecha
        String imagenUri
        Boolean isDirty
        Boolean pendienteEliminar
    }
```

## Flujos de navegación

```mermaid
flowchart LR
    Loading(["LoadingScreen<br/>(Verificación de sesión)"]) --> Login["LoginScreen"]
    Loading --> Predios["PrediosScreen<br/>(Lista de predios)"]
    Login <--> Registro["RegistroScreen"]
    Login -->|Autenticación exitosa| Predios

    Predios --> RegPredio["RegistroPrediosScreen"]
    Predios --> Drawer{{"AppNavigationDrawer<br/>(Menú Lateral)"}}

    Drawer --> Recoleccion["RecoleccionScreen<br/>(Manual / Escáner OCR)"]
    Recoleccion --> Calculo["CalculoNutricionalScreen"]
    Calculo --> Validacion["ValidacionDosisScreen"]
    Validacion --> Programa["ProgramaNutricionalScreen"]

    Drawer --> Historial["HistorialScreen"]
    Historial --> Detalle["InformeDetallesScreen"]
```
