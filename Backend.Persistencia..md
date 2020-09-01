Comenzando a persistir ...
***
***

1. Instalación:
   
   `npm install --save sequelize`
    
   `npm sequelize --version`     :arrow_right:  6.14.5
    
   `npm install mysql2` 

   `npm install --save-dev sequelize-cli`

2.Otorgar privilegios a db:

~~~
   mysql> create user 'nat' identified by 'miPassword';

   mysql> grant all privileges on combapp.* to nat;
~~~       
             
 3.Cliente Sequelize:

![comandosSequelize](https://user-images.githubusercontent.com/43456410/88246335-94054c00-cc70-11ea-9682-10d510559cc7.jpg)


*****

## Entonces...
***
***
Para crear una entidad por ejemplo Venta la defino dentro de backend de la siguiente manera:

´´´javascript

"use strict";
const { Sequelize, Op, Model } = require("sequelize");
const {Cliente}    = require("./sequelizeConnection")
module.exports = function (sequelize, DataTypes) {
  const Venta = sequelize.define(
    "Venta",
    {
      fecha: DataTypes.DATE,
      facturado: DataTypes.BOOLEAN,
      saldoCobrado: DataTypes.INTEGER,
      montoSinCobrar: DataTypes.INTEGER,
      tipoDePago: DataTypes.STRING,
    },

    {
      tableName: "Ventas",
      modelName: "Venta",
    }
  );


  








    console.log("SOY VENTA:", Venta === sequelize.models.Venta);

  return Venta;
};

´´´

        

