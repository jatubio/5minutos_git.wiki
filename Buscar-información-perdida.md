###Commits perdidos

Mostrar los commits que están perdidos:  
	`fsck --full` 
	
Mostrar los commits que son 'unreachables':  
	`fsck --unreachable`  

Mostrar los commits que que ya no están enlazados por ninguna rama ni etiqueta. (Incluyendo antiguos **stash**):  
	`git fsck --no-reflog | awk '/dangling commit/ {print $3}'`  
	
>**Para verlo en un programa visual:**  
> ` gitk --all $( git fsck --no-reflog | awk '/dangling commit/ {print $3}' )`  
>
>**O en formato gráfico básico:**  
> ` git log --graph --oneline --decorate --all $( git fsck --no-reflog | awk '/dangling commit/ {print $3}' )`
>
>**Esta variación, excluye el HEAD, con lo que no se ven los commits que están enlazados por él:  
> `gitk --all $(git rev-parse $(git fsck --no-reflog | grep "dangling commit" | cut -f 3 -d ' ') --not HEAD)`  


###Stash

Mostrar todos los commits en el stash:  
	`git rev-list -g stash` 
	
Ver todos los ficheros 'untracked' del stash:  
	`git rev-list -g stash | git rev-list --stdin --max-parents=0 | xargs git show --stat`  
	
Ver el contenido de los ficheros 'untracked' del stash:  
	`git rev-list -g stash | git rev-list --stdin --max-parents=0 | xargs git show` 

Buscar un fichero concreto:  
	`git rev-list -g stash | xargs -n1 git ls-tree -r | sort -u | grep <pattern>` 
	
Buscar un fichero 'untracked':  
	`git rev-list -g stash | git rev-list --stdin --max-parents=0 | xargs git grep <pattern>`  

Listar el contenido de todos los **stashes**:  
	`git rev-list -g stash | git rev-list --stdin | xargs git show --stat`  
	