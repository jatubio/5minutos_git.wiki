##Excluir ficheros del repositorio - Resumen.

Esta es la hoja resumen sobre cómo excluir ficheros de un repositorio.

###Resumen.

####Contenido del fichero `.gitignore`.

 - Las líneas de comentarios `#` y las líneas en blanco se ignoran.

 - Puedes usar los corchete `[]` y comodines del sistema operativo `* y ?` en tus patrones.
 
 - `/vendor/*/*/cache/` excluye la carpetas `vendor/flysystem/composer/cache` y `vendor/illuminate/db/cache' pero no `vendor/flysystem/cache' ni `vendor/flysystem/composer/test/cache'.

 - Dos asteriscos seguidos tienen un significado especial:
 
   - `**/test` es equivalente a `test` excluye todos los directorios o ficheros con nombre `test` del repositorio.
   
   - `**/cache/*` excluye todos los directorios o ficheros de todos los directorios llamados `cache` recursivamente.
   
   - `cache/**` excluye todos los ficheros y directorio por debajo de la carpeta `cache` relativa al fichero `.gitignore`.
    Esta regla no podría ser invalidada por `!app/composer`, sin embargo, si lo es la regla `cache/*`.
	
   - `vendor/**/cache` excluye `vendor/cache`, `vendor/laravel/cache`, `vendor/superadmin/login/test/cache`, etc...
 
 - Las reglas y patrones se aplican al directorio actual y subdirectorios. Usa una barra `/` inicial para especificar una regla o patrón sólo para ese directorio.
 
 - Para aplicar un patrón sólo a directorios y no a ficheros, usar una barra `/` al final.
 
 - En Windows, usa las barras `/` al estilo Unix.
 
 - Puedes usar `!` al comienzo de una línea para definir una excepción o patrón de inclusión.
 
 - Para utilizar caracteres especiales (`*?[]#`) en un patrón, tienes que `escaparlos` con una barra invertida `\`. Si el primer carácter del patron es una exclamación, también tienes que escaparlo. Por ejemplo: `\!importante!.txt`.
 
 - Los directorios con un patrón explícito son excluidos SIEMPRE en su totalidad.
 
 - En https://www.gitignore.io/ puedes generar tu fichero `.gitignore`.

####Uso de los ficheros.

 - Usa el fichero `.gitignore` para excluir ficheros que son comunes al proyecto y a todos los usuarios.
 
 - Usa el fichero `info/exclude` para excluir ficheros del directorio del proyecto que son únicamente tuyos.
 
 - Usa el fichero `gitignore_global` para excluir ficheros en todos los repositorios.
 
 - El fichero `.gitignore` se versiona, los ficheros `info/exclude` y `gitignore_global` **NO**.
 
 - Utiliza los ficheros `.gitignore` o `.gitkeep` para incluir directorios vacíos.
 
 - Para excluir ficheros que ya está siendo versionado por Git, utiliza `git rm --cached <fichero>` o `git rm --cached -r <fichero>` para recorrer todos los subdirectorios.
 
 - El `bit assume-unchanged` te permite configurar casos puntuales, temporales o especiales.
  
 - No subas información privada a los repositorios, usa ficheros de ejemplo.
 
 - Recuerda la prioridad de los patrones. De mayor a menor: `.gitignore`, `info/exclude` y `gitignore_global`.
 
 - Un directorio excluido explícitamente no puede ser incluido por ninguna regla posterior, ni siquiera con el signo `!`.


###Más información.
[GitIgnore.Io - Para generar ficheros .gitignore](https://www.gitignore.io/)  
[gitignore en la documentación de git (En inglés)](http://git-scm.com/docs/gitignore)