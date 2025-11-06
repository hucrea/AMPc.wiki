## Pre-requisitos
Para compilar su propia distribución basada en AMPc, debe contar con:
- [Special Build: NSIS Advanced logging](https://nsis.sourceforge.io/Special_Builds)
- [NScurl Plug-in](https://github.com/negrutiu/nsis-nscurl)
- [Crypto Plug-in](https://nsis.sourceforge.io/Crypto_plug-in)

> [!IMPORTANT]
> A fin de evitar conflictos con instalaciones existentes y con el uso de marcas comerciales, se aconseja encarecidamente cambiar el nombre de la distribución y el editor antes de compilar.

## Paso 1
Descarga el código fuente de la [última versión](https://github.com/hucrea/AMPc/releases/latest) (archivo `Source code` zip o tar.gz).

## Paso 2
Descarga los binarios de los componentes.

> [!IMPORTANT]
> Salvo archivos de configuración, los componentes no se incluyen en el código fuente.

## Paso 3
Ubica los binarios de los componentes en la carpeta `bin-src`. Sigue la siguiente estructura:

```
- bin-src
    - apache
        - files.nsh
        - bin
            - httpd.exe
    - mariadb
        - files.nsh
        - bin
            - mariadbd.exe
    - php
        - files.nsh
        - php.exe
    - cacert
        - cacert.pem
```