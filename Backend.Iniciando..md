# Iniciando..
***
***

 1- Crear archivos .gitignore y md .

 2- Agregar licencia MIT.

 3- Instalar Nodejs , Curl y Yarn: 
~~~
  sudo apt-get install curl

  curl -sL https://deb.nodesource.com/setup_11.x | sudo -E bash -
sudo apt-get install -y nodejs 

  curl -sS https://dl.yarnpkg.com/debian/pubkey.gpg | sudo apt-key add -
echo "deb https://dl.yarnpkg.com/debian/ stable main" | sudo tee /etc/apt/sources.list.d/yarn.list
sudo apt-get update && sudo apt-get install yarn 
~~~

 4- crear folder backend `mkdir backend`

 5- crear package.json `npm init` en folder backend. Luego configurarlo con los datos del proyecto.

 6- Instalar Express y body-parser `npm install express body-parser --save`

 7- Instalar ORM Sequelize `npm install --save sequelize`

 8- Instalar cliente de Sequelize `npm install --save-dev sequelize-cli` para manejar seeders 
 
 9- Instalar Morgan y Nodemon `npm  install - g morgan nodemon --save`
 
 10- Instalar base de datos Mysql2 `npm install --save mysql2`

 11- Para crear un proyecto vacío que contenga los seeders ejecutar `npx sequelize-cli init`
