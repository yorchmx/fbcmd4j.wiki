### **Diagrama de Flujo**

![Diagrama de flujo FBcmd4j](https://user-images.githubusercontent.com/58120477/69910344-aa078900-13cf-11ea-8d70-1e121224347d.png)

### **main**

Clase contenedora del método main, menú de opciones, proceso de autenticación, exportación de datos a archivo .txt

### **Variables**

appId
app Id de aplicación de Facebook

appSecret
app Secret de aplicación de Facebook

appToken
app Token de aplicación de Facebook

redU
redireccionamiento de página web en cuanto el login sea exitoso

### **Métodos**

Método principal
imprime menú en cuyas opciones incluye la solicitud del acces tokenmediante el log in del usuario, obtiene newsfeed, obtine wall, publica estado y link

askToSaveFile
Método que exporta datos a archivo txt

### **utils**

Clase contenedora de métodos secundarios de impresión de datos y escritura de archivo exportado

### **Métodos**

printPost
Imprime contenido de cada post ya sea wall o newsfeed

savePostToFile
Crea archivo txt y escribe datos de wall o newsfeed requeridos!