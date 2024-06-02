Welcome to the gamerly-backend wiki!
## Ejecutar docker para levantar el proyecto
`Iniciar la app de docker desktop` para activar el daemon

En su terminal favorita en la carpeta del proyecto

`docker compose up -d`

Nota: Si tiene otros containers que apunta a otros puertos, por favor apague el container que esta en ese mismo puerto

Luego para ingresa a pg Admin ingresan a esta pagina 

`**http://localhost:5051/login?next=/browser/**`
![image](https://github.com/Siuss/gamerly-backend/assets/63320128/fa1a8cf3-0de0-4cb4-8fce-aae131d95c8a)

`username: proyecto@gamerly.com`

`password: admin`

Al ingresar dar click en add new server
![image](https://github.com/Siuss/gamerly-backend/assets/63320128/0f755aa8-4b2a-4e45-9e38-63a28a9f1cac)

![image](https://github.com/Siuss/gamerly-backend/assets/63320128/0013edb3-8816-42c9-867b-42db1ed87c10)

ingresan el nombre gamerly

![image](https://github.com/Siuss/gamerly-backend/assets/63320128/607d5b97-b851-4e1c-964c-e980a3334dca)

luego van a la pestania connection y se ingresa `_gamerly_sql_` 

y como username y password es _`postgres`_
