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
### Recuerden hacer el push a la rama examen unicamente
Aqui van las capturas, metanlas a la carpeta .imagenes, alt es el texto que lo describe cuando ponen el mouse encima, width es el tamaño, 

Abran el archivo el archivo en VS Code y apreten CTRL+SHIFT+V para ver el preview

<img src="./.imagenes/logo_delineado_pizarra.png" alt="Logo delineado en pizarra" width="400" />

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
