# Paquetes encontrados en el repositorio de KebianOS
En este [repositorio](url) encontramos varios paquetes debs echos con el proposito de agregar meta paquetes, apps propias o apps empaquetadas para la distribucion y configuraciones predeterminadas para KebianOS, en el cual encontraremos paquetes como:

- [kebianos-meta-codecs](https://github.com/kebianos/Kebian-OS/wiki/kebianos-meta-codecs) 
- [kebianos-desktop-common](https://github.com/kebianos/Kebian-OS/wiki/kebianos-desktop-common)
- [calamares-settings-kebianos](https://github.com/kebianos/Kebian-OS/wiki/calamares-settings-kebianos)
- [kebianos-apt-repo](https://github.com/kebianos/Kebian-OS/wiki/kebianos-apt-repo)
- [godot-engine](https://github.com/kebianos/Kebian-OS/wiki/godot-engine)
- [blender](https://github.com/kebianos/Kebian-OS/wiki/blender)


Los paquetes se podrian clasificar de esta manera:

| Paquete | Tipo | Origen | Proposito |
| --- | --- | --- | --- |
| kebianos-meta-codecs | meta paquete | Empaquetado propio, solo contiene dependencias | Proporcionar codecs extras para la visualizacion de archivos multimedia y web |
| kebianos-desktop-common                     | meta paquete             | Empaquetado propio, solo contiene dependencias y archivos de configuracion                                               | Dar una seleccion de apps y paquetes selecionados para su uso diario |
| calamares-settings-kebianos | Instalador | Empaquetado propio, inspirado en la configuracion de calamares-settings-debian y modificado para KebianOS "penguin" | Instalador del sistema |
| kebianos-apt-repo | keyring de repositorio apt | Empaquetado propio, contiene archivos de configuracion         | Instala el repositorio APT de KebianOS "penguin" |
| godot-engine | Re-empaquetado | Godot 4.8 vercion con .Net 10   | Desarrollo con Godot Engine y C#  |
| blender | Re-empaquetado | Blender x.x | Edicion de obgetos 3D y 2D |

# Estructura del repositorio

El repositorio esta echo para que cualquier persona pueda aprender de como se creo este mismo y lo pueda replicar facilmente, este se compone por la siguiente estructura

```text
KebiaOS-apt
├ ....
```
