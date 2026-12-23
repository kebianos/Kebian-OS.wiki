# Paquetes encontrados en el repositorio de KebianOS
En este [repositorio](url) encontramos varios paquetes debs hechos con el propósito de agregar metapaquetes, aplicaciones propias o aplicaciones empaquetadas para la distribución y configuraciones predeterminadas para KebianOS, en el cual encontraremos paquetes como:

- [kebianos-meta-codecs](https://github.com/kebianos/Kebian-OS/wiki/kebianos-meta-codecs) 
- [kebianos-desktop-common](https://github.com/kebianos/Kebian-OS/wiki/kebianos-desktop-common)
- [calamares-settings-kebianos](https://github.com/kebianos/Kebian-OS/wiki/calamares-settings-kebianos)
- [kebianos-apt-repo](https://github.com/kebianos/Kebian-OS/wiki/kebianos-apt-repo)
- [godot-engine](https://github.com/kebianos/Kebian-OS/wiki/godot-engine)
- [blender](https://github.com/kebianos/Kebian-OS/wiki/blender)


Los paquetes se podrían clasificar de esta manera:

| Paquete | Tipo | Origen | Proposito |
| --- | --- | --- | --- |
| kebianos-meta-codecs | metapaquete | Empaquetado propio, solo contiene dependencias | Proporcionar códecs extras para la visualización de archivos multimedia y web |
| kebianos-desktop-common                     | metapaquete             | Empaquetado propio, solo contiene dependencias y archivos de configuración                                               | Dar una selección de aplicaciones y paquetes seleccionados para su uso diario |
| calamares-settings-kebianos | Instalador | Empaquetado propio, inspirado en la configuración de calamares-settings-debian y modificado para KebianOS "penguin" | Instalador del sistema |
| kebianos-apt-repo | keyring de repositorio apt | Empaquetado propio, contiene archivos de configuración         | Instala el repositorio APT de KebianOS "penguin" |
| godot-engine | Reempaquetado | Godot 4.8 versión con .Net 10   | Desarrollo con Godot Engine y C#  |
| blender | Reempaquetado | Blender x.x | Edición de objetos 3D y 2D |

# Estructura del repositorio

El repositorio está hecho para que cualquier persona pueda aprender de cómo se creó este mismo y lo pueda replicar fácilmente, este se compone por la siguiente estructura

```text
kebiano-OS Repo
├── build-repo.sh
├── dists
│   └── penguin
│       ├── InRelease
│       ├── main
│       │   └── binary-all
│       │       ├── Packages
│       │       └── Packages.gz
│       ├── Release
│       └── Release.gpg
├── key.gpg
├── pool
│   └── main
│       ├── calamares-settings-kebianos_2026.12.21+kebianos1.0.2-7_all.deb
│       ├── godot-engine-dotnet_4.8-2_all.deb
│       ├── kebianos-apt-repo_1.0.0_all.deb
│       ├── kebianos-defaults_2026.12.21+kebianos1.0.2-5_all.deb
│       ├── kebianos-desktop-common_2026.12.13+kebianos0.0.1-2_all.deb
│       ├── kebianos-desktop-common_2026.12.21+kebianos1.0.2-9_all.deb
│       └── kebianos-meta-codecs_2026.12.13+kebianos0.0.1-3_all.deb
├── push.sh
└── README.md
```
