## Contenidos
* Documentación Técnica
* Manual de Usuario
## Documentación Técnica

La tienda controlTec cuenta con una base de datos(json), en el que se almacenan los siguientes datos:
* Usuarios:

Aqui se muestran todos los usuarios que estan registrados en la tienda, los cuales son root, alberto y hasbulla.
* Productos:

Podemos observar todos los productos que corresponden solo a la pagina de monitores(6 productos).
* Pedidos:

Es un registro con los pedidos ralizados, asi podemos observar los siguientes campos relacionados con dicho pedido:

    * Nombre de usuario
    * Dirección de envio
    * Numero de tarjeta
    * Y un producto

# Front-end

En la página controlTec, tenemos una página principal con 3 tipos de productos, y en cada tipo de producto podemos encontrar de 7 a 8 productos relacionados con dicho tipo:

Serían las siguientes páginas:

* Pagina principal --> tienda.html
* monitores --> monitores.html
* equipos --> ordenadoresSobremesa.html
* escaneres --> escaneres.html
* login --> Formulario.html
* about --> about.html
* contact --> contact.html
* compra(carrito) --> compra.html
* Confirmacion de compra --> respuestaCompra.html
* Página de error --> error.html
* Bienvenido despues de estar registrado --> permitido.html
* Rechazo a la hora de comprar por user no registrado -->nopermitido.html
* estilos.css
* tipos.css

## Manual de Usuario

### Primer paso:

Con los archivos de mi práctica ya descargados podemos introducir el comando en el terminal "node tienda.js", dentro de la carpeta donde se encuentra el archivo.
### Segundo paso: 

Ejecutar en el explorador el comando: "localhost:9090/tienda.html" y el servidor de ControlTec te permite conectarte a la página principal.

Una vez estes dentro de la página principal, tienes una barra en la parte superior donde puedes acceder facilmente a las siguientes paginas:

* about --> sobre nosotros
* contact --> como contactarnos y una ubicacion con conexión a maps
* Home --> pagina principal en la que te encuentras
* icono carrito --> para comprar
Si estas registrado en nuestra página web, cuando realices una compra te saldrá un mensaje de bienvenido con tu correo, tu usuario, tarjeta, dirección y producto correspondiente.
* login --> para registrarte en la página
Si estas registrado en nuestra página web te saldrá un mensaje de bienvenido con tu correo y tu usuario correspondiente.

Además, cuentas con tres iconos debajo de la barra ya mencionada, los cuales nos guiarán a las 3 paginas de tipos de productos:
* Los que corresponden a monitores --> icono de monitores
* Los que corresponden a equipos --> icono de equipos
* Los que corresponden a escaneres --> icono de escaneres

Por lo tanto, si pasas el raton por alguno de ellos, estos se hacen mas grandes y si le pinchas te lleva a su página correspondiente.

## Autor
* [Alberto Iglesias](https://github.com/aiglesiasd/LTAW-Practicas)
## licencia
![](https://github.com/aiglesiasd/LTAW-Practicas/raw/main/P0/Wiki/licencia.png)
