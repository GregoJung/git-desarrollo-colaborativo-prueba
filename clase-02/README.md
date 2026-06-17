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

