# Catálogo de productos en Java 21

Este repositorio contiene el deber del **Día 2** resuelto. Úsalo como punto de partida del **Día 3** para configurar el despliegue continuo a AWS Lambda.

## 1. Obtén tu copia del proyecto

1. En la parte superior de este repositorio en GitHub, selecciona **Fork → Create fork** para crear tu propia copia. Mantén el nombre `CatalogoJavaECH`.
2. En tu copia, selecciona **Code → HTTPS** y copia la URL. En la terminal, usa esa URL en el comando `git clone`.
3. Abre la carpeta en VS Code con **Archivo → Abrir carpeta**. Debes ver `README.md` y `src`.

```sh
git clone https://github.com/TU-USUARIO/CatalogoJavaECH.git
cd CatalogoJavaECH
```

## 2. Compila y prueba en tu computadora

Abre **Terminal → Nueva terminal** en VS Code. Comprueba que `java -version` y `javac -version` muestran 21. Si falta alguno, instala el [JDK 21 de Eclipse Temurin](https://adoptium.net/temurin/releases/?version=21).

Ejecuta estas dos líneas desde la raíz del proyecto. Funcionan en PowerShell, macOS y Linux.

```sh
javac -encoding UTF-8 -d target/classes src/academy/aws/CatalogoHandler.java src/academy/aws/DemoLocal.java
java -cp target/classes academy.aws.DemoLocal 40
```

La demo simula llamadas a la Lambda y usa el mismo `productos.txt` durante toda la secuencia.

| Prueba | Resultado esperado |
|---|---|
| Crear un monitor con POST | `201` y se guarda el producto |
| Repetir la creación | `409` por ID duplicado |
| Actualizar con PUT | `200` con nombre **Monitor HD** y precio **195** |
| Consultar ese ID con GET | `200` con el producto actualizado |
| Listar con GET sin ID | `200` con los productos iniciales y los guardados |
| Actualizar un ID inexistente | `404` |
| Crear con precio negativo | `400` |

Abre `productos.txt` y comprueba que el ID de la prueba aparece una sola vez con los datos actualizados. Para repetirla, usa un ID libre, por ejemplo `41`.

Probando la lamda 2 para que me actualice los cambios por actions

## 3. Rutas del catálogo
Elige el esquema que coincide con tu ejercicio. Las dos opciones de API Gateway usan el mismo controlador Java y el mismo JAR.

Operación	Con prefijo /productos	Sin prefijo /productos
Listar productos	GET /productos	GET /
Consultar un producto	GET /productos/40	GET /?id=40
Crear un producto	POST /productos	POST /
Actualizar un producto guardado en el TXT	PUT /productos/40	PUT /?id=40
Con prefijo. Crea en API Gateway las rutas GET /productos, POST /productos, GET /productos/{id} y PUT /productos/{id}. Al probar, reemplaza {id} por un número. Lambda recibe el ID en pathParameters.id.
Sin prefijo. Crea las rutas GET /, POST / y PUT /. Envíale ?id=40 a la URL cuando consultes o actualices un producto específico. Lambda recibe el ID en queryStringParameters.id. Usa este mismo formato para las pruebas con Function URL.
Conecta todas las rutas de tu variante a la misma Lambda mediante una HTTP API con integración Lambda proxy 2.0. En Postman, agrega la ruta de prueba después de la URL de invocación de tu etapa.

En POST, envía JSON con id, nombre y precio. En PUT, envía el ID en la URL y un cuerpo como {"nombre":"Monitor HD","precio":195}. POST rechaza IDs duplicados, incluidos los de los productos de ejemplo. PUT actualiza los productos creados en el TXT.

La demo local escribe productos.txt en la carpeta del proyecto. En Lambda, el archivo se escribe en /tmp y cada entorno de ejecución tiene su propia copia. Valida la secuencia de escritura y lectura en local para reproducir los resultados.

## 4. Descarga el ZIP y súbelo a Lambda
4.1._ En GitHub, abre Actions → Catálogo Java · CI/CD → Run workflow. Elige la rama main y deja desmarcado Desplegar el ZIP en AWS Lambda para generar el paquete.
4.2._ En la ejecución exitosa, baja a Artifacts y descarga catalogo-lambda.zip. Para comprobar la descarga, abre el ZIP. En la raíz debe aparecer lib/, con catalogo.jar dentro.
4.3._ En tu función de AWS, ve a Código → Cargar desde → Archivo .zip o .jar y sube catalogo-lambda.zip entero.
4.4 Confirma Java 21 y el handler academy.aws.CatalogoHandler::handleRequest. En Probar, usa un evento de ejemplo de eventos/.

## 5. Genera el JAR en tu computadora
Ejecuta el comando de compilación del paso 2. Luego crea el JAR desde la raíz del proyecto.

jar --create --file target/catalogo-lambda.jar -C target/classes .
jar --list --file target/catalogo-lambda.jar
En el listado deben aparecer academy/aws/CatalogoHandler.class y academy/aws/CatalogoHandler$Producto.class. Regenera el JAR cada vez que cambies el código.

En la consola de AWS, abre tu función en Lambda → Código → Cargar desde → Archivo .zip o .jar y selecciona target/catalogo-lambda.jar. También puedes abrir GitHub → Actions → ejecución del catálogo → Artifacts, descargar catalogo-lambda-jar, extraer la descarga y subir el archivo catalogo-lambda.jar que viene dentro.

Comprueba que el runtime sea Java 21 y que el controlador sea academy.aws.CatalogoHandler::handleRequest. Si Lambda muestra ClassNotFoundException, compara el nombre de clase del error con el controlador de Configuración del entorno de ejecución → Editar. Para este proyecto, jar --list --file catalogo-lambda.jar debe mostrar academy/aws/CatalogoHandler.class y academy/aws/CatalogoHandler$Producto.class. Ejecuta el comando desde la carpeta en la que guardaste el JAR.

En Probar, ejecuta los eventos de ejemplo disponibles en eventos/. Después de integrar las rutas de tu variante en API Gateway, prueba una consulta en Postman. Para comprobar el PUT, primero crea un producto con un ID libre mediante POST.

- Runtime de Lambda: **Java 21**.
- Controlador: `academy.aws.CatalogoHandler::handleRequest`.
- Para API Gateway, usa una **HTTP API** con integración Lambda proxy **2.0**. Registra las rutas de la tabla que quieras probar.

Si necesitas comprobar la integración existente desde **Probar** en Lambda, usa los eventos de ejemplo de la carpeta `eventos/`.

