<div align="center">

<a href="https://eidan210.github.io/portafolio-junior/">
  <img src="docs/assets/banner.svg" alt="Diario de viaje" width="100%"/>
</a>

<br/>

![Markdown](https://img.shields.io/badge/Markdown-B23C17?style=for-the-badge&logo=markdown&logoColor=white)
![Git](https://img.shields.io/badge/Git-7_ramas-B23C17?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-7_pull_requests-B23C17?style=for-the-badge&logo=github&logoColor=white)

**Un diario en Markdown escrito con un flujo de Git real.**<br/>
Ramas por destino, commits atómicos y pull requests.

[El problema](#el-problema) ·
[Tecnologías](#tecnologías) ·
[Funciones clave](#funciones-clave) ·
[Evidencias](#evidencias) ·
[Instalación y uso](#instalación-y-uso) ·
[Aprendizajes](#aprendizajes)

</div>

---

## Sobre el proyecto

Diario de viaje escrito en **Markdown** con siete destinos: París, Roma, Moscú, Rumania, Londres, Miami y Manchester. Más que el contenido, el objetivo era practicar un **flujo de trabajo con Git y GitHub**: una rama por destino, commits atómicos por cada sección de la entrada y un pull request para integrar cada rama.

<img src="docs/assets/flow.svg" alt="Rama por destino, commits atómicos, pull request e integración en main" width="100%"/>

## El problema

Trabajar solo sobre `main` con commits enormes hace imposible revisar o revertir cambios concretos. El ejercicio consistía en construir un documento colaborativo como se hace en un equipo real: cada destino en su propia rama, cada sección en su propio commit con un mensaje descriptivo, e integración mediante pull requests.

## Tecnologías

| Tecnología | Para qué se usa |
| :--- | :--- |
| **Git** | Ramas por destino, commits atómicos y fusiones. |
| **GitHub** | 7 pull requests, uno por rama. |
| **Markdown** | Entradas con títulos, bloques, listas, enlaces e imágenes. |
| **Gitmoji + commits semánticos** | Mensajes del tipo `docs: :memo: Se añade descripcion del destino`. |

## Funciones clave

<img src="docs/assets/features.svg" alt="Entradas, ramas por destino, commits atómicos e índice" width="100%"/>

<details>
<summary><b>Ver el detalle</b></summary>

- **7 entradas de viaje**, cada una con título, descripción, recomendaciones, imagen y datos curiosos.
- **Una rama por destino:** `Paris`, `Roma`, `Moscu`, `Rumania`, `Londres`, `Miami` y `Manchester`.
- **Commits atómicos:** cada sección de una entrada es un commit independiente, unos 5 por destino y 45 en total.
- **Índice navegable** en este README, con un enlace a cada entrada.

</details>

### Destinos

| Destino | Entrada |
| :--- | :--- |
| París | [Entradas/Paris.md](Entradas/Paris.md): la Torre Eiffel, los Campos Elíseos y cómo moverse por los distritos. |
| Roma | [Entradas/Roma.md](Entradas/Roma.md): historia y cultura de la capital italiana. |
| Moscú | [Entradas/Moscu.md](Entradas/Moscu.md): cultura rusa y arquitectura. |
| Rumania | [Entradas/Rumania.md](Entradas/Rumania.md): el país de Drácula y su castillo. |
| Londres | [Entradas/Londres.md](Entradas/Londres.md): el Big Ben y los paseos en autobús de dos pisos. |
| Miami | [Entradas/Miami.md](Entradas/Miami.md): playas y lugares de series conocidas. |
| Manchester | [Entradas/Manchester.md](Entradas/Manchester.md): la ciudad de la abeja, la música y el fútbol. |

## Evidencias

Historial del repositorio, con los commits de cada rama agrupados: los 7 destinos se escribieron en su rama y al final se integraron en orden con sus pull requests.

```mermaid
gitGraph
    commit id: "Initial commit"
    branch Londres
    commit id: "L: título + descripción"
    commit id: "L: recomendaciones + imagen"
    commit id: "L: datos curiosos"
    checkout main
    branch Manchester
    commit id: "Ma: título + descripción"
    commit id: "Ma: recomendaciones + imagen"
    commit id: "Ma: datos curiosos"
    checkout main
    branch Miami
    commit id: "Mi: título + descripción"
    commit id: "Mi: recomendaciones + imagen"
    commit id: "Mi: datos curiosos"
    checkout main
    branch Moscu
    commit id: "Mo: título + descripción"
    commit id: "Mo: recomendaciones + imagen"
    commit id: "Mo: datos curiosos"
    checkout main
    branch Paris
    commit id: "P: título + descripción"
    commit id: "P: recomendaciones + imagen"
    commit id: "P: datos curiosos"
    checkout main
    branch Roma
    commit id: "R: título + descripción"
    commit id: "R: recomendaciones + imagen"
    commit id: "R: datos curiosos"
    checkout main
    branch Rumania
    commit id: "Ru: título + descripción"
    commit id: "Ru: recomendaciones + imagen"
    commit id: "Ru: datos curiosos"
    checkout main
    merge Londres id: "PR #1"
    merge Manchester id: "PR #2"
    merge Miami id: "PR #3"
    merge Moscu id: "PR #4"
    merge Paris id: "PR #5"
    merge Roma id: "PR #6"
    merge Rumania id: "PR #7"
```

Para verlo completo en tu copia local:

```bash
git log --oneline --graph --all
```

## Instalación y uso

```bash
git clone https://github.com/Eidan210/Diario_De_Viaje.git
cd Diario_De_Viaje
git branch -a          # las 7 ramas de destino
```

Lee las entradas directamente en GitHub (el Markdown se renderiza con sus imágenes) o en cualquier editor Markdown.

```text
Diario_De_Viaje/
├── README.md        # Índice del diario
└── Entradas/        # Una entrada .md por destino
```

## Aprendizajes

- **Trabajar con ramas por funcionalidad** e integrarlas con pull requests en lugar de commitear directo a `main`.
- **Hacer commits atómicos** con mensajes que describen un único cambio, de modo que el historial se lee como un registro de lo hecho.
- **Escribir Markdown** con estructura: títulos, bloques, listas, enlaces relativos e imágenes.
- **Leer y navegar el historial** de un repositorio con varias ramas.

<div align="center">
<br/>
<sub>Desarrollado por <b>Eidan Alexander Carreño</b> (<a href="https://github.com/Eidan210">@Eidan210</a>) · <a href="https://eidan210.github.io/portafolio-junior/">Ver mi portafolio</a></sub>
</div>
