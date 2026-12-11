# Análisis y diseño

Esta página reúne los diagramas UML de análisis y diseño del proyecto, organizados por caso de uso. Los diagramas de análisis representan los conceptos del dominio, sus relaciones y responsabilidades. Los de diseño muestran cómo colaboran las clases y los componentes para realizar cada caso de uso.

> **Cómo ver los diagramas a tamaño completo.** La wiki ajusta las imágenes al ancho de la página. Para leer las etiquetas y los detalles, haz clic derecho sobre el diagrama y selecciona **«Abrir imagen en una pestaña nueva»**.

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
