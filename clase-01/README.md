# Clase 01 - Git desarrollo colaborativo.

## Verificar que se haya instalado GIT

```sh
git --version```

## Configurando GIT por primera y unica vez

```sh
git config --global user.name <nombre-del-usuario>
git config --global user.name "Gregorio Jung"
git config --global user.email <correo.electronico-github>
git config --global user.name.email "grego.jung@gmail.com"
```

## Controlar que la configuracion exista y saber cual es

```sh
git config --global --get.regexp <regex-expression>
git config --global --get-regexp user
git config --global --list
```

## Borrar configuraciones

```sh
git config --global --unset <nombre-configuracion>
git config --global --unset user.mail
```

## Ver estado del archivo y area en la que estan mis archivos

```sh
git status
```

## Los archivos pueden estar en varios estado dentro del proyecto

* untracked -> El archivo existe, git sabe que existe pero no le esta dando seguimiento.
* modified -> Los cambios dentro del archivo difiere de los cambios del archivo en local repo.
* staged -> Los cambios dentro del archivo estan confirmandos para ser un commit.

## Ver historial de commits (Historia del repositorio)

```sh
git log # larga
git log --oneline # corta
```