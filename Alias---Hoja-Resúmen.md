###Resúmen de alias útiles en git
(Ver cómo crearlos al final)  

####Comandos 

**git alias** | Muestra los alias.  
**git lost** | Muestra todos los objetos que se han 'perdido'.  
**git broken**................Muestra todos los objetos que se han 'soltado' y no son alcanzables.  
**git last**				Mostrar el último commit.
**git lg**					Muestra el log en formato gráfico.
**git lgc**  				Muestra el log en formato gráfico con colores.
**git lgb**				Muestra el log en formato gráfico con colores y ramas.
**git fixup**  				Hacer un commit y marcarlo como fixup del último
**git squash**			Hacer un commit y marcarlo como squash del último
**git pusho**				Hacer un push de master a origin

####Abreviaturas

**git b**					branch
**git ci**					commit
**git co**				checkout
**git cob**				checkout -b
**git d**					diff
**git l**					log
**git st**				status
**git ri**  				rebase --interactive
**git rc**				rebase --continue
**git rs**				rebase --skip

###Crear los alias.

####Comandos

**git alias**  
`git config --global alias.alias "config --get-regexp ^alias\."`

**git lost**  
`git config --global alias.lost "fsck --full"`

**git broken**  
`git config --global alias.broken "fsck --unreachable"`

**git last**  
`git config --global alias.last 'log -1 HEAD'`  

**git lg**  
`git config --global alias.lg "log --pretty=format:'%h - %an, %ar : %s' --graph`

**git lgc**  
`git config --global alias.lgc "log --graph --pretty=format:'%Cred%h%Creset -%C(yellow)%d%Creset %s %Cgreen(%cr) %C(bold blue)<%an>%Creset' --abbrev-commit --date=relative"`

**git lgb**  
`git config --global alias.lgb "log --graph --pretty=format:'%Cred%h%Creset -%C(yellow)%d%Creset %s %Cgreen(%cr) %C(bold blue)<%an>%Creset' --abbrev-commit --date=relative --branches"`

**git fixup**  
git config --global alias.fixup "!sh -c 'git commit -a -m \"fixup! $(git log -1 --format='%s' $@)\"' -"`

**git squash**
git config --global alias.squash "!sh -c 'git commit -a -m \"squash! $(git log -1 --format='%s' $@)\"' -"`

**git pusho**
`git config --global alias.po "push origin HEAD:refs/for/master"`

####Abreviaturas

**git b**  
`git config --global alias.b "branch"`

**git ci**  
`git config --global alias.ci "commit"`

**git co**  
`git config --global alias.co "checkout"`

**git cob**  
`git config --global alias.cob "checkout -b"`

**git d**  
`git config --global alias.d "diff"`

**git l**  
`git config --global alias.l "log"`

**git st**  
`git config --global alias.st "status"`

**git ri**  
`git config --global alias.ri "rebase --interactive"`

**git rc**
`git config --global alias.rc "rebase --continue"`  

**git rs**
`git config --global alias.rs "rebase --skip"`  