#Primeras instalaciones:

***

## Iniciando: 

- crear archivos .gitignore ,md , lincencia MIT

 * Intalar: 
~~~

  sudo apt-get install curl

  curl -sL https://deb.nodesource.com/setup_11.x | sudo -E bash -
sudo apt-get install -y nodejs 

  curl -sS https://dl.yarnpkg.com/debian/pubkey.gpg | sudo apt-key add -
echo "deb https://dl.yarnpkg.com/debian/ stable main" | sudo tee /etc/apt/sources.list.d/yarn.list
sudo apt-get update && sudo apt-get install yarn 
~~~

  - A falta de visualCode:
  `sudo snap install --classic code`
 
     <Babel Javascript para syntax highligthing

     <ESLint checkeos de código

     <Git Blame y GitLens integraciones con git

     <Prettier - Code Formatter code formater

## **BACKEND**

  - Para levantar el servidor :
     ~~~
      npm init
      node server
     ~~~

  - Y desde el browser se invoca a [http://localhost3008].

  - test: `npm install --save-dev jest`
  
  - Convertir server en RestServer :

     + agregar el módulo para obtener el body del request facilmente: `npm install express body-parser --save`




 ## __FRONTEND__  (otra opción yarn)

~~~
         npm install 

         npx create-react-app frontend 

         cd frontend 

         npm start 
~~~

- CORS(agregado al server) es la tecnología que permite esta comunicación, consiste en ciertos encabezados en los pedidos http:

  ~~~
     npm i --save cors

     npm i --save react-router-dom

    ~~~
   
