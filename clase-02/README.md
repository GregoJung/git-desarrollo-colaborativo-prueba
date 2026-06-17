# Clase 02 - Git Desarrollo Colaborativo

## Forma corta de visualizar el status

````sh
git status --short
```

## Ramas (Branches)

```sh
git branch
```

# Cambiar de rama

````sh
git switch <nombre-rama>
git switch feature/branches
git switch - # Moverse entre las ultimas ramas que estuvimos
```

## Borrar una rama

```sh
git branch -d <nombre-rama>
git branch -d feature/branches
```

## Ver diferencais entre ramas

```sh
git diff feature/branches # Estando en main
git diff main #Estando en feature/branches
```

## Fusiones entre ramas

## 3 formas que git va a realizar la fusion

* Fast-forward -> Git resuelve por nosotros todo. Lo hace automaticamente.
* Triple via -> Git resuelve por nosotros todo. Lo hace automaticamente (git crea un commit intermedio)
* Conflicto -> Git no puede saber que cambios son lo que quiero dejar y entra en conflicto. Manualmente.
El desarrollador o desarrolladores tienen que ayudar a git a resolver el conflicto.

# Herramientas visuales para trabajar con git

* github desktop -> 
* GitKraken ->