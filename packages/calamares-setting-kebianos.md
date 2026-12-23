# Calamares-settings-kebianos

El paquete `calamares-settings-kebianos` es el paquete que contiene toda la configuración y módulos del instalador `calamares` el cual contiene los siguientes archivos:

```
calamares-settings-kebianos
├── debian
│   ├── changelog
│   ├── control
│   ├── copyright
│   ├── install
│   ├── postrm
│   ├── rules
│   └── source
│       └── format
├── etc
│   ├── calamares
│   │   ├── branding
│   │   │   └── kebian
│   │   │       ├── branding.desc
│   │   │       ├── logo.png
│   │   │       ├── show.qml
│   │   │       ├── slide1.png
│   │   │       └── welcome.png
│   │   ├── modules
│   │   │   ├── bootloader.conf
│   │   │   ├── displaymanager.conf
│   │   │   ├── finished.conf
│   │   │   ├── fstab.conf
│   │   │   ├── luksopenswaphookcfg.conf
│   │   │   ├── machineid.conf
│   │   │   ├── mount.conf
│   │   │   ├── packages.conf
│   │   │   ├── partition.conf
│   │   │   ├── shellprocess_autodefrag.conf
│   │   │   ├── shellprocess_update-system.conf
│   │   │   ├── unpackfs.conf
│   │   │   ├── users.conf
│   │   │   └── welcome.conf
│   │   └── settings.conf
│   └── skel
│       └── Desktop
│           └── install.desktop
├── Makefile
├── push.sh
├── README.md
└── usr
    ├── bin
    │   ├── add-calamares-desktop-icon
    │   ├── calamares-install-debian
    │   ├── kebian-autodefrag.sh
    │   └── update-system.sh
    ├── lib
    │   └── calamares
    │       └── modules
    │           ├── bootloader-config
    │           │   └── module.desc
    │           ├── dpkg-unsafe-io
    │           │   └── module.desc
    │           ├── dpkg-unsafe-io-undo
    │           │   └── module.desc
    │           ├── sources-final
    │           │   └── module.desc
    │           ├── sources-media
    │           │   └── module.desc
    │           └── sources-media-unmount
    │               └── module.desc
    └── share
        ├── applications
        │   └── calamares-install-debian.desktop
        ├── calamares
        │   └── helpers
        │       ├── calamares-bootloader-config
        │       ├── calamares-dpkg-unsafe-io
        │       ├── calamares-sources-final
        │       └── calamares-sources-media
        ├── doc
        │   └── calamares-settings-debian
        │       ├── changelog.Debian.gz
        │       ├── changelog.gz
        │       └── copyright
        ├── glib-2.0
        │   └── schemas
        │       └── 96_calamares-settings-debian.gschema.override
        ├── lintian
        │   └── overrides
        │       └── calamares-settings-debian
        └── pixmaps
            └── install-debian.png

32 directories, 52 files
```

podrás ver que algunos archivos dicen `debian`, es porque usé la misma configuración de este y modifiqué y añadí módulos nuevos, esta configuración aún está en desarrollo constante y la versión más actual es la `calamares-settings-kebianos_2026.12.21+kebianos1.0.2-7_all`.
## Logos
Los logos de Kebian OS fueron hechos a mucha prisa y aún es susceptible a cambios, está en su versión más temprana y prácticamente podría decirse que el estado actual es su versión 1.0 de el logo (si se declarara por versiones claro) el siguiente logo es el más actual:
<p align="center">
    <img src="./img/logo.png" alt="logokebianos-1.0" width="150px">
</p>

ese es el logo que contiene el branding de el instalador y el que va a ver tanto en el boot de la USB como en todo el instalador de calamares

## Contenido y scripts
El contenido de los archivos no es un misterio, usted mismo puede ir al [repositorio de alojamiento](https://github.com/kebianos/calamares-settings-kebianos) de el paquete para ver todo su contenido, pero aquí nos centraremos en las modificaciones que se le hicieron a el paquete original de `Debian`

`/etc/calamares/branding/kebian/branding.desc`

```
---
componentName:   kebian
welcomeStyleCalamares: true
welcomeExpandingLogo: true
windowExpanding: normal
windowSize: 800px,580px
windowPlacement: center

strings:
    productName:         KebianOS GNU/Linux
    shortProductName:    KebianOS
    version:             1.0.2
    shortVersion:        1.0.2
    versionedName:       KebianOS 1.0.2
    shortVersionedName:  KebianOS 1.0.2
    bootloaderEntryName: KebianOS
    productUrl:          https://kebianos.github.io/
    supportUrl:          https://kebianos.github.io/
    knownIssuesUrl:      https://kebianos.github.io/
    releaseNotesUrl:     https://kebianos.github.io/
    donateUrl:           https://kebianos.github.io/

sidebar: widget
navigation: widget

images:
    productLogo:         "logo.png"
    productIcon:         "logo.png"
    productWelcome:      "welcome.png"

slideshow:               "show.qml"

style:
   SidebarBackground:    "#12387d"
   SidebarText:          "#FFFFFF"
   SidebarTextCurrent:   "#fbfbfb"
   SidebarBackgroundCurrent: "#08112c"

slideshowAPI: 2
```
este es un archivo declarativo de configuración para aplicar el tema de el instalador de Kebian OS así como de cualquier otra distribución, al revisar este archivo vamos a ir de arriba hacia abajo empezando por `componentName:   kebian` este es el identificador que se pone en el archivo `/etc/calamares/settings.conf` el cual le dice a calamares cuál branding usar