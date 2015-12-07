## Configuración para desplegar la aplicación en diferentes ambientes.

Crear el archivo **config.js** en el directorio $HOME/.ambienta2mx, ejemplo: /Users/egjimenezg/.ambienta2mx/config.js.  

### Estructura del archivo config.js  

### config.js
```javascript
var Config = {
  /* @if ENVIRONMENT=='dev' */
  smartOwlUrl:'place development urls here',
  fastEagleUrl:'',
  hardAntUrl:''
  /* @endif */
  /* @if ENVIRONMENT=='prod' */
  smartOwlUrl:'place production urls here',
  fastEagleUrl:'',
  hardAntUrl:''
  /* @endif */ 
};

module.exports = Config;
```