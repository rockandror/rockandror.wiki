## Flow

* Creamos un issue
* Creamos un rama con el numero de issue. Por ejemplo: widget-33 ó admin_reservations-34
* Hacemos commits como siempre y los subimos a esa rama
* Cuando esté acabada la funcionaliadad (diseño, implementación, tests) hacemos un pull request. 

Por ejemplo:

* Creamos el issue desde github
* git co -b widget-33
* git commit -m "adding widget spec"
* hub pull-request -i 33


## Añadir número de issue automáticamente al hacer un commit:

```sh
 $ cd .git/hooks
 $ cp commit-msg.sample commit-msg  
 $ subl commit-msg
 
Añadimos este contenido al archivo commit-msg:
#!/bin/sh
 
if [ x = x${2} ]; then
   BRANCH_NAME=$(git symbolic-ref --short HEAD)
   STORY_NUMBER=$(echo $BRANCH_NAME | sed -n 's/.*-\([0-9]\)/\1/p')
   if [ x != x${STORY_NUMBER} ]; then
      sed -i.back "1s/$/ [#$STORY_NUMBER]/" "$1"
   fi
fi
```



## Hacer un pull request de un issue:
```sh
$ brew install hub
$ subl ~/.bash_profile

Añadir este contenido a ~/.bash_profile: 
alias git=hub

$ source ~/.bash_profile
$ hub pull-request -i numero_de_issue
```