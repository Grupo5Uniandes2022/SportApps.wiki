# Definición de Actions como Pipelines de Control
Se definieron cuatro pipelines principales:
- FrontEnd CI: En este pipeline se ejecutarán las pruebas unitarias en un primer alcance con el objetivo de asegurar la calidad del código que se encuentre en producción o en la rama "master". Este pipeline solo se ejecutará si cumple con la condición de que el cambio se haga en el directorio frontend del repositorio y la operación sea un pull_request. 
![image](https://user-images.githubusercontent.com/78182538/197446362-dfdf2e58-3464-485e-9270-e81d27fac134.png)
- BackEnd CI: Como en el anterior solo se harán las pruebas si y solo sí hay cambios en el directorio backend y hacen pull_request.
![image](https://user-images.githubusercontent.com/78182538/197446506-47b8784f-1371-4714-8463-dcacda4120db.png)
- FrontEnd Deploy: Este pipeline requiere de unas etapas más complejas al conectarse con GCP y hacer el despliegue de los yaml en el cluster de GKE. Para esto es necesario definir una etapa del pipeline que autentique frente a GKE y pueda primero subir la imagen con un Dockerfile a un repositorio de GCP y además hacer el deployment en el GKE aplicando unos YAML previamente configurados.
[Pipeline de Deployment a GKE](https://github.com/Grupo5Uniandes2022/SportApps/blob/main/.github/workflows/frontend-deploy.yml)
- BackEnd Deploy: Se maneja la misma lógica con el Front dado que se utiliza Node como base para la construcción y GKE recibe los mismos comandos de aplicar los YAML. Los cambios en este punto van relacionados con el Dockerfile y los YAML a aplicar son distintos.
- Terraform: Este pipeline integra las plantillas de Terraform con la aplicación automática de los comandos. Sin embargo, este pipeline no se quiere automatizar con la rama master porque un mínimo cambio en la infraestructura puede afectar la disponibilidad y confiabilidad, por tanto debe ser mas controlado y ejecutarse de manera manual.
-Sonarcloud: Por último, se creo un pipeline para la inspección de código con Sonar Cloud e identificar bugs y deuda técnica, así como la cobertura, una vez se suba código nuevo.

## Project GCP

![image](https://user-images.githubusercontent.com/35436861/196098220-40d49d7e-9e2e-421b-a80b-7a9aaefc3c1d.png)

## Service Account

![image](https://user-images.githubusercontent.com/35436861/196098414-bcca1afa-200c-4c26-a91e-a451c1a2cca3.png)


### Details

![image](https://user-images.githubusercontent.com/35436861/196098509-360577f0-9456-4411-bebe-88563f19a844.png)

### Permisions

![image](https://user-images.githubusercontent.com/35436861/196098556-d3501673-16a7-4dda-88c0-6b1d631cfc3c.png)


### Key

![image](https://user-images.githubusercontent.com/35436861/196098622-d2793f46-a47b-46ef-9e46-3e6683c93f2d.png)


## IAM

![image](https://user-images.githubusercontent.com/35436861/196098705-db286371-9f77-4e44-89df-aa200dac1e34.png)


## Tasks for CI

![image](https://user-images.githubusercontent.com/78576562/196096161-c47412b5-791e-470f-b280-faf66ea7e3a9.png)


