* Primero que todo ejecutar el endpoint http://localhost:8090/auth/login completando con el body de la respuesta
![imagen](https://github.com/user-attachments/assets/50de861a-d629-44a9-9080-e41b97f33fd5)
Cuando reciben el token recien se logra acceder a los endpoints, ya que a partir de ahora se usa springboot security


Si usan Insommia, Para no tener que copiarlo y pegarlo en el header (como Authorization - Bearer), nosotros ya lo configuramos en Insomnia para  que use la última respuesta del endpoint de login. Por ejemplo para ver los datos de la lista de juegos, en solapa auth elegir la opcion Bearer Token en Token escriben _Response Raw Body_
![imagen](https://github.com/user-attachments/assets/d5e8c667-11af-4618-a1eb-62acfc100107)



Luego en Resquest seleccionan el endpoint del login                                                                                                     
![imagen](https://github.com/user-attachments/assets/c2fafb53-b7e8-4e47-ad6b-b3d118932cd0)


Y al final le dan a Done y ejecutan el endpoint que necesitan