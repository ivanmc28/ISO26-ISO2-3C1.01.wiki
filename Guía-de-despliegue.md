# Guía de despliegue

Esta guía explica cómo compilar el sistema, arrancar sus servidores y abrir las pantallas JavaFX en un equipo local. Corresponde a la iteración 14 (Transición) y a la versión que está en `develop` en el momento de la entrega.

> **Alcance.** Es un despliegue de demostración en un solo equipo. Cada servidor escucha en `127.0.0.1`, guarda los datos **en memoria** y los pierde al pararse. El inicio de sesión (SSO), la HCE, admisión y RIS/PACS están **simulados** en el módulo `integracion` (CU37–CU40). No se usa base de datos.

## 1. Requisitos

| Elemento | Versión | Comprobación |
|---|---|---|
| JDK | 21 (probado con Temurin 21.0.4) | `java -version` |
| Maven | 3.9 o superior (probado con 3.9.16) | `mvn -v` |
| Git | Cualquiera reciente | `git --version` |
| Sistema operativo | Windows, Linux o macOS con escritorio gráfico para JavaFX | — |

JavaFX no hay que instalarlo: Maven descarga JavaFX 21 la primera vez, por lo que esa primera compilación necesita conexión a Internet.

Los puertos **8080 a 8091** deben estar libres.

## 2. Obtener el código

```powershell
git clone https://github.com/ivanmc28/ISO26-ISO2-3C1.01.git
cd ISO26-ISO2-3C1.01
git checkout develop        # o la etiqueta de la release publicada, por ejemplo v0.4.0
```

## 3. Compilar

Desde la raíz del repositorio:

```powershell
mvn -B install
```

El comando compila los 13 módulos, ejecuta las pruebas JUnit y comprueba con JaCoCo que cada módulo tiene al menos un 75 % de cobertura de líneas. Debe terminar con `BUILD SUCCESS`. En el equipo de referencia tarda alrededor de un minuto.

Para generar los informes de pruebas y de cobertura (opcional):

```powershell
mvn clean install site site:stage
```

El sitio queda en `target/staging/index.html`.

## 4. Preparar el classpath de los servidores

Todos los servidores se ejecutan con las clases compiladas de los módulos. Para no escribir un classpath distinto en cada caso, define una variable con todos los módulos de servidor (no hay clases repetidas entre ellos):

**Windows (PowerShell):**

```powershell
$CP = "servidor\target\classes;integracion\target\classes;agendas\target\classes;it03\target\classes;it05\target\classes;it06\target\classes;it07\target\classes;it09\target\classes;it10\target\classes;it11\target\classes;it12\target\classes;it13\target\classes"
```

**Linux y macOS (bash):** usa `:` como separador.

```bash
CP="servidor/target/classes:integracion/target/classes:agendas/target/classes:it03/target/classes:it05/target/classes:it06/target/classes:it07/target/classes:it09/target/classes:it10/target/classes:it11/target/classes:it12/target/classes:it13/target/classes"
```

La variable solo existe en la terminal donde se define. Defínela en cada terminal que abras para un servidor.

## 5. Arrancar los servidores

Cada servidor se arranca en su propia terminal con `java -cp $CP <clase>` (en bash, `java -cp "$CP" <clase>`) y se para con `Ctrl+C`.

| Servidor | Clase principal | Puerto | Casos de uso | Usuario simulado |
|---|---|---|---|---|
| Pacientes (admisión) | `pacientes.web.ServidorAdmision` | 8080 | CU20, CU21, CU22 | `admision-demo` |
| Roles y permisos | `seguridad.web.ServidorSeguridad` | 8081 | CU34 | — |
| Configuración del sistema | `configuracion.web.ServidorConfiguracion` | 8082 | CU33 | `admin-demo` |
| Auditoría de actividades | `auditoria.ServidorAuditoria` | 8083 | CU35 | — |
| Auditoría de accesos clínicos | `auditoria.ServidorAccesosClinicos` | 8084 | CU36 | `admin-demo`, `medico-demo` |
| Informes de gestión | `es.uclm.esi.iso2.informes.ServidorInformes` | 8085 | CU30, CU31, CU32 | `administrativo-demo` |
| Informes e imágenes | `es.uclm.esi.iso2.informes.consulta.ServidorInformes` | 8086 | CU16 | `medico-demo` |
| Solicitudes y prioridades | `es.uclm.esi.iso2.citas.ServidorPrioridades` | 8087 | CU11, CU13, CU28 | `medico-demo`, `admision-demo` |
| Seguimientos | `es.uclm.esi.iso2.seguimientos.ServidorSeguimientosPaciente` | 8088 | CU12, CU10 | `medico-demo`, `paciente-demo` |
| Citas del paciente | `es.uclm.esi.iso2.citas.paciente.ServidorMisCitas` | 8089 | CU01–CU04 | `paciente-demo` |
| Estadísticas | `es.uclm.esi.iso2.estadisticas.ServidorEstadisticas` | 8090 | CU19, CU41 | `medico-demo`, `admin-demo` |
| Incidencias y encuestas | `es.uclm.esi.iso2.opiniones.ServidorOpiniones` | 8091 | CU09 | `paciente-demo` |
| Historial de pruebas | `es.uclm.esi.iso2.historial.ServidorHistorial` | 8091 | CU08 | `paciente-demo` |

Ejemplo:

```powershell
java -cp $CP pacientes.web.ServidorAdmision
```

Al arrancar, cada servidor escribe en la consola la dirección en la que escucha, por ejemplo `Servicio de pacientes: http://127.0.0.1:8080/pacientes`.

### 5.1 Servidores que comparten puerto

- **8087.** `ServidorPrioridades` (módulo `it05`) incluye también el servicio de solicitudes de `it07`. Arranca solo ese: sirve a la vez CU11, CU13 y CU28. `es.uclm.esi.iso2.solicitudes.ServidorSolicitudes` es la versión de la iteración 7 con dos solicitudes de ejemplo; arráncalo **en su lugar** si solo quieres probar CU13 con datos precargados.
- **8088.** `ServidorSeguimientosPaciente` (módulo `it11`) incluye el servicio de prescripción de `it07`. Arranca solo ese para CU10 y CU12. `es.uclm.esi.iso2.solicitudes.ServidorSeguimientos` sirve únicamente CU12.
- **8091.** `ServidorOpiniones` (CU09) y `ServidorHistorial` (CU08) no se pueden ejecutar a la vez. Arranca uno, prueba su pantalla, páralo con `Ctrl+C` y arranca el otro.

Con esas salvedades, los demás servidores pueden estar en marcha al mismo tiempo.

### 5.2 Datos de demostración

| Servidor | Datos que trae al arrancar |
|---|---|
| Pacientes (8080) | Ninguno: se dan de alta desde la pantalla |
| Accesos clínicos (8084) | Paciente `12345678Z` en la HCE simulada, sin accesos registrados |
| Informes de gestión (8085) | Tres agendas, 30 solicitudes y 24 cancelaciones alrededor de la fecha actual |
| Informes e imágenes (8086) | Paciente `12345678Z` con una radiografía de tórax informada y dos imágenes |
| Solicitudes y prioridades (8087) | Paciente `12345678Z` dado de alta, sin solicitudes |
| Seguimientos (8088) | Paciente `12345678Z`, sin seguimientos |
| Citas del paciente (8089) | Dos citas (TAC y radiografía) en los próximos días |
| Estadísticas (8090) | Dos solicitudes de dos médicos |
| Historial (8091) | Ninguna prueba realizada |

## 6. Abrir las pantallas JavaFX

Con el servidor correspondiente arrancado, abre otra terminal en la raíz del repositorio y ejecuta:

```powershell
mvn -pl cliente javafx:run "-Djavafx.mainClass=<clase>"
```

Sin `-Djavafx.mainClass` se abre la pantalla de admisión de pacientes.

| Pantalla | Clase (`-Djavafx.mainClass`) | Servidor necesario |
|---|---|---|
| Admisión de pacientes | `admision.AplicacionAdmision` | 8080 |
| Roles y permisos | `seguridad.AplicacionRolesPermisos` | 8081 |
| Configuración del sistema | `configuracion.AplicacionConfiguracion` | 8082 |
| Auditoría de accesos clínicos | `auditoria.AplicacionAccesosClinicos` | 8084 |
| Ocupación de agendas | `informes.AplicacionInformesOcupacion` | 8085 |
| Tiempos de espera | `informes.AplicacionInformesEsperas` | 8085 |
| Cancelaciones | `informes.AplicacionInformesCancelaciones` | 8085 |
| Informes e imágenes de pacientes | `informes.AplicacionInformes` | 8086 |
| Solicitar prueba | `solicitudes.AplicacionSolicitarPrueba` | 8087 |
| Estado de mis solicitudes | `solicitudes.AplicacionSolicitudes` | 8087 |
| Prioridades de las pruebas | `admision.AplicacionPrioridades` | 8087 |
| Prescribir seguimientos | `seguimientos.AplicacionSeguimientos` | 8088 |
| Mis seguimientos (paciente) | `paciente.AplicacionSeguimientosPaciente` | 8088 |
| Mis citas | `miscitas.AplicacionMisCitas` | 8089 |
| Estadísticas del médico | `estadisticas.AplicacionEstadisticas` | 8090 |
| Estadísticas globales | `estadisticas.AplicacionEstadisticas` con `"-Djavafx.args=admin"` | 8090 |
| Incidencias y encuestas | `opiniones.AplicacionOpiniones` | 8091 (opiniones) |
| Historial de pruebas | `paciente.AplicacionHistorial` | 8091 (historial) |

Ejemplo, estadísticas globales:

```powershell
mvn -pl cliente javafx:run "-Djavafx.mainClass=estadisticas.AplicacionEstadisticas" "-Djavafx.args=admin"
```

## 7. Comprobar que un servidor responde

Sin abrir la pantalla, se puede consultar el servidor desde PowerShell. Por ejemplo, las citas del paciente:

```powershell
Invoke-WebRequest -Uri "http://127.0.0.1:8089/mis-citas" -Headers @{ Authorization = "Bearer paciente-demo" } | Select-Object -ExpandProperty Content
```

Debe devolver las dos citas de demostración.

## 8. Problemas frecuentes

| Síntoma | Causa probable | Solución |
|---|---|---|
| `Address already in use` / `BindException` al arrancar un servidor | El puerto está ocupado por otro servidor del proyecto (ver 5.1) o por otro programa | Para el otro servidor con `Ctrl+C`. En Windows, `netstat -ano \| findstr :8087` muestra qué proceso usa el puerto |
| `ClassNotFoundException` o `NoClassDefFoundError` | No se ha compilado o la variable `$CP` no está definida en esa terminal | Ejecuta `mvn -B install` y define `$CP` (apartado 4) |
| La pantalla muestra «No se pudo conectar con el servidor» | El servidor de esa pantalla no está arrancado | Arráncalo según la tabla del apartado 6 |
| La pantalla responde «no autorizado» o «sesión no válida» | Se ha escrito un usuario simulado distinto del previsto | Usa el usuario de la tabla del apartado 5 |
| Los datos han desaparecido | Los servidores guardan los datos en memoria | Es el comportamiento esperado al reiniciar |
| `javafx:run` no encuentra la clase | El nombre de la clase está mal escrito o falta el paquete | Copia la clase de la tabla del apartado 6 |

## 9. Limitaciones conocidas de esta versión

- Cada grupo de casos de uso tiene su propio servidor y sus propios datos; no hay un servidor único que los reúna. Por ejemplo, un paciente dado de alta en el puerto 8080 no aparece en los demás servidores.
- Las notificaciones (CU05–CU07), la gestión de agendas y listas de espera (CU14, CU26, CU27), la asignación, reprogramación y cancelación de citas por admisión (CU23–CU25, CU29), la creación de informes y el registro de realización e incidencias (CU15, CU17, CU18) están implementados y probados como servicios, pero esta versión no incluye pantalla para ellos.
- El servidor de auditoría de actividades (CU35) no tiene pantalla; se consulta por HTTP en `http://127.0.0.1:8083/auditoria`.
