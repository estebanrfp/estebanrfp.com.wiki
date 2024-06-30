{
    "title": "Babel es un transpilador para escribir la próxima generación de JavaScript hoy.",
    "slug": "babel-transpiler",
    "image": "https://i.imgur.com/0e0BZrE.jpg",
    "postDate": 1470951201312,
    "lastUpdate": 1692881157306,
    "tags": [
        "babel",
        "javascript"
    ],
    "published": true,
    "description": "Babel transforma JavaScript de próxima generación para hacerlo compatible con los navegadores actuales.",
    "authors": [
        "568ad9e942c2199d3f3253a6"
    ],
    "content": "ECMAScript 2015, comúnmente conocida como \"ES6\", es la versión actual de la especificación estándar del lenguaje ECMAScript. \nEn este artículo veremos cómo utilizar Babel, un transpiler de JavaScript, para aquellos que quieran probar ES6 con antelación.\n\n**Babel transpiles ES6 to ES5**\n\nDiferencia entre compilar y un transpiler.\n\nLa **compilación** toma de código fuente escrito en un lenguaje transformándolo en otro.\n\n**Transpiling** toma el código fuente escrito en un lenguaje transformándolo en un código que tiene un nivel similar de abstracción.\n\n**Configuración de Babel**\n\nBabel requiere Node.js y NPM instalados en el sistema. Si no los tiene, instale previamente. \n\nLa instalación se puede hacer simplemente ejecutando el código siguiente en una línea de comandos:\n\n    $ npm install -g babel\n\nAhora podemos ejecutar Babel como:\n\n    babel script.js\n    \n**Linting ES6**\n\nInstalamos ESlint + babel-eslint juntos.\n\n    $ npm install -g eslint babel-eslint\n    \nAhora puede ejecutar JSlint en una línea de comandos.\n\n    eslint script.js\n    \nConfigurar eslint\n\n    eslint --init\n    \nPuede configurar algunas reglas en un archivo .eslintrc bajo el directorio raíz.\n\n    .eslintrc\n\n    {\n      \"parser\": \"babel-eslint\",\n      \"rules\": {\n        \"strict\": 0\n      }\n    }\n\nHay muchas más reglas, se pueden encontrar en la [lista de reglas disponibles - ESLint -](https://eslint.org/docs/rules/)\n\n**Usando Babel**\n\nVamos a ver cómo funciona Babel en un código de ejemplo simple.\n\n    var odds = evens.map(v => v + 1);\n    var nums = evens.map((v, i) => v + i);\n\nCódigo ES5 transpilado por Babel.\n\n    $ babel sample.js\n    \n    // Expression bodies\n    \"use strict\";\n    \n    var odds = evens.map(function (v) {\n        return v + 1;\n    });\n    var nums = evens.map(function (v, i) {\n        return v + i;\n    });\n\nBabel tiene una página [Try it out](https://babeljs.io/repl/) , que permite comprobar su conversión en tiempo real.\n\n"
}