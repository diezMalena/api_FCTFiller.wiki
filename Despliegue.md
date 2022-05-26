# Instalar PHP

1. Actualizamos el sistema.
   - sudo apt update
2. Instalamos php.
   - sudo apt install php
3. Comprobamos la vesión instalada:
   - php -version

# Instalar MySQL

1. Actualizamos el sistema.
   - sudo apt update
2. Instalamos el paquete MySQL server.
   - sudo apt-install mysql-server
3. Ponemos la contraseña para el usuario root.
4. Ejecutamos:
   - mysql_secure_installation
5. Le daremos a todas que sí, menos a la que permite al usuario root conectarse remotamente, la de usuarios anónimos y la de cambiar la contraseña, ya que nosotros ya la cambiamos en pasos anteriores.

### Configuración MySQL

1. Accedemos a la consola mysql.
   - mysql -u root -p
   - use mysql
2. Primero vamos a comprobar el estado de las variables relaccionadas con los requisitos de las contraseñas.
   - SHOW VARIABLES LIKE 'validate_password%';
3. Debemos cambiar dos de los parametros para que se nos permita poner la contraseña que queramos.
   - SET GLOBAL validate_password_policy=LOW; o SET GLOBAL validate_password.policy=LOW;
   - SET GLOBAL validate_password_length=1; o -SET GLOBAL validate_password.length=1;
4. Ahora crearemos usuarios con sus permisos (hacer esto por cada usuario).
   - CREATE USER 'david'@'%' IDENTIFIED BY 'david';
   - GRANT ALL PRIVILEGES ON *.* TO 'david'@'%' WITH GRANT OPTION;
   - FLUSH PRIVILEGES;
5. Ahora esta todo listo, podemos salirnos de mysql.
   - quit;

 # Instalar phpMyAdmin

1. Actualizamos el sistema.
   - sudo apt update
2. Instalamos phpmyadmin.
   - sudo apt install phpMyAdmin
3. A continuación se nos mostrarán estas ventanas.
   
   - apache2 (pulsamos espacio)  -> Aceptar  
     ![image](https://user-images.githubusercontent.com/91257115/170444465-edcccee9-144c-4181-acf4-2cd26c306013.png)

   - Si.  
    ![image](https://user-images.githubusercontent.com/91257115/170445078-e1353be3-a7d6-4f94-878d-42be8fe401f5.png)

   - Introducimos la contraseña y la repetimos en la siguiente pantalla.  
    ![image](https://user-images.githubusercontent.com/91257115/170445167-f6f406d1-90ca-4516-95a0-3401079fb998.png)

4. Añadimos esta línea al final en el archivo apache2.conf que se encuentra en etc/apache2.  
   ![image](https://user-images.githubusercontent.com/91257115/170446120-efaa4a2c-2ca2-4d5c-a7e9-d71c4b6d03ad.png)

5. Como reconfigurar phpMyAdmin.
   - sudo dpkg-reconfigure phpmyadmin

### Errores encontrados

- En phpmyadmin me han surgido estos dos errores que se solucionan a la vez.  
![image](https://user-images.githubusercontent.com/91257115/170448326-63a40ed5-1aba-4fd8-a6e5-42561945044b.png)

1. Primero ingresamos en mysql como root
   - mysql -u root -p
2. Creamos el usuario phpmyadmin así. 
   - CREATE USER 'pma'@'localhost' IDENTIFIED BY 'tu contraseña';
3. En el archivo config.inc.php (que depende de si estás configurando un xampp estará en xampp/phpMyAdmin/config.inc.php,  o si estás desde    un linux en /etc/phpmyadmin/config.inc.php) cambiamos estas dos líneas.
   - $cfg['Servers'][$i]['controluser'] = 'phpmyadmin';
   - $cfg['Servers'][$i]['controlpass'] = 'tu contraseña';
4. Por último reiniciamos el servicio de MySQL con systemctl restart mysql.service.
---
- Otro error muy común es que, cuando estas intalando phpMyAdmin no te permita ingresar la contraseña que has elegido por que no satisface
  los requisitos de contraseñas, esto es lo que debes hacer:

1. Primero ingresamos en mysql como root.
   - mysql -u root -p
   - use mysql
2. Comprobamos el estado de las variables de requisitos de contraseñas y como podeís ver, no están como las habiais dejado.
   - SHOW VARIABLES LIKE 'validate_password%';
3. Las volvemos a configurar.
   - SET GLOBAL validate_password_policy=LOW; o SET GLOBAL validate_password.policy=LOW;
   - SET GLOBAL validate_password_length=1; o -SET GLOBAL validate_password.length=1;
4. Salimos de mysql.
   -quit;
5. Volvemos a reconfigurar phpMyAdmin.
   - sudo dpkg-reconfigure phpmyadmin