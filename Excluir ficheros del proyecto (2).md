##Excluir ficheros del repositorio. (Parte 2)

Además del fichero `.gitignore`, tenemos otros mecanismos en Git para configurar los ficheros que queremos excluir de un repositorio. En esta segunda parte vamos a ver otras opciones.

###Fichero `info/exclude`

Este fichero es local a tu repositorio y no se distribuye cuando haces commits ni push.

Se utiliza para ficheros que tú particularmente tienes en la carpeta del proyecto pero otros usuarios no los tienen necesariamente. 

Suelen ser ficheros auxiliares específicos al flujo de trabajo de un usuario concreto. Por ejemplo, puede que guardes documentación sobre el proyecto en ficheros .pdf o .doc en la misma carpeta del repositorio. O que tú hayas sobrescrito algún fichero de configuración o 'parcheado' algún fichero de código temporalmente y no quieras subirlo al repositorio. O los ficheros que tu IDE genera si es un IDE particular que no usan los demás desarrolladores.

Suele estar en la carpeta `$GIT_DIR/info/exclude` (dónde `$GIT_DIR` es la carpeta `.git` que está en la raíz del repositorio)

**Importante:**

- Como este fichero no se versiona, si borras el repositorio, borrarás el fichero. Por tanto, es bueno hacer una copia de seguridad para poder restaurarlo en caso de que borremos el repositorio y queramos volver a clonarlo de nuevo.

###Fichero especificado `gitignore_global` (Global)
 
En este fichero puedes especificar patrones globales para todos los repositorios Git. Pueden ser ficheros habituales del sistema, ficheros temporales, etc.. que son comunes a todos o la mayoría de los repositorios. También pueden ser ficheros de backup si los guardas habitualmente dentro de los repositorios. 

El nombre de ese fichero se lee del valor de `core.excludesfile` en el fichero de configuración de git del usuario. Este valor es por defecto  `$XDG_CONFIG_HOME/git/ignore` y si `$XDG_CONFIG_HOME` no está definido, se usa `$HOME/.config/git/ignore`.

Puedes comprobar la ruta actual del fichero con el comando `git config --get --global core.excludesfile` y cambiarlo con `git config --global core.excludesfile nueva_ruta_al_fichero`.

Por ejemplo, en Linux podrías para crear el fichero en el directorio raíz de tu usuario, podrías ejecutar:
```
$ touch ~/.gitignore_global
$ git config --global core.excludesfile ~/.gitignore_global
```

En Windows su ruta suele ser `<mis documentos>gitignore_global.txt` (donde `<mis documentos>` suele ser `c:\users\<tu_usuario>\Mis Documentos`) y en Linux y similares `/home/myuser/.gitignore_global`.
	
###Reglas temporales.

Si temporalmente quieres modificar un fichero sin que los cambios se incluyan en el repositorio, puedes usar el comando: `git update-index --assume-unchanged <fichero>`.

Para deshacer el comando anterior y decirle a Git que vuelva a tener en cuenta los cambios de ese fichero, ejecuta: `git update-index --no-assume-unchanged <fichero>`.

Si quieres comprobar cual es el `bit assume-unchanged` de un fichero, puedes ejecutar el comando: `git ls-files -v`. Este comando te muestra el estado de los ficheros del índice. La letra que aparece antes del nombre indica el estado y si esa letra está en **minúsculas** significa que el bit está activado y se están ignorando los cambios en ese fichero.

> Estos son los distintos estados que muestra `git ls-files -v` para los ficheros: H=En la caché, S=Ignorar copia de trabajo, M=Unmerged, R=Borrado, C=Modificado, K=Para borrar, ?=Otros.

También puedes ejecutar el comando `git ls-files -v | grep ^[a-z]` para ver todos los ficheros que tienen ese bit activado. Incluso, si es una funcionalidad que utilizas mucho, puedes configurar los siguientes alias en tu fichero `.gitconfig`:
```
[alias]
        ignore = !git update-index --assume-unchanged
        unignore = !git update-index --no-assume-unchanged
        ignored = !git ls-files -v | grep ^[a-z]
```

Y tendrás los comandos `git ignore <fichero>`, `git unignore <fichero>` y `git ignored`.

Otra forma de escribir ese comando es: `git ls-files -v | grep "^[[:lower:]]"`. Y si quieres que se muestre sólo el nombre de los ficheros y no el estado, puedes usar este otro: `git ls-files -v | grep '^[[:lower:]]' | cut -f2 -d' '`.
 
> Si en algún momento quieres añadir en un commit los cambios en un fichero con el bit `assume-unchanged` activado, puedes hacer `git add <fichero>` para añadirlos. En ese caso, cuando hagas un merge, te aparecerá como conflicto y tendrás que gestionarlo manualmente.

> Si te aparece el error `fatal unable to mark file` es porque probablemente aún no has añadido ese fichero al repositorio ni al índice.

###Más información.
[GitIgnore.Io - Para generar ficheros .gitignore](https://www.gitignore.io/)  
[gitignore en la documentación de git (En inglés)](http://git-scm.com/docs/gitignore)
