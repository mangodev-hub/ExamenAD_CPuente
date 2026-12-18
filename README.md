# ESCUELA POLITÉCNICA NACIONAL

ESCUELA DE FORMACIÓN DE TECNÓLOGOS

## APLICACIONES DISTRIBUIDAS

ASIGNATURA: Aplicaciones Distribuidas PERÍODO ACADÉMICO: 2026-A

PRUEBA SEGUNDO BIMESTRE

# TÍTULO:

# Replicación y Balanceo



### OBJETIVO

Implementar y verificar el funcionamiento de una arquitectura distribuida mediante Docker Compose, desplegando dos instancias de una aplicación web y configurando la replicación unidireccional de datos entre un nodo primario y un nodo secundario.

### INSTRUCCIONES

#### 1. Desplegar la aplicación web proporcionada mediante Docker Compose.

Crear dos contenedores que ejecuten la misma aplicación web.



<img width="365" height="354" alt="image" src="https://github.com/user-attachments/assets/e0bc63c6-4212-4af3-8393-d9ba9d0031f6" />


Configurar puertos diferentes para acceder a cada instancia.

•

<img width="705" height="1189" alt="image" src="https://github.com/user-attachments/assets/df785c66-63c5-4d40-9ea3-2038530eb1d5" />


*Conectar ambas instancias al nodo primario de la base de datos.*

*•*

<img width="1004" height="260" alt="image" src="https://github.com/user-attachments/assets/b10c7b01-bd96-4771-8bdb-ac7d04237fe9" />


<img width="1004" height="260" alt="image" src="https://github.com/user-attachments/assets/7b1b075b-1a18-4f17-b0e5-09afd7c0006c" />


*Modificar los parámetros de conexión a la base de datos en el código fuente de la*

- aplicación web, de acuerdo con la configuración definida en el archivo docker-

> compose.yml.

#### 2. Configurar dos nodos de base de datos.

Crear dos contenedores utilizando el motor de base de datos utilizado.

- Crear la base de datos informacion.

•

Configurar la replicación unidireccional para la base de datos de informacion entre el

- nodo primario y el nodo secundario. Importar la tabla informacion en el nodo primario.

•

#### 3. Verificar el funcionamiento del sistema distribuido.

Ingresar registros diferentes desde ambas instancias de la aplicación web.

•

<img width="1004" height="321" alt="image" src="https://github.com/user-attachments/assets/b7760e45-8498-4585-863d-e6805b8fe07a" />


<img width="1004" height="321" alt="image" src="https://github.com/user-attachments/assets/b2e53273-d95e-42f4-8134-e1f620a74b9b" />


*Comprobar el almacenamiento de los registros en el nodo primario.*

*•*

<img width="734" height="404" alt="image" src="https://github.com/user-attachments/assets/b43e4e57-5c2e-4fc9-976a-466a14b1ea87" />


Nota: los 3 primeros fueron antes de la replica

Verificar la replicación automática de los registros en el nodo secundario.

•

<img width="598" height="318" alt="image" src="https://github.com/user-attachments/assets/03b801e9-9af8-4968-aac6-fcd80fc3db5d" />


Simular un fallo mediante la detención de uno de los contenedores de la aplicación web.

•

<img width="702" height="299" alt="image" src="https://github.com/user-attachments/assets/97e02cba-6725-4dba-9bf1-6e805222bf7f" />


<img width="1004" height="221" alt="image" src="https://github.com/user-attachments/assets/248dab52-32b8-42f6-8fd2-c8d460103007" />


*Comprobar que la otra instancia continúa operativa y permite registrar nueva información.*

•

<img width="657" height="467" alt="image" src="https://github.com/user-attachments/assets/cc059821-fa0e-45d2-80d0-81811e464b03" />


<img width="647" height="390" alt="image" src="https://github.com/user-attachments/assets/701fa548-1c30-4612-b503-58e6792e307b" />


Verificar que los nuevos registros se replican correctamente después del fallo simulado.

•

<img width="647" height="390" alt="image" src="https://github.com/user-attachments/assets/d9f2bbdf-c322-431b-967b-d6ae18198305" />


### ARQUITECTURA PROPUESTA

<img width="741" height="253" alt="image" src="https://github.com/user-attachments/assets/56625b58-ca19-4515-8abe-8dd18dead8a1" />


### PRESENTACIÓN

Entregar un enlace al repositorio de GitHub o a una carpeta compartida con todos los archivos necesarios para la implementación, ejecución y revisión de la solución.

El repositorio deberá incluir:

Código fuente de la aplicación web.

•

- Archivo Dockerfile.

- Archivo docker-compose.yml.

Archivo README.md o PDF que contenga:

•

Evidencias mediante capturas de pantalla de los siguientes aspectos:

*o*

Funcionamiento simultáneo de los cuatro contenedores.

▪

Registro de información desde ambas aplicaciones web.

▪

Replicación de datos entre los nodos primario y secundario.

▪

Simulación del fallo y funcionamiento de la instancia restante.

▪

Replicación de los registros posteriores al fallo.

▪

#### Las evidencias deberán estar incorporadas y ser visibles directamente en el archivo

README.md.
