# Instalación PHP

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

 
