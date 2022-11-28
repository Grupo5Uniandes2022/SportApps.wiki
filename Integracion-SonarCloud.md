# Integracion con SonarCloud

Se procede a realizar la separacion de repositorios para poder hacer la integracion con SonarCloud

## En este primer espacio encontramos el repositorio del BackEnd

Solucionamos esta integracion con [Jest](https://jestjs.io/docs/getting-started)

![image](https://user-images.githubusercontent.com/35436861/204192177-2785dbd7-fe2d-4cb1-b297-b9f02ae39d07.png)

## En este segundo espacio encontramos el repositorio del FrontEnd

Solucionamos esta integracion con [Karma](https://angular.io/guide/testing)

![image](https://user-images.githubusercontent.com/35436861/204192240-96adb13d-8e10-49f2-a04c-32d9829dbbe4.png)

### Requerimos realizar un paso adicional con un parametro sed para resolver un bug de karma de path relativos en el reporte lcov.info que crea karma.

`      - name: Seed lcov
        run: sed -i 's+/home/runner/work/SportAppsFront/SportAppsFront/++g' coverage/lcov.info
`
### Resultado de la integracion
![image](https://user-images.githubusercontent.com/35436861/204192036-d6b4e1de-2919-43af-b32e-5a5c2bbdf112.png)
