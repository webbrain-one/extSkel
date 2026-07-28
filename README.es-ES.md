## extSkel

una forma moderna y alternativa de generar el esqueleto de una extensión de PHP.
**Recuerde**, *es solo un generador de esqueletos, no escribirá una extensión de PHP
completa por usted.*

### Instalación:-

```sh
git clone git@github.com:7snovic/extSkel.git
```

luego vuelque los archivos de autoload

```sh
comoposer dump-autoload
```

### Uso:-

```sh
php extSkel --proto="path/to/file" [--extension=extname] [--dest-dir=path]
            [--credits="author name"] [--dump-header] [--fast-zpp] [--php-arg="with|enable"]

  --proto=file              Archivo que contiene los prototipos de las funciones a crear.
  --extension=extname       El nombre de su extensión.
  --dest-dir=path           Ruta al directorio de la extensión.
  --credits=author          Cadena de créditos que se añadirá a los encabezados.
  --php-arg=enable          Si su extensión hace referencia a algo externo, use with.
                            De lo contrario, use enable.
  --help                    Este mensaje.
  --no-header               No añada la cadena de encabezado a su extensión.
  --fast-zpp                Use la API FastZPP en lugar de las funciones zpp.
  --opt-file=path           Use un archivo de opciones en lugar de argumentos de línea de comandos.
```

---

### Archivos Proto y Clases:-

El archivo proto es un archivo php que contiene definiciones de Clases; todas las clases proto **Deben**
residir bajo el espacio de nombres `extSkel\Extension`, por lo que deberá definirlo al
principio de su archivo proto.

Actualmente existen dos propiedades compatibles que deberá declarar en la
clase proto:-

```php
/**
 * Declare el espacio de nombres de la extensión.
 *
 * @var $namespace
 */
public $namespace = 'namespace';

/**
 * Especifique el tipo de clase proto.
 *
 * @var $protoType
 */
public $protoType = 'functions';
```

La propiedad `$namespace` se utiliza para definir un espacio de nombres para su extensión.

La propiedad `$protoType` se utiliza para definir el tipo de su clase proto,
la cual **Debe** declararse en cada clase proto.

Los tipos de proto disponibles actualmente son: `[functions, ini, class]`

#### - Funciones:-
Cuando define una clase proto con un `$protoType` con el valor `functions`,
`extSkel` generará un esqueleto de extensión que contiene todos los métodos
definidos en la clase.

Independientemente de la declaración concreta de esos métodos, `extSkel` solo analizará
el nombre de la función y sus parámetros; los parámetros de la función pueden ser
*Opcionales* y tener *tipado (type-hinted)*.

Si el parámetro no tiene tipado, la extensión por defecto compilará este
parámetro como [ZVAL](http://www.phpinternalsbook.com/php7/internal_types/zvals.html).

Los tipos de parámetros disponibles son:-

- string
- bool
- float
- int
- si está vacío, el parámetro se compilará como zval

#### - Objetos/Clases :-
Al igual que las funciones, es una clase proto que se utiliza para escribir funciones proto que
serán insertadas en el esqueleto de la extensión de PHP.

[Un ejemplo de archivo proto de clase](/examples/ext_class.php)

La propiedad adicional que acepta el archivo proto de clase es la propiedad `$className`,
que acepta un valor de cadena; en caso de que esta propiedad no esté definida, el nombre de la clase será
heredado del nombre de la clase proto, en el ejemplo anterior sería: `extClass`.


#####  :warning: `extSkel` no soporta la definición de constructores y métodos mágicos


#### - Entradas INI:-
Cuando `extSkel` analiza una clase proto con `ini` como valor de `$protoType`,
considerará únicamente el valor de la propiedad `$entries`, independientemente de cualquier otro
método definido.

La propiedad `$entries` es un array asociativo donde la clave es el nombre del INI y el valor
es el valor del INI.

---

### Archivo de Opciones (Opt-file):-

ahora puede proporcionar un archivo JSON como archivo de opciones en lugar de utilizar las opciones de línea de comandos.


puede configurar su archivo de opciones de la siguiente manera:
```json
{
    "proto": "/path/to/proto/file",
    "extension": "extname",
    "credits": "author name",
    "php-arg": "enable|with",
    "dump-header": true,
    "fast-zpp": true
}
```

y pase este archivo de opciones a `extSkel` utilizando la opción `--opt-file`.

por ejemplo:

```bash
php extSkel --opt-file='opts.json'
```

Nota: esta opción desactivará por completo las opciones de línea de comandos.

---

### Ejemplo:-

El paquete incluye un [ejemplo](https://github.com/7snovic/extSkel/blob/master/examples/hello.php) sencillo;
puede ejecutar este ejemplo para generar
 un esqueleto simple con tres funciones.

```sh
php extSkel --proto="examples/hello.php" --extension="helloWorld" --fast-zpp
```

esto creará un directorio con el nombre de la extensión y los siguientes archivos:-
- archivo de extensión: helloWorld.c .
- archivo de encabezado de la extensión: php_helloWorld.h .
- archivo config.m4.
- archivo config.w32.

---

### TODO:-

- [x] Analizar (Lint) los archivos de salida.
- [x] Soporte para objetos y clases.
- [x] Soporte para directivas INI.
- [ ] Soporte para el manejo de phpinfo.
- [ ] Opciones adicionales.
    - [x] PHP Arg [enable - with ]
    - [x] Proporcionar opciones como un archivo JSON en lugar de opciones de línea de comandos
- [x] Soporte para Namespaces.
- [ ] Lanzar la versión `.phar`.
