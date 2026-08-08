

# MoviesApp
Aplicación de ejemplo que muestra un enfoque de arquitectura de producción.
La lógica de navegación es controlada por el `Coordinator` [Mi explicación](https://medium.com/blacklane-engineering/coordinators-essential-tutorial-part-i-376c836e9ba7). El Coordinator utiliza `Factory` para la construcción de módulos y `Router` para la acción de 'push'.
En este ejemplo tenemos 2 módulos para la búsqueda y para MovieList. Cada módulo consiste en `Presenter` (que orquesta la lógica de negocio), `Repository` (responsable del almacenamiento y la comunicación con el servidor) y `ViewController` (responsable de la interacción con el usuario, pasivo, solo notifica al presenter lo que está ocurriendo).
`Presenters` están cubiertos por pruebas unitarias.
`ViewModel` se usa para preparar los datos para la representación de las celdas y cargar las imágenes.

##Actualización: Se añadieron clases Mock para verificar el orden de las funciones y los parámetros

##Pods
- [TableKit](https://github.com/maxsokolov/TableKit) TableKit es una biblioteca genérica súper ligera pero potente que te permite construir vistas de tabla complejas de manera declarativa y con seguridad de tipos.
- [Alamofire](https://github.com/Alamofire/Alamofire) Biblioteca de red HTTP escrita en Swift.
- [SwiftyUserDefaults](https://github.com/radex/SwiftyUserDefaults) SwiftyUserDefaults hace que el uso de los valores predeterminados del usuario sea más agradable al combinar una API Swifty expresiva con los beneficios de la tipificación estática. Define tus claves en un solo lugar, usa tipos de valor fácilmente y obtén seguridad adicional y cómodas verificaciones en tiempo de compilación gratis.
- [Unbox](https://github.com/JohnSundell/Unbox) Unbox es un decodificador JSON para Swift fácil de usar.
- [MBProgressHUD](https://github.com/jdg/MBProgressHUD) Clase para iOS que se integra fácilmente y muestra un HUD translúcido con un indicador y/o etiquetas mientras se realiza trabajo en un hilo en segundo plano. El HUD está diseñado como un reemplazo para el no documentado y privado UIProgressHUD de UIKit, con algunas características adicionales.
