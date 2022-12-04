## Arquitectura implementada
### Infraestructura:
Para la infraestructura se utilizó terraform para levantar un cluster de kubernetes en GCP. Cada uno de los componentes de la aplicación se ven representados en un despliegue o _deployment_ dentro del cluster. Cada uno contiene un service e ingress.
PAra el despliegue e integración continua se realizaron pipelines que autentican frente a SonarCloud y GCP para hacer el test y despliegue respectivamente. Para la autenticación se manejo un JSON con un service Account creado previamente con los permisos de manejo de GKE y del CLI de gcloud.
Es importante recalcar que para el front y back se crearon Dockerfiles cuyas imagenes son almacenadas en un registry de GCloud y así luego poder aplicar cada uno de los templates.

Las plantillas de terraform se encuentran en el siguiente enlace:
https://github.com/Grupo5Uniandes2022/SportApps/tree/main/terraform

Para el backend se crearon los siguientes templates para el despliegue en el cluster:
https://github.com/Grupo5Uniandes2022/SportApps/tree/main/backend/gke

Para el front-end se crearon los siguientes templates para el despliegue en el cluster:
https://github.com/Grupo5Uniandes2022/SportApps/tree/main/frontend/gke


![image](https://user-images.githubusercontent.com/78182538/205501718-70040f97-2076-49ff-a39a-4a12e928ede3.png)

### Aplicación:
Se implementó el proyecto en el cloud provider de Google, GCP. La arquitectura se enfocó en tres componentes principales.

-Front-End Componente Web: Este consiste en un proyecto de Angular dividido en 3 módulos: Autenticación, Salud y Raiz.
Cada uno de estos componentes contienen los componentes necesarios para habilitar las funcionalidades del componente Web. La versión de Angular fue 7.2 y la versión de node para ejecutar este proyecto de Angular es 10. Para mayor información de como ejecutar el proyecto, se encuentra el README en el siguiente [enlace](https://github.com/Grupo5Uniandes2022/SportApps/tree/main/frontend).

Para la integración con Strava se siguió el siguiente enlace y en el componente de health->profile->containers.
[Autenticacion Federada con Strava](https://developers.strava.com/docs/getting-started/)

-Back-End: Este componente se realizó con el framework Nest.JS muy útil para la creación de API's siguiendo el marco de referencia CRUD. Para la implementación se hicieron 7 módulos o entidades para cumplir con la funcioalidad de SportsApp.

El componente _Auth_ está encargado de la autenticación, registro y validación de sesión de los usuarios. _Events_ sirve para crear en el calendario las sesiones de entrenamiento y las citas con los profesionales de la salud o con los proveedores que quieran registrarse en el portal. _Liveness_ es un servicio necesario para el despliegue de los servicios en Kubernetes y hacer el livenessprobe. _Pay_ es para los servicios de pagos que no fueron implementados desde el componente front. _Services_ es para la inscripción de los servicios de los doctores y proveedores en la aplicación. _User Limitations_ es un servicio para el manejo de preferencias del deportista, teniendo en cuenta, sus alimentos preferidos y prohibidos. Por último, _seed_ es para el manejo de licencias en la aplicación, donde el usuario escoge cual es el plan a utilizar. 

Para ejecutar el proyecto siga el paso a paso de este [enlace](https://github.com/Grupo5Uniandes2022/SportApps/tree/main/backend)

-Aplicación Móvil: Esta aplicación se realizó en Flutter, que permite desarrollar una versión tanto para android como para Iphone. Este componente contiene una vista inicial de login, una vista de un menu principal donde están cada una de las funcionalidades y contiene una pantalla para entrenamientos, perfil del deportista, registro de actividad o ejercicio, notificación de alerta, e integraciones.

Para ejecutar el proyecto siga el paso a paso de este [enlace](https://github.com/Grupo5Uniandes2022/SportApps/tree/main/sportsapp_mobile)


