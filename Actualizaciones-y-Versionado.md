Para garantizar un entorno WAMP actualizado se debe establecer una Política de Actualizaciones, y para que dicha política sea coherente, se necesita definir un versionado semántico.

## Actualizaciones
De carácter mensual, las actualizaciones de _AMPc for Windows_ están vinculadas a nuevas versiones de [PHP](https://www.php.net/).

## Versionado Semántico
_AMPc for Windows_ apoya el estándar [SemVer](https://semver.org/lang/es/), mas se necesitan ciertas aclaraciones debido a la inclusión de componentes de terceros que definen el ciclo de actualización de _AMPc for Windows_.

> [!NOTE]
> Los componentes Apache HTTP Server, MariaDB Community Server, y PHP: Hypertext Preprocessor (AMP) no son opcionales durante la instalación.

Versión Parche - `x.y.Z`
- Nueva versión parche de componentes AMP
- Nueva versión parche de componente opcional
- Cambios esperados por estándar [SemVer](https://semver.org/lang/es/#especificaci%C3%B3n-del-versionado-sem%C3%A1ntico-semver) para este nivel

Versión Menor - `x.Y.z`
- Nueva versión menor o parche de componentes AMPc
- Nueva versión menor o parche de componente opcional
- Cambios esperados por estándar [SemVer](https://semver.org/lang/es/#especificaci%C3%B3n-del-versionado-sem%C3%A1ntico-semver) para este nivel

Versión Mayor - `X.y.z`
- Nueva versión mayor, menor, o parche de componentes AMP
- Nueva versión mayor, menor, o parche de componente opcional
- Cambios esperados por estándar [SemVer](https://semver.org/lang/es/#especificaci%C3%B3n-del-versionado-sem%C3%A1ntico-semver) para este nivel