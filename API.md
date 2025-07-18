# API (Draft 1)

El instalador de AMPc crea entradas en el Registro de Windows (regedit). Dichas entradas (y sus respectivas claves y valores) se crean para uso futuro, no siendo utilizadas actualmente.

Su uso previsto es facilitar la actualización de los componentes del entorno, permitiendo que futuras versiones sean capaces de leer los valores de la instalación actual y actúen en concordancia a ellos.

La versión actual de la API es Draft 1, vigente en la versión 0.19.

## Entradas registradas

Las entradas se dividen en dos grupos: instalación y desinstalador.

> [!IMPORTANT]
> En compilaciones personalizadas, (1) los valores ``${AMPC_PUBLISHER}`` y ``${AMPC_GUID}`` deben ser reemplazados por otros, y (2) dichos valores **NO DEBEN** coincidir con alguno de los valores de una instalación típica.

### Desinstalador

La clave de desinstalación es obligatoria para registrar el desinstalador correctamente en Windows y se registra solo información compatible con dicha API.

En el código:
`HKLM Software\Microsoft\Windows\CurrentVersion\Uninstall\${AMPC_GUID}`

En una instalación típica:
`HKLM Software\Microsoft\Windows\CurrentVersion\Uninstall\{FB39BDE3-4D2E-4634-BBB0-19B4D0AB5E13}`

## Instalación

La clave de instalación es personalizada y registra información de la instalación actual, como rutas de los componentes y versiones instaladas.

En el código:
`HKLM Software\${AMPC_PUBLISHER}\${AMPC_GUID}`

En una instlación típica:
`HKLM Software\Hu SpA\{FB39BDE3-4D2E-4634-BBB0-19B4D0AB5E13}`
