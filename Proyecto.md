# Diagrama de Flujo

![Diagramadeflujo](https://photos.app.goo.gl/82NaveGJultYnIlE2)
![Diagramadeflujo2](https://photos.app.goo.gl/fOft1HirM9NTdiFk1)

## Clases Incluidas

### Main.Class
### Contiene el menú que muestra las diferentes opciones disponibles como:

1. Cargar configuracion
2. Subir Estadp
3. Obtener NewsFeed
4. Obtener Wall
5. Compartir Link
6. Salir

### Utils.class

Contiene los siguientes métodos:

* ObtenerAccessTokens : método para obtener el token de acceso y realizar las conexiones para el login en facebook.
* saveProperties: método que guarda las propiedades.
* loadPropertiesFromFile: método que carga las propiedades contenidas en el archivo fbcdm4j.properties.
* configurarfacebook: método que realiza las configuraciones necesarias para cargar la instancia de facebook.
* publicar estado: método que publica estados en el perfil.
* compartirlink: método que comparte links en el perfil.
* savePosts: método que guarda el resultado obtenido de newsfeed y wall dentro de sus respectivos archivos. 

 