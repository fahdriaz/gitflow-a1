# Activitat Git Flow

Pràctica de Git Flow del mòdul **0614 - Desplegament d'aplicacions web** (Bloc 4, Activitat 1).
L'objectiu és treballar en parella amb branques, Pull Requests, resolució de conflictes, versions i rebase.

## Autors

- Fahd: [@fahdriaz](https://github.com/fahdriaz)
- Pep: [@pepcosta1](https://github.com/pepcosta1)

## Branques

| Branca | Surt de | Es fusiona a | Per a què serveix |
|---|---|---|---|
| `main` | - | - | Codi estable, en producció |
| `develop` | `main` | - | Integració dels canvis en curs |
| `feature/*` | `develop` | `develop` | Desenvolupar una funcionalitat |
| `release/*` | `develop` | `main` i `develop` | Preparar una versió nova |
| `hotfix/*` | `main` | `main` i `develop` | Corregir un error urgent de producció |

## Versions

| Tag | Tipus | Contingut |
|---|---|---|
| `v1.0` | Release | Primera versió, amb els fitxers de `develop` |
| `v1.0.1` | Hotfix | Correcció de `fitxerMain1.txt` |

## Què hem practicat

1. **Conflictes:** tots dos hem modificat `fitxerDev1.txt` i hem resolt tres conflictes: el primer amb el codi d'una feature, el segon amb el de l'altra i el tercer amb el de totes dues.
2. **Release:** hem portat els canvis de `develop` a `main` i hem creat el tag `v1.0`.
3. **Rebase:** hem incorporat els canvis de `develop` a una feature sense crear cap commit de merge.
4. **Hotfix:** hem corregit un fitxer des de `main` i hem portat el canvi també a `develop`.

## Fitxers

| Fitxer | Descripció |
|---|---|
| `index.html` | Menú de la landing |
| `fitxerMain1.txt`, `fitxerMain2.txt` | Fitxers creats a `main` |
| `fitxerDev1.txt`, `fitxerDev2.txt` | Fitxers creats a `develop` |
| `fahd.txt`, `pep.txt` | Fitxers de l'exercici de rebase |

## Clonar el projecte

```bash
git clone https://github.com/fahdriaz/gitflow-a1.git
cd gitflow-a1
git switch develop
```