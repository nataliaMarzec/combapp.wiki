# Iniciando..

~~~

***

## Iniciando: 

- crear archivos .gitignore y md

 1- Instalar Nodejs y Curl: 

~~~
  sudo apt-get install curl

  curl -sL https://deb.nodesource.com/setup_11.x | sudo -E bash -
sudo apt-get install -y nodejs 

  curl -sS https://dl.yarnpkg.com/debian/pubkey.gpg | sudo apt-key add -
echo "deb https://dl.yarnpkg.com/debian/ stable main" | sudo tee /etc/apt/sources.list.d/yarn.list
sudo apt-get update && sudo apt-get install yarn 
~~~
 2- crear folder backend 'mkdir backend'

 3- crear package.json 'npm init' en folder backend. Luego configurarlo con los datos del proyecto.

 4- Instalar Express y body-parser 'npm install express body-parser --save'

 5- Instalar ORM Sequelize npm install --save sequelize

 6- Instalar cliente de Sequelize npm install --save-dev sequelize-cli para manejar seeders 
 
 7- Instarlar Morgan y Nodemon npm  install - g morgan nodemon --save

