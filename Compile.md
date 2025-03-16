# Compilar
Para compilar su propio instalador basado en _AMPc for Windows_, debe contar con:
- [NSIS](https://nsis.sourceforge.io/)
- [Special Build: NSIS Advanced logging](https://nsis.sourceforge.io/Special_Builds)
- [NScurl Plug-in](https://github.com/negrutiu/nsis-nscurl)

> [!IMPORTANT]
> **Debe** cambiar los valores para los parámetros ``!define AMPC_*``, existente dentro del archivo ``Commons.nsh`` a fin de evitar conflictos con instalaciones existentes de _AMPc for Windows_.

## Carpeta ``bin-src``
Los binarios de los componentes que se compilarán por _AMPc for Windows_, van aquí.

> [!IMPORTANT]
> Los binarios de los componentes no se incluyen en este repositorio.

**Considere lo siguiente**:

- La configuración de cada componente se realiza vía archivo, utilizando para ello los archivos contenidos en la carpeta ``config-src``.
    - Los archivos de configuración son: ``httpd.conf`` y ``php.ini`.
    - Cualquier modificación a dichos archivos, realizada desde la carpeta del componente, será ignorada y/o sobreescrita.
    - Si edita los archivos de configuración, proceda con preocaución al modificar cadenas de texto similares a ``__AMPC_<VARNAME>___`` (tres guiones bajos; AMPC; guión bajo; <varname>, donde este puede ser cualquier cantidad de caracteres alfanuméricos; tres guiones bajos). El instalador realiza modificaciones de reemplazo, y su modificación indebida puede ocasionar comportamientos inesperados.
- Al momento de copiar los binarios, respete la estructura de ``components-src``.
    - Consulte la sección "Estructura de ``bin-src``", en este archivo, para más información.
- Las instrucciones para compilar se encuentran en el ``README.md`` de la carpeta raíz del repositorio, sección "Compilar"
- Las versiones incluidas en la versión compilada, se encuentran en el archivo ``README.md`` de la carpeta raíz, sección "Versiones Incluidas"

Al momento de descargar los binarios de cada componente, considere lo siguiente:

- Archivo en formato ``*.ZIP``.
- Arquitectura x64.
- Para PHP, utilice la versión Thread Safe (TS)

### Estructura de ``bin-src``
Los binarios de los componentes van en la carpeta ``bin-src``.

Distribuya los binarios de tal forma que el archivo principal (``.EXE`` o ```.PHP``) quede como se señala:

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
    - phpmyadmin
        - files.nsh
        - index.php
    - adminer
        - adminer-<version>.php
    - cacert
        - cacert.pem
```
