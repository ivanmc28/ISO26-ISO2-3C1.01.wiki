# Análisis y diseño

Esta página reúne los diagramas UML de análisis y diseño del proyecto, organizados por caso de uso. Los diagramas de análisis representan los conceptos del dominio, sus relaciones y responsabilidades. Los de diseño muestran cómo colaboran las clases y los componentes para realizar cada caso de uso.

> **Cómo ver los diagramas a tamaño completo.** La wiki ajusta las imágenes al ancho de la página. Para leer las etiquetas y los detalles, haz clic derecho sobre el diagrama y selecciona **«Abrir imagen en una pestaña nueva»**.

### CU08 – Consultar el historial de pruebas realizadas

El paciente consulta sus pruebas realizadas mediante la sesión SSO. El historial usa la fecha de realización de la solicitud.
[Diagramas de caso de uso, análisis y diseño](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/blob/8a2fd6994dd9229ef937fb8a257ef428a845d52e/docs/diseno/CU08.puml)

### CU10 – Consultar pruebas de seguimiento y revisiones periódicas

El paciente consulta la periodicidad y las fechas previstas de sus seguimientos. La consulta utiliza las prescripciones de CU12.
[Diagramas de caso de uso, análisis y diseño](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/blob/785ffab829f5f208d2b2b44dadce824f0e1912a4/docs/diseno/CU10.puml)

### CU11 – Solicitar pruebas diagnósticas

#### Análisis
El médico registra una solicitud de prueba para un paciente dado de alta; la solicitud queda pendiente de cita.

![CU11-analisis](imagenes/CU11-analisis.png)

#### Diseño
Colaboración entre la pantalla JavaFX (`cliente`), el servidor HTTP `/solicitudes` (puerto 8087) y el servicio `SolicitudPruebas` de `it07`.

![CU11-diseno-clases](imagenes/CU11-diseno-clases.png)

![CU11-diseno-secuencia](imagenes/CU11-diseno-secuencia.png)

### CU12 – Prescribir pruebas de seguimiento periódicas

#### Análisis
Prescripción, seguimiento periódico y necesidad de cita.

![CU12-analisis](imagenes/CU12-analisis.png)

#### Diseño
Colaboración entre la pantalla JavaFX (`cliente`), el servidor HTTP `/seguimientos` y los servicios de `it07` que generan las solicitudes pendientes.

![CU12-diseno-clases](imagenes/CU12-diseno-clases.png)

![CU12-diseno-secuencia](imagenes/CU12-diseno-secuencia.png)

### CU13 – Consultar el estado de sus solicitudes de pruebas

#### Análisis
El médico consulta sus solicitudes, con todas o filtrando por estado.

![CU13-analisis](imagenes/CU13-analisis.png)

#### Diseño
Usa el mismo servidor `/solicitudes` que CU11 (petición GET) y devuelve solo las solicitudes del médico autenticado.

![CU13-diseno-clases](imagenes/CU13-diseno-clases.png)

![CU13-diseno-secuencia](imagenes/CU13-diseno-secuencia.png)

### CU15 – Crear informes de las prueba

#### Análisis
<img width="1464" height="657" alt="CU15-analisis" src="https://github.com/user-attachments/assets/9f6ee2e0-0c9e-4a9c-a3ad-5d4e9ca27642" />

#### Diseño
<img width="1752" height="1686" alt="CU15-diseno" src="https://github.com/user-attachments/assets/b06fee1a-b87d-4aac-825a-be5bb39b35b2" />

### CU16 – Consultar informes e imágenes de sus pacientes

#### Análisis
<img width="1670" height="1115" alt="CU16-analisis" src="https://github.com/user-attachments/assets/cb003542-8a1f-4108-af4e-902db4480d24" />


#### Diseño
<img width="2180" height="1545" alt="CU16-diseno" src="https://github.com/user-attachments/assets/78217fe9-e1c4-4e2e-be15-e8ccce1dd58b" />
<img width="2789" height="1844" alt="CU16-diseno-secuencia-servicio" src="https://github.com/user-attachments/assets/ab04f59b-a222-4907-8eec-f91116f3ca85" />


### CU17 - Registrar la realización de pruebas diagnósticas

#### Análisis
<img width="1296" height="696" alt="CU17-analisis" src="https://github.com/user-attachments/assets/4248cd27-0d4c-499e-aa28-01cc901f3268" />

#### Diseño
<img width="2181" height="1614" alt="CU17-diseno" src="https://github.com/user-attachments/assets/efdbf536-ab72-42a2-9b55-5e17cdd4978e" />

### CU18 – Registrar incidencias durante una prueba
#### Análisis
<img width="1625" height="1025" alt="CU18-analisis" src="https://github.com/user-attachments/assets/8024a252-4128-483e-a49b-e0292665ea8a" />

###Diseño
<img width="2529" height="1646" alt="CU18-diseno" src="https://github.com/user-attachments/assets/beedef6c-28d8-4e88-bae9-8e66f60dc7a7" />

### CU20 – Dar de alta pacientes

#### Análisis
<img width="1295" height="351" alt="CU20-analisis" src="https://github.com/user-attachments/assets/3d9334ab-c51e-49c3-b130-d9dff7c1c776" />


#### Diseño
<img width="2226" height="1664" alt="CU20-diseno" src="https://github.com/user-attachments/assets/541cfbe5-3601-4ab4-b0aa-8d7a58a4c47a" />

### CU21 – Modificar los datos de pacientes

#### Análisis
<img width="1230" height="371" alt="CU21-analisis" src="https://github.com/user-attachments/assets/cb3ab643-0163-4276-a740-01551f496862" />

#### Diseño
<img width="2754" height="2550" alt="CU21-diseno" src="https://github.com/user-attachments/assets/87d817fc-9f30-483c-b083-9c065ca27fae" />


### CU22 - Dar de baja pacientes

#### Análisis
<img width="841" height="430" alt="CU22-analisis" src="https://github.com/user-attachments/assets/c565b83e-855e-46cd-95f0-e3a94a5c7a3a" />


#### Diseño
<img width="1674" height="1612" alt="CU22-diseno" src="https://github.com/user-attachments/assets/ebf28948-8c89-428d-b52c-32e36af0ee3f" />

### CU30 – Generar informes de ocupación de agendas

#### Análisis
El personal administrativo obtiene, para un periodo, el porcentaje de franjas ocupadas de cada agenda y puede exportarlo a CSV.

![CU30-analisis](imagenes/CU30-analisis.png)

#### Diseño
Colaboración entre la pantalla JavaFX (`cliente`), el servidor HTTP `/informes/ocupacion` (puerto 8085) y `InformeOcupacion` de `it12`.

![CU30-diseno-clases](imagenes/CU30-diseno-clases.png)

![CU30-diseno-secuencia](imagenes/CU30-diseno-secuencia.png)

### CU31 – Generar informes de tiempos de espera

#### Análisis
Para un periodo y, opcionalmente, un tipo de prueba, se calcula el tiempo medio y máximo entre la solicitud y la cita.

![CU31-analisis](imagenes/CU31-analisis.png)

#### Diseño
Servicio `InformeTiemposEspera` de `it12`; los datos llegan por la interfaz `FuenteEsperas`.

![CU31-diseno](imagenes/CU31-diseno.png)

### CU32 – Generar informes de cancelaciones

#### Análisis
Para un periodo se cuentan las citas canceladas, agrupadas por motivo y con su porcentaje.

![CU32-analisis](imagenes/CU32-analisis.png)

#### Diseño
Servicio `InformeCancelaciones` de `it12`; los datos llegan por la interfaz `FuenteCancelaciones`.

![CU32-diseno](imagenes/CU32-diseno.png)

### CU14 – Consultar las agendas de realización disponibles

#### Análisis
El médico o el personal administrativo pide los huecos libres de un médico en una fecha. El sistema solo devuelve los que caben dentro de la jornada que el personal administrativo definió en CU26.

```mermaid
classDiagram
direction LR
class Actor14["Médico / Personal administrativo"] {
  <<actor>>
}
class Interfaz14["Interfaz de consulta de agendas"] {
  <<boundary>>
}
class Control14["Control de consulta de agendas"] {
  <<control>>
}
class Jornada14["Jornada"] {
  <<entity>>
  idMedico
  fecha
  inicio
  fin
}
class Hueco14["Hueco libre"] {
  <<entity>>
  id
  idMedico
  fecha
  inicio
  fin
}
Actor14 --> Interfaz14 : médico y fecha
Interfaz14 --> Control14
Control14 ..> Jornada14 : consulta la jornada
Control14 ..> Hueco14 : filtra los que caben
```

#### Diseño
`ConsultaAgendasImpl` (módulo `agendas`) combina `ServicioJornadas` (CU26) con el puerto `HuecosLibres`, que en CU29 (iteración 5) tendrá la implementación real. Mientras tanto se usa `HuecosLibresSimulado`. Todavía no hay servidor HTTP ni pantalla JavaFX.

```mermaid
classDiagram
direction LR
class ServicioConsultaAgendas {
  <<interface>>
  +consultarDisponibles(solicitante, idMedico, fecha) List~Hueco~
}
class ConsultaAgendasImpl {
  -jornadas : ServicioJornadas
  -huecos : HuecosLibres
  +consultarDisponibles(solicitante, idMedico, fecha) List~Hueco~
}
class HuecosLibres {
  <<interface>>
  +huecosLibres(idMedico, fecha) List~Hueco~
}
class HuecosLibresSimulado {
  -huecos : List~Hueco~
  +agregar(hueco) void
  +huecosLibres(idMedico, fecha) List~Hueco~
}
class ServicioJornadas {
  <<interface>>
  +consultar(solicitante, idMedico, fecha) Optional~Jornada~
}
class Permisos { +exigir(usuario, roles) void }
class Hueco {
  <<record>>
  id : String
  idMedico : String
  fecha : LocalDate
  inicio : LocalTime
  fin : LocalTime
}
class Jornada {
  <<record>>
  idMedico : String
  fecha : LocalDate
  inicio : LocalTime
  fin : LocalTime
}
ServicioConsultaAgendas <|.. ConsultaAgendasImpl
HuecosLibres <|.. HuecosLibresSimulado
ConsultaAgendasImpl --> ServicioJornadas
ConsultaAgendasImpl --> HuecosLibres
ConsultaAgendasImpl ..> Permisos
ConsultaAgendasImpl ..> Hueco
ServicioJornadas ..> Jornada
HuecosLibres ..> Hueco
```

```mermaid
sequenceDiagram
actor U as Médico / administrativo
participant C as ConsultaAgendasImpl
participant P as Permisos
participant J as ServicioJornadas
participant H as HuecosLibres
U->>C: consultarDisponibles(solicitante, idMedico, fecha)
C->>P: exigir(solicitante, MEDICO, ADMINISTRATIVO)
alt sin permiso
  P-->>C: AccesoDenegadoException
  C-->>U: AccesoDenegadoException
else con permiso
  C->>C: valida idMedico y fecha
  C->>J: consultar(solicitante, idMedico, fecha)
  J-->>C: jornada o vacío
  alt no hay jornada
    C-->>U: lista vacía
  else hay jornada
    C->>H: huecosLibres(idMedico, fecha)
    H-->>C: huecos del médico ese día
    C->>C: se queda con los que caben en la jornada y los ordena por inicio
    C-->>U: huecos disponibles
  end
end
```

### CU26 – Gestionar las agendas de los médicos por día

#### Análisis
El personal administrativo define, consulta y elimina la jornada de un médico en un día. Hay una sola jornada por médico y día, y definir otra la sustituye. Los médicos solo pueden consultarla.

```mermaid
classDiagram
direction LR
class Actor26["Personal administrativo"] {
  <<actor>>
}
class Medico26["Médico"] {
  <<actor>>
}
class Interfaz26["Interfaz de gestión de jornadas"] {
  <<boundary>>
}
class Control26["Control de jornadas"] {
  <<control>>
}
class Jornada26["Jornada"] {
  <<entity>>
  idMedico
  fecha
  inicio
  fin
}
Actor26 --> Interfaz26 : definir, consultar, eliminar
Medico26 --> Interfaz26 : consultar
Interfaz26 --> Control26
Control26 ..> Jornada26 : una por médico y día
```

#### Diseño
`JornadasEnMemoria` implementa `ServicioJornadas` y guarda las jornadas en un mapa cuya clave es `idMedico|fecha`. `Permisos` aplica los roles. Está pendiente (D-020) que definir y eliminar rechacen cambios que dejen citas activas fuera del horario. Para ello hará falta un contrato en `agendas` que `it05` implemente.

```mermaid
classDiagram
direction LR
class ServicioJornadas {
  <<interface>>
  +definir(solicitante, jornada) void
  +eliminar(solicitante, idMedico, fecha) boolean
  +consultar(solicitante, idMedico, fecha) Optional~Jornada~
  +jornadasDelDia(solicitante, fecha) List~Jornada~
}
class JornadasEnMemoria {
  -jornadas : Map~String, Jornada~
  -clave(idMedico, fecha) String
}
class Jornada {
  <<record>>
  idMedico : String
  fecha : LocalDate
  inicio : LocalTime
  fin : LocalTime
}
class Permisos { +exigir(usuario, roles) void }
ServicioJornadas <|.. JornadasEnMemoria
JornadasEnMemoria ..> Permisos
JornadasEnMemoria o-- Jornada : 0..*
```

```mermaid
sequenceDiagram
actor A as Administrativo
participant S as JornadasEnMemoria
participant P as Permisos
A->>S: definir(solicitante, jornada)
S->>P: exigir(solicitante, ADMINISTRATIVO)
alt sin permiso
  S-->>A: AccesoDenegadoException
else con permiso
  S->>S: guarda la jornada con la clave idMedico y fecha (sustituye la anterior)
  Note over S: Pendiente D-020: antes de sustituir, comprobar que no deja citas activas fuera del horario
  S-->>A: confirmado
end
A->>S: eliminar(solicitante, idMedico, fecha)
S->>P: exigir(solicitante, ADMINISTRATIVO)
S->>S: quita la jornada
S-->>A: true si existía, false si no
```

### CU27 – Gestionar las listas de espera

#### Análisis
El personal administrativo apunta a un paciente registrado en la lista de espera de una prueba, con una prioridad. La lista se atiende por prioridad y, a igual prioridad, por antigüedad. La entrada se retira cuando se confirma la cita.

```mermaid
classDiagram
direction LR
class Actor27["Personal administrativo"] {
  <<actor>>
}
class Interfaz27["Interfaz de lista de espera"] {
  <<boundary>>
}
class Control27["Control de lista de espera"] {
  <<control>>
}
class Entrada27["Entrada de espera"] {
  <<entity>>
  idPaciente
  idPrueba
  prioridad
  fechaSolicitud
}
class Paciente27["Paciente (Admisión)"] {
  <<entity>>
}
Actor27 --> Interfaz27 : añadir, retirar, listar
Interfaz27 --> Control27
Control27 ..> Entrada27 : ordena por prioridad y fecha
Control27 ..> Paciente27 : debe estar registrado
```

#### Diseño
`ListaEsperaEnMemoria` implementa `ServicioListaEspera`. Comprueba en `ServicioAdmision` (CU39) que el paciente existe y no admite duplicados del mismo paciente y prueba. `retirarAlConfirmar` ejecuta la acción de confirmar la cita y solo entonces retira la entrada, bajo el mismo bloqueo. La asignación de citas (CU23) lo usará.

```mermaid
classDiagram
direction LR
class ServicioListaEspera {
  <<interface>>
  +anadir(solicitante, entrada) void
  +retirar(solicitante, idPaciente, idPrueba) boolean
  +retirarAlConfirmar(solicitante, idPaciente, idPrueba, confirmar) T
  +listar(solicitante) List~EntradaEspera~
}
class ListaEsperaEnMemoria {
  -admision : ServicioAdmision
  -entradas : List~EntradaEspera~
  -confirmandoCita : boolean
}
class EntradaEspera {
  <<record>>
  idPaciente : String
  idPrueba : String
  prioridad : Prioridad
  fechaSolicitud : LocalDate
}
class Prioridad {
  <<enumeration>>
  URGENTE
  PREFERENTE
  ORDINARIO
}
class ServicioAdmision {
  <<interface>>
  +buscar(solicitante, idPaciente) Optional~DatosPaciente~
}
class Permisos { +exigir(usuario, roles) void }
ServicioListaEspera <|.. ListaEsperaEnMemoria
ListaEsperaEnMemoria --> ServicioAdmision
ListaEsperaEnMemoria ..> Permisos
ListaEsperaEnMemoria o-- EntradaEspera : 0..*
EntradaEspera --> Prioridad
```

```mermaid
sequenceDiagram
actor A as Administrativo
participant L as ListaEsperaEnMemoria
participant P as Permisos
participant M as ServicioAdmision
A->>L: anadir(solicitante, entrada)
L->>P: exigir(solicitante, ADMINISTRATIVO)
L->>M: buscar(solicitante, idPaciente)
alt paciente no registrado
  L-->>A: IllegalArgumentException
else ya está para esa prueba
  L-->>A: IllegalStateException
else correcto
  L->>L: añade la entrada
  L-->>A: confirmado
end
```

```mermaid
sequenceDiagram
actor A as Administrativo
participant L as ListaEsperaEnMemoria
participant C as Acción de confirmar la cita
A->>L: retirarAlConfirmar(solicitante, idPaciente, idPrueba, confirmar)
L->>L: busca la entrada
alt la entrada no existe
  L-->>A: IllegalStateException (no se ejecuta la acción)
else existe
  L->>L: marca que se está confirmando (la lista no se puede modificar)
  L->>C: get()
  alt la acción falla
    C-->>L: excepción
    L-->>A: la excepción (la entrada sigue en la lista)
  else la acción termina
    C-->>L: resultado
    L->>L: retira la entrada
    L-->>A: resultado
  end
end
```

### CU28 – Gestionar las prioridades de las pruebas

Admisión cambia la prioridad y registra su autoría. El servicio actualiza la entrada de espera vinculada mediante CU23 y CU27.
[Diagramas de caso de uso, análisis y diseño](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/blob/4fcacfce85a5f50d2db50aa2a965a5a1cbcdc10a/docs/diseno/CU28.puml)

### CU37 – Integración con SSO

#### Análisis
Un sistema externo de inicio de sesión único identifica al usuario a partir de un token y le asigna un rol. El token puede revocarse.

```mermaid
classDiagram
direction LR
class Actor37["Usuario"] {
  <<actor>>
}
class Sso37["Servicio SSO (externo)"] {
  <<boundary>>
}
class Control37["Control de autenticación"] {
  <<control>>
}
class Usuario37["Usuario autenticado"] {
  <<entity>>
  id
  nombre
  rol
}
Actor37 --> Sso37 : token
Sso37 --> Control37
Control37 ..> Usuario37 : identifica
```

#### Diseño
`ServicioSso` es el puerto de autenticación, y `SsoSimulado` lo implementa con un mapa de tokens a usuarios. Todos los demás módulos reciben un `UsuarioAutenticado` y comprueban su `Rol`.

```mermaid
classDiagram
direction LR
class ServicioSso {
  <<interface>>
  +autenticar(token) UsuarioAutenticado
  +esValido(token) boolean
}
class SsoSimulado {
  -sesiones : Map~String, UsuarioAutenticado~
  +registrar(token, usuario) void
  +revocar(token) void
}
class UsuarioAutenticado {
  <<record>>
  id : String
  nombre : String
  rol : Rol
}
class Rol {
  <<enumeration>>
  PACIENTE
  MEDICO
  ADMINISTRATIVO
  ADMINISTRADOR
}
class AutenticacionException
class AccesoDenegadoException
ServicioSso <|.. SsoSimulado
SsoSimulado o-- UsuarioAutenticado : 0..*
UsuarioAutenticado --> Rol
ServicioSso ..> AutenticacionException
```

```mermaid
sequenceDiagram
participant S as Módulo que recibe la petición
participant O as SsoSimulado
S->>O: autenticar(token)
alt token nulo, vacío, desconocido o revocado
  O-->>S: AutenticacionException
else token válido
  O-->>S: UsuarioAutenticado (id, nombre, rol)
end
```

### CU38 – Integración con la HCE

#### Análisis
Un médico o el propio paciente consultan el historial clínico de un paciente en la historia clínica electrónica (HCE).

```mermaid
classDiagram
direction LR
class Medico38["Médico"] {
  <<actor>>
}
class Paciente38["Paciente"] {
  <<actor>>
}
class Hce38["HCE (externa)"] {
  <<boundary>>
}
class Control38["Control de acceso al historial"] {
  <<control>>
}
class Entrada38["Entrada de historial"] {
  <<entity>>
  idPaciente
  fecha
  descripcion
}
Medico38 --> Hce38 : cualquier paciente
Paciente38 --> Hce38 : solo el suyo
Hce38 --> Control38
Control38 ..> Entrada38
```

#### Diseño
`HceSimulada` guarda las entradas por paciente y aplica la regla de acceso: los médicos ven cualquier historial, un paciente solo el suyo y los demás roles no tienen acceso.

```mermaid
classDiagram
direction LR
class ServicioHce {
  <<interface>>
  +consultarHistorial(solicitante, idPaciente) List~EntradaHistorial~
}
class HceSimulada {
  -historiales : Map~String, List~EntradaHistorial~~
  +agregar(entrada) void
}
class EntradaHistorial {
  <<record>>
  idPaciente : String
  fecha : LocalDate
  descripcion : String
}
class UsuarioAutenticado {
  <<record>>
}
ServicioHce <|.. HceSimulada
HceSimulada o-- EntradaHistorial : 0..*
ServicioHce ..> UsuarioAutenticado
```

```mermaid
sequenceDiagram
actor U as Médico o paciente
participant H as HceSimulada
U->>H: consultarHistorial(solicitante, idPaciente)
alt solicitante nulo
  H-->>U: AccesoDenegadoException
else idPaciente vacío
  H-->>U: IllegalArgumentException
else no es médico ni el propio paciente
  H-->>U: AccesoDenegadoException
else permitido
  H-->>U: copia de las entradas (vacía si no hay)
end
```

### CU39 – Integración con admisión de pacientes

#### Análisis
El personal administrativo o el administrador consultan y registran los datos básicos de un paciente en el sistema de admisión.

```mermaid
classDiagram
direction LR
class Actor39["Personal administrativo / Administrador"] {
  <<actor>>
}
class Adm39["Sistema de admisión (externo)"] {
  <<boundary>>
}
class Control39["Control de admisión"] {
  <<control>>
}
class Datos39["Datos del paciente"] {
  <<entity>>
  id
  nombre
  dni
}
Actor39 --> Adm39 : buscar, registrar
Adm39 --> Control39
Control39 ..> Datos39
```

#### Diseño
`AdmisionSimulada` guarda los pacientes por identificador. Todas las operaciones pasan por la misma comprobación de rol (`ADMINISTRATIVO` o `ADMINISTRADOR`). `ListaEsperaEnMemoria` (CU27) la usa para validar a los pacientes.

```mermaid
classDiagram
direction LR
class ServicioAdmision {
  <<interface>>
  +buscar(solicitante, idPaciente) Optional~DatosPaciente~
  +registrar(solicitante, paciente) void
}
class AdmisionSimulada {
  -pacientes : Map~String, DatosPaciente~
  -comprobar(usuario) void
}
class DatosPaciente {
  <<record>>
  id : String
  nombre : String
  dni : String
}
class ListaEsperaEnMemoria
ServicioAdmision <|.. AdmisionSimulada
AdmisionSimulada o-- DatosPaciente : 0..*
ListaEsperaEnMemoria --> ServicioAdmision
```

```mermaid
sequenceDiagram
actor U as Administrativo o administrador
participant A as AdmisionSimulada
U->>A: buscar(solicitante, idPaciente)
alt solicitante nulo o con otro rol
  A-->>U: AccesoDenegadoException
else idPaciente vacío
  A-->>U: IllegalArgumentException
else permitido
  A-->>U: datos del paciente, o vacío si no existe
end
```

### CU40 – Integración con RIS/PACS

#### Análisis
Un médico o el administrador recopilan las imágenes diagnósticas asociadas a una prueba, almacenadas en el sistema RIS/PACS.

```mermaid
classDiagram
direction LR
class Actor40["Médico / Administrador"] {
  <<actor>>
}
class Ris40["RIS/PACS (externo)"] {
  <<boundary>>
}
class Control40["Control de recopilación de imágenes"] {
  <<control>>
}
class Imagen40["Imagen de estudio"] {
  <<entity>>
  idPrueba
  modalidad
  referencia
}
Actor40 --> Ris40 : id de la prueba
Ris40 --> Control40
Control40 ..> Imagen40
```

#### Diseño
`RisPacsSimulado` guarda las imágenes agrupadas por prueba. La referencia de cada imagen es un identificador de tipo `dicom://...` y no se descarga ninguna imagen real.

```mermaid
classDiagram
direction LR
class ServicioRisPacs {
  <<interface>>
  +recopilarImagenes(solicitante, idPrueba) List~ImagenEstudio~
}
class RisPacsSimulado {
  -estudios : Map~String, List~ImagenEstudio~~
  +almacenar(imagen) void
}
class ImagenEstudio {
  <<record>>
  idPrueba : String
  modalidad : String
  referencia : String
}
ServicioRisPacs <|.. RisPacsSimulado
RisPacsSimulado o-- ImagenEstudio : 0..*
```

```mermaid
sequenceDiagram
actor U as Médico o administrador
participant R as RisPacsSimulado
U->>R: recopilarImagenes(solicitante, idPrueba)
alt solicitante nulo, paciente o administrativo
  R-->>U: AccesoDenegadoException
else idPrueba vacío
  R-->>U: IllegalArgumentException
else permitido
  R-->>U: copia de las imágenes (vacía si la prueba no tiene)
end
```

## Arquitectura general

El proyecto es un build Maven multimódulo (`radiodiagnostico`, POM padre). Cada iteración de la planificación tiene su módulo, y casi todos dependen de `integracion` para la identidad y los datos externos (`it11` todavía no depende de ningún otro). El `cliente` JavaFX no depende de ningún módulo de negocio: habla con los servidores por HTTP y manda el token de sesión (Bearer) en cada petición. Las flechas del diagrama son las dependencias declaradas en los `pom.xml`.

```mermaid
flowchart TB
  subgraph PRES["Presentación"]
    cliente["cliente (JavaFX)"]
  end
  subgraph NEG["Módulos de negocio, por iteración"]
    servidor["servidor · CU33, CU34, CU20 a CU22<br/>/parametros /roles /pacientes"]
    it03["it03 · auditoría CU35, CU36<br/>/auditoria /accesos-clinicos"]
    it07["it07 · solicitudes CU11 a CU13<br/>/solicitudes /seguimientos"]
    it12["it12 · informes de gestión CU30 a CU32<br/>/informes/ocupacion"]
    agendas["agendas · CU14, CU26, CU27<br/>(sin servidor HTTP)"]
    it05["it05 · gestión de citas<br/>(sin servidor HTTP)"]
    it10["it10 · realización e informes clínicos"]
    it11["it11 · seguimiento"]
  end
  subgraph INT["integracion · CU37 a CU40 (simulados)"]
    sso["SSO"]
    hce["HCE"]
    adm["Admisión"]
    ris["RIS/PACS"]
  end
  cliente -. "HTTP + token Bearer" .-> servidor
  cliente -. "HTTP + token Bearer" .-> it03
  cliente -. "HTTP + token Bearer" .-> it07
  cliente -. "HTTP + token Bearer" .-> it12
  it05 --> agendas
  it05 --> it07
  it05 --> servidor
  it10 --> it07
  it10 --> it03
  servidor --> INT
  agendas --> INT
  it03 --> INT
  it05 --> INT
  it07 --> INT
  it10 --> INT
  it12 --> INT
```

**Reglas de la arquitectura**

- **Dependencias en un solo sentido.** `integracion` no depende de nadie. `agendas` no puede depender de `it05`, porque `it05` ya depende de `agendas`. Por eso, para que CU26 rechace cambios con citas activas (D-020), `agendas` definirá una interfaz que `it05` implementará.
- **Integraciones simuladas.** Los sistemas externos (SSO, HCE, admisión y RIS/PACS) se acceden por interfaces (`ServicioSso`, `ServicioHce`, `ServicioAdmision`, `ServicioRisPacs`) y de momento se implementan con simulados en memoria. Sustituirlos por los reales no cambiaría la lógica de negocio.
- **Seguridad en el servicio, no en la pantalla.** Cada operación recibe un `UsuarioAutenticado` y comprueba su `Rol`. Los servidores HTTP (`servidor`, `it03`, `it07` e `it12`) autentican el token con `ServicioSso` y devuelven `401` sin sesión y `403` sin permiso.
- **Persistencia.** Todo se guarda en memoria, sin base de datos.
- **Calidad.** Cada módulo debe cubrir al menos el 75 % de líneas con pruebas, y lo comprueba JaCoCo en `mvn verify`.