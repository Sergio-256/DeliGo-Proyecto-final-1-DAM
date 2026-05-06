# 🍔<ins>PROYECTO_FINAL_DeliGo</ins>
Aplicacion de comida DeliGo Sergio, Antonio, Paula, Mario

<img src="./imagenesdelreadmeMD/LogoDeliGo.jpg.jpeg" width="200">

# DeliGo — App de Comida a Domicilio

Aplicación de escritorio hecha con Maven para pedir comida a domicilio.
Este proyecto está hecho como práctica para el ciclo de DAM.

Se han utilizado el IDE Intellij idea para realizar el codigo y una Instancia aws EC2 
para albergar la base de datos mysql.

## Estructura del proyecto

```
Deligo_Java/
├── pom.xml                        ← Configuración Maven
├── bdadeligo.sql                  ← Script completo de la base de datos
└── src/main/
    ├── java/com/deligo/
    │   ├── MainApp.java             ←  Ejecutable de la aplicación
    │   ├── model/                   ← Clases objeto
    │   │   ├── Usuario.java
    │   │   ├── Plato.java
    │   │   ├── Pedido.java
    │   │   └── LineaPedido.java
    │   ├── dao/                     ← Acceso a datos (JDBC)
    │   │   ├── UsuarioDAO.java
    │   │   ├── PlatoDAO.java
    │   │   └── PedidoDAO.java
    │   ├── controller/              ← Cintrolador de los fxml
    │   │   ├── LoginController.java
    │   │   ├── MenuController.java
    │   │   ├── CartController.java
    │   │   ├── TrackingController.java
    │   │   └── AdminController.java
    │   └── util/
    │       ├── DatabaseConnection.java
    │       ├── SessionManager.java
    │       ├── SceneManager.java
    │       └── CartManager.java
    └── resources/com/deligo/
        ├── fxml/                    ← Vista en Scene Builder
        │   ├── Login.fxml
        │   ├── Menu.fxml
        │   ├── Cart.fxml
        │   ├── Tracking.fxml
        │   └── Admin.fxml
        └── css/                     ← Modificador de la vista
            └── main.css
```

## ⚙️ Patrón MVC

| Capa | Tecnología | Archivos |
|------|-----------|----------|
| **Modelo** | Java POJOs + JDBC | `model/`, `dao/` |
| **Vista** | FXML + CSS | `resources/fxml/`, `resources/css/` |
| **Controlador** | JavaFX Controllers | `controller/` |

## Cómo ejecutar el proyecto

### Si tienes el programa entero en tus manos

- El ejecutable de la aplicación es MainApp  (java)
````
DeliGo/src/main/java/com.DeliGoClasses/MainApp.java
````

### Requisitos

* Node.js instalado
* Scene Builder instalado
* Internet para poder conectarse a la instancia aws
* IDE capaz de ejecutar el código
* JDK+17
### Pasos

```bash
cd Deligo
npm install
npm start
```

Se abrirá la aplicación automáticamente.

---

## Crear el .exe

```bash
npm run build
```

El archivo se genera en la carpeta `dist/`.

## Usuarios de prueba

| Rol | Email                | Contraseña |
|---------|----------------------|---------|
|Cliente  | cliente@foodrush.com | `123456`  |
|Admin    |  admin@foodrush.com  | `123456789s` |

## Funcionalidades

### Usuario

* Registro e inicio de sesión
* Ver menú de comida
* Buscar platos
* Ver información nutricional
* Añadir productos al carrito
* Hacer pedidos
* Ver estado del pedido
* Chat con repartidor

### Administrador

* Ver pedidos
* Cambiar estado de pedidos
* Gestionar platos
* Ver usuarios

### Repartidor

* Ver sus pedidos
* Camiar el estado de sus pedidos
* Responder mensajes enviados por el cliente
* Ver el detalledelpedido
* Ver los pedidos pendientes y entregados que tiene

## Datos

Los datos se guardan en local en:

```
documents/Deligo
```
## 🗄️ Base de datos

El script `bdadeligo.sql` incluye:
- **13 tablas** normalizadas (3FN)
- **1 vista**: `resumen_pedidos`
- **1 trigger**: `trg_auditoria_estado` — audita cambios de estado
- **1 procedimiento**: `calcular_total_pedido` — calcula subtotal + IVA + envío
- **Datos de ejemplo** con 12 platos, usuarios, pedidos y valoraciones

---

## Objetivo del proyecto

El objetivo es simular una aplicación real de pedidos de comida aplicando:

* Programación
* Interfaces
* Gestión de datos
* Gestion de tiempo y tareas
* Idiomas
* Documentacion clara
---

## 🧱 Clases Objeto 
````
./com.DeliGoClasses/model/
````
#### Se definen las clases a partir de la base de datos implementada en la aplicacion :

- Al entrar tendras que registrate con tu usuario de tipo cliente o admin

- Se pueden ver los diferentes platos y separarlos por su categoria

- Puedes realizar pedidos con los platos y las cantidades que quieras

- Puedes ver tu carrito para ver los articulos guardados y pedirlos

- Se puede ver los pedidos que has realizado y enviar mensajes o llamar al repartidos y así saber como va la comida
---

## 📲 Clases DAO 
````
./com.DeliGoClasses/DAO/
````
#### Conectores con la base de datos, ejecutan las consultas a estas

- Se ejecutan las consultas a la base de datos para obtener los datos

- Se extienden de la clase DatabaseConnection en ./util/ la que establece la conexion primaria a esta

- Cada llamada es un metodo que se puede llamar en otras clases
---

## 🚧 Clases  Controller
````
 ./com.DeliGoClasses/Controller/
````
#### Clases que simulan el codigo del Scene Builder conectados a los fxml

- Convierten los elementos de laspantallas en codigo que puedes programar

- Se declaran metodos para saber que accion realizar al interactuar con cada elemento de la pantalla

- En estas clases se llaman a los metodos de las clases DAO para conectar la base de datos con Scene Builder

- Estas se conectan con las clases **manager** donde se realizan acciones extra para el funcionamiento de la aplicacion

- Conecta  a AlertUtil donde se encuentran las diferentes alertas que existen
---

## 🥽 Archivos FXML
````
./resources/com.DeliGoClasses/fxml
````

#### Archivos donde se guarda la informacion de la pantalla de Scene Builder en formato fxml

- Aqui se renderizan todos los objetos de las pantallas

- Puedes abrir Scene Builder desde ellos para una mayor facilidad a la hora de crear los objetos

- Hay 5 de ellos, cada uno representa una pantalla
---

## 🎨 CSS Aspecto visual
````
./resources/com.DeliGoClasses/css
````
#### Al ejecutarse la aplicacion el Controller recibe informacion de los fxml pero tambien del css para agregar mas variedad de estilos

- Documento que define los aspectos visuales mas allá del Scene Builder

- Se utiliza en las clases Controller a la hora de ejecutar la aplicación
---

## 🧩 pom.xml
````
./{src
````
#### Archivo donde se encuentran las dependencias necesarias para hacer funcionar el proyecto

---
 # Funcionamiento de las pantallas

## Login
````
Login.fxml
````
<img src="./imagenesdelreadmeMD/ziniciarsesion.png" width="700">

### **Opciones de la página :**

- Iniciar sesion escribiendo los datos a mano
- Iniciar sesion con el demo Cliente que son datos preestablecidos
- Iniciar sesion con el demo Admin que son datos preestablecidos
- Registrarte creando una cuenta nueva

---

- Al poner los datos erroneamente al iniciar sesion te saldrá un mensaje de error
- Al registrarte no puedes pones datos UNIQUE que sean iguales que alguno puesto anteriormente.
---

## Menu del cliente
````
Menu.fxml
````
<img src="./imagenesdelreadmeMD/zclientemenu.png" width="700">

### **Opciones de la página :**

- Observar los platos, cada botón es un tipo de plato
- Puedes buscar el plato por el nombre con la barra de buscar arriba
- Al darle al boton naranja este producto se añadirá al carrito
- Si pulsas en la tarjeta del producto, esta se abrirá y podrás ver su porcentaje de componentes y añadir al carrito los que quieras
- Ve a la pestaña de carrito o pedidos para ver tus productos guardados y pedidos realizados
- Cierra sesion abajo a la izquierda

---
## Carrito del cliente
````
Cart.fxml
````
<img src="./imagenesdelreadmeMD/zclientecarrito.png" width="700">

### **Opciones de la página :**

- Puedes ver los productos que has guardado en el carrito, ves el nombre, la cantidad y su precio
- Puedes eliminar los productos del carrito o añadir mas de cada uno
- A la derecha se ve el precio del producto y sus extras mostrando el total de los productos
- Al cliquear sobre un producto se vera el costo total de solo ese pedido
- Puedes ir al menu y a los pedidos
- Puedes cerrar sesión
- Dale a confirmar pedido para realizarlo el cual se guardará en pedidos y te enviará a es pantalla automáticamente

---

## Pedidos del cliente
````
Tracking.fxml
````
<img src="./imagenesdelreadmeMD/zclientepedidos.png" width="700">

### **Opciones de página :**

- Puedes ver los pedidos que has realizado y el coste de este
- Al pulsar sobre un pedido podras ver el estado de este y el repartidor que lo lleva
- Puedes enviar un mensaje o llamar al repartidor para obtener mas informacion
- Puedes ir al menu y al carrito
- Puedes cerrar sesión

---

## Panel del Administrador
````
Admin.fxml
````

<img src="./imagenesdelreadmeMD/zpaneladminpedidos.png" width="700">

### **Opciones de pantalla :**

- Puedes ver los pedidos realizados, los menus y los repartidores en 3 bloques diferentes
- Actualiza la página para ver las mas recientes novedades o cambios en los datos
- Arriba se pueden ver los pedidos del dia, los ingresos, la cocina y la valoracion media de la aplicación
- Cierra sesión para salir
---

## Panel del repartidor
````
Repartidor.fxml
````

<img src="./imagenesdelreadmeMD/zpanelrepartidor.jpg" width="700">

### **Opciones de pantalla :**

- Ver los pedidos que se te han asignado
- Actualizar el estado de los pedidos
- Ver el detalle del pedido
- Leer y responder los mensajes que te envia el cliente en cada pedido
- Cerrar sesion abajo a la izquierda
  
---

## Elementos principales utilizados

| Nombre | función |
|-|-|
| Intellij Idea | IDE principal para ejecutar y programar la aplicación |
| MySQL HeidiSQL | Motor de base de datos donde se crea la base de datos |
| AWS EC2 | Instancia donde se ingresa la base de datos acabada para tenerla en web |
| Scene Builder | Programa para renderizar las pantallas de la aplicaciones |
| Imagenes Locales | Una carpeta en local para cargar las imagenes de la aplicación |
---

---
