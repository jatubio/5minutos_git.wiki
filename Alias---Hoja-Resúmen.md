Git_5m_Alias_Sheet

###Resúmen de alias útiles en git
[Crear los alias](#crear-los-alias)  [Crear los alias en el fichero gitconfig](#crear-los-alias-en-el-fichero-gitconfig)

####Comandos

**git alias**..................Muestra los alias.  
**git lost**...................Muestra todos los objetos que se han 'perdido'.  
**git broken**.................Muestra todos los objetos que se han 'soltado' y no son alcanzables.  
**git last**...................Mostrar el último commit.  
**git lg**.....................Muestra el log en formato gráfico.  
**git lgc**....................Muestra el log en formato gráfico con colores.  
**git lgb**....................Muestra el log en formato gráfico con colores y ramas.  
**git fixup**..................Hacer un commit y marcarlo como fixup del último.  
**git squash**.................Hacer un commit y marcarlo como squash del último.  
**git pusho**..................Hacer un push de master a origin.  

####Abreviaturas

**git b**.......................branch  
**git ci**......................commit  
**git co**......................checkout  
**git cob**.....................checkout -b  
**git d**.......................diff  
**git l**.......................log  
**git st**......................status  
**git ri**  ....................rebase --interactive  
**git rc**......................rebase --continue  
**git rs**......................rebase --skip  
**git rf**......................reflog  

###Crear los alias.

####Comandos

**git alias**  
`git config --global alias.alias "config --get-regexp ^alias\."`

**git lost**  
`git config --global alias.lost "fsck --full"`

**git broken**  
`git config --global alias.broken "fsck --unreachable"`

**git last**  
`git config --global alias.last "log -1 HEAD"`  

**git lg**  
`git config --global alias.lg "log --pretty=format:'%h - %an, %ar : %s' --graph`

**git lgc**  
`git config --global alias.lgc "log --graph --pretty=format:'%Cred%h%Creset -%C(yellow)%d%Creset %s %Cgreen(%cr) %C(bold blue)<%an>%Creset' --abbrev-commit --date=relative"`

**git lgb**  
`git config --global alias.lgb "log --graph --pretty=format:'%Cred%h%Creset -%C(yellow)%d%Creset %s %Cgreen(%cr) %C(bold blue)<%an>%Creset' --abbrev-commit --date=relative --branches"`

**git fixup**  
`git config --global alias.fixup "!sh -c 'git commit -a -m \"fixup! $(git log -1 --format='%s' $@)\"' -"`

**git squash**  
`git config --global alias.squash "!sh -c 'git commit -a -m \"squash! $(git log -1 --format='%s' $@)\"' -"`

**git pusho**  
`git config --global alias.po "push origin HEAD:refs/for/master"`

**git untracked**  
`git config --global alias.untracked "rev-list -g stash | git rev-list --stdin --max-parents=0 | xargs git show --stat"`

**git untrackedc**  
`git config --global alias.untrackedc "rev-list -g stash | git rev-list --stdin --max-parents=0 | xargs git show"`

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

**git rf**  
`git config --global alias.rf "reflog"`  

###Crear los alias en el fichero gitconfig

Puedes copiar y pegar directamente estos alias en tu fichero .gitconfig:

	[alias]
		b = branch
		ci = commit
		co = checkout
		cob = checkout -b
		d = diff
		l = log
		lg = log --pretty=format:'%h - %an, %ar : %s' --graph
		lgc = log --graph --pretty=format:'%Cred%h%Creset -%C(yellow)%d%Creset %s %Cgreen(%cr) %C(bold blue)<%an>%Creset' --abbrev-commit --date=relative
		lgb = log --graph --pretty=format:'%Cred%h%Creset -%C(yellow)%d%Creset %s %Cgreen(%cr) %C(bold blue)<%an>%Creset' --abbrev-commit --date=relative --branches
		st = status
		fixup = !sh -c 'git commit -a -m \"fixup! $(git log -1 --format='%s' $@)\"' -
		squash = !sh -c 'git commit -a -m \"squash! $(git log -1 --format='%s' $@)\"' -
		ri = rebase --interactive
		rc = rebase --continue
		mt = mergetool
		rf = reflog
		last = log -1 HEAD
		alias = config --get-regexp ^alias\\.
		lost = fsck --full
		broken = fsck --unreachable
		po = push origin HEAD:refs/for/master
		rs = rebase --skip
		untracked = !rev-list -g stash | git rev-list --stdin --max-parents=0 | xargs git show --stat
		untrackedc = rev-list -g stash | git rev-list --stdin --max-parents=0 | xargs git show

###O copiar esta lista y pegarla en tu línea de comandos:

	git config --global alias.alias "config --get-regexp ^alias\."  
	git config --global alias.lost "fsck --full"  
	git config --global alias.broken "fsck --unreachable"  
	git config --global alias.last "log -1 HEAD"  
	git config --global alias.lg "log --pretty=format:'%h - %an, %ar : %s' --graph"  
	git config --global alias.lgc "log --graph --pretty=format:'%Cred%h%Creset -%C(yellow)%d%Creset %s %Cgreen(%cr) %C(bold blue)<%an>%Creset' --abbrev-commit --date=relative"  
	git config --global alias.lgb "log --graph --pretty=format:'%Cred%h%Creset -%C(yellow)%d%Creset %s %Cgreen(%cr) %C(bold blue)<%an>%Creset' --abbrev-commit --date=relative --branches"  
	git config --global alias.fixup "!sh -c 'git commit -a -m \"fixup! $(git log -1 --format='%s' $@)\"' -"  
	git config --global alias.squash "!sh -c 'git commit -a -m \"squash! $(git log -1 --format='%s' $@)\"' -"  
	git config --global alias.po "push origin HEAD:refs/for/master"  
	git config --global alias.b "branch"  
	git config --global alias.ci "commit"  
	git config --global alias.co "checkout"  
	git config --global alias.cob "checkout -b"  
	git config --global alias.d "diff"  
	git config --global alias.l "log"  
	git config --global alias.st "status"  
	git config --global alias.ri "rebase --interactive"  
	git config --global alias.rc "rebase --continue"  
	git config --global alias.rs "rebase --skip"  
