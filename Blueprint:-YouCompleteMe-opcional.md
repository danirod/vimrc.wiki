YCM debería ser opcional. Es un plugin muy conveniente pero con una arquitectura compleja y con unas dependencias que a lo mejor no están satisfechas en todas las máquinas. Puede que no tenga Python, puede que no tenga gcc ni clang, puede que use una versión vieja de Vim.

Al instalar se le debería poder decir al instalador si se quiere usar YCM o no. Por defecto no, pero si quieres instalarlo que lo instale. Y a ser posible que haga todos los pasos automáticamente.

Ideas.

* ¿Cómo le digo al instalador que quiero usar YCM?
 * Parámetros cortos: funcionan bien, pero pueden ser poco intuitivos. `./install.sh -C` para indicar que quieres auto**C**ompletar.
 * Parámetros largos: son más intuitivos, pero no están soportados en todas partes. El getopts que trae Bash no entiende parámetros largos. `getopt(1)` sólo puede decodificar parámetros largos en Linux, en sistemas BSD (FreeBSD, MacOS X) no es capaz. `./install.sh --with-ycm` para usar YCM. Suena intuitivo, se puede considerar si descodificar a mano merece la pena.
 * Pregunta interactiva. Cuando corres `./install.sh` te pregunta `¿Quieres activar YouCompleteMe? [s/N]`.

* En el vimrc por defecto las líneas que activan YCM está comentado. Si le has dicho al instalador que quieres activar YCM, el instalador ejecuta `sed` para descomentar esas líneas.

* El instalador tendría que comprobar si el ordenador cumple los requisitos para instalar YCM. Los requisitos son:
 * Linux o BSD (FreeBSD, MacOS X). YCM en Windows no funciona bien de forma oficial... como mi vimrc :smile: 
 * Vim 7.3.584 o un parche superior a la 584, o bien Vim 7.4.
 * Vim tiene que tener soporte para Python. `:echo has('python')` debe devolver 1. No 0.
 * Para activar el autocompletado, debe estar instalado `clang` o `libclang`. No lo he mirado a fondo pero parece que YCM se aprovecha de un motor que trae `clang` por lo que en un principio con `gcc` no funciona bien, aunque con instalar `libclang` bastaría.
 * Y por supuesto debe ser libclang 3.5 o superior, aunque según el autor la 3.3 y la 3.4 también deberían funcionar bien.

Todas las instrucciones que tendría que ejecutar el instalador están en la [guía de instalación][1]

[1]: https://valloric.github.io/YouCompleteMe/#full-installation-guide