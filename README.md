# UD2-Proyecto-IDEs
Los IDEs escogidos son **Pycharm** y **Visual Studio Code**:

![Instalación de PyCharm](assets/images/Pycharm1.png)
![Instalación de VisualStudioCode](assets/images/VisualStudioCode1.png)

## 2.1. Instalación de entornos de desarrollo, propietarios y libres

### 1.Diferencias

·La diferencia principal que se nota es el tamaño, En Visual su descarga pesa una media de 200MB y el espacio requerido en disco es 434,3 MB mientras que Pycharm su descarga es 1.2 GB y el espacio requerido en disco es 3.4GB.

·Los instaladores de Pycharm y Visual son casi iguales, la diferencia estaria en lo que descarga, ya que Pycharm descarga un IDE con todas las herramientas integrada mientras que Visual studio necesita instalar extensiones para serlo.

### 2.Ventajas

·La ventaja más grande la tiene pycharm, como está especializado en Python, al instalarlo ya incluye todas las herramientas para empezar a programar en Python, mientras que en Visual Studio Code tendrias que instalar todas las extensiones.

## 2.2. Gestión de módulos y extensiones en el entorno de desarrollo

1.En ambos IDEs el proceso de instalación de extensiones es facil y rapido. La diferencia principal es que en Visual Studio Code se encuentran en un panel lateral llamado "Extensions" mientras que en Pycharm se accede a través de Settings y luego Plugins

2.Ya que me estoy centrando en Python, me centren en extensiones que me ayuden en este mismo

·**Github Copilot**: Es un Asistente IA que te ayuda a programar más rapido. Lo más importante de este asistente es que puede comprender el contexto de tu codigo y a partir de ahi autocompletar líneas de codigo, escribir comentarios, te permite preguntarle sobre tu codigo o hasta debugearlo.

·**Material Icon Theme(Visual Studio Code) o Atom Material Icon(Pycharm)**: Esta es una extensión más visual, que te permite modificar los iconos de tus archivos y carpetas y si llegas a tener muchos te ayudaria a identificarlos rapidamente.

·**Vira Theme(Visual Studio Code) o Material Theme UI(Pycharm)**: Esta extensión te permite cambiar los colores de tu fondo.

·**Rainbow brackets**: Esta es un plugin visual para reconocer más rápido los distintos tipos de parentesis haciendo que cada uno se vea de un distinto color.

·**Sourcery**: Te ayuda a que tu codigo sea más limpio y legible, ya que este analiza tu código y te ofrece sugerencias de refactorización. Seleccionas el fragmento de código y te dara sugerencias para mejorarlo.

·**ErrorLens(VisualStudioCode) o InLineError(Pycharm)**: Te muestra el error que tengas en la línea del código ahorrandote tiempo en encontrar el error por ti mismo.

![Plugins de Pycharm](assets/images/Pycharm_plugins.png)
![Plugins de VisualStudioCode](assets/images/VisualStudioCode_plugins.png)

## 2.3. Personalización y automatización del entorno

1.
Pycharm: Personalicé el entorno cambiando el tema desde el plugin Material Theme UI y el paquete de íconos de Atom Material Icons, lo que mejoró significativamente la apariencia visual del editor. Además, mantuve los atajos de teclado predeterminados, como Ctrl + / para comentar, Ctrl + D para duplicar líneas y Ctrl + Y para eliminarlas, ya que me resultan prácticos y me facilitan la escritura del código. Aparte de esto, con los otros plugins que inserte puedo programar, detectar y corregir errores más rapido.
![Pycharm personalizado](assets/images/Pycharm_personalizado.png)

Visual Studio Code: Personalicé el tema con la extensión Vira Theme para un mejor aspecto visual. Además, modifique los atajos de teclado predeterminados para que sean los mismos de Pycharm, a los cuales ya estoy acostumbrado, como Ctrl + / para comentar, Ctrl + D para duplicar líneas y Ctrl + Y para eliminarlas. Por último me ayuda mucho a programar todas extensiones que descargue
![VisualStudioCode personalizado](assets/images/VisualStudioCode_personalizado.png)

2.
En Visual Studio Code configuré una tarea automática mediante el archivo tasks.json, la cual ejecuta mi programa Python con solo usar un atajo o al guardar el archivo. Esto me permitió ahorrar tiempo y comprobar rápidamente los resultados de mi código sin tener que escribir comandos manualmente en la terminal.
![VisualStudioCode tarea automatica](assets/images/VSCode_tarea_automatica.png)

En PyCharm, aproveché la automatización de tests que el IDE ya trae predefinida. Configuré los tests con pytest para que se ejecuten fácilmente desde el entorno, lo que facilitó la detección de errores y mejoró la eficiencia al verificar que el código funcionara correctamente después de cada cambio.
![Pycharm tarea automatica](assets/images/Pycharm_tarea_automatica.png)

## 2.4. Configuración del sistema de actualización del entorno de desarrollo

1. 
Para mantener actualizado el IDE, en Pycharm lo hice desde settings -> System Settings -> Updates, aquí tengo activos dos cosas, la primera es que siempre revise si hay nuevas versiones y si las hay tenga los plugins actualizados y la segunda es que el IDE me notifique siempre que haya una nueva actualización estable de este mismo.
![Pycharm actualizaciones](assets/images/Pycharm_actualizaciones.png)

Mientras que en Visual Studio Code lo hice desde Preferences -> settings -> Update, aquí deje el modo default de actualizaciones lo que hace que siempre busque nuevas y las descargue. También desde Extensions tengo automatizadas las actualizaciones de las extensiones.
![VSC actualizaciones](assets/images/VSC_actualizaciones.png)
![VSC actualizaciones extensions](assets/images/VSC_actualizaciones_extensions.png)

2.Siempre es importante mantener el IDE actualizado debido a que estas traen mejoras de rendimiento, corrección de errores o funciones que facilitan la programación. Además no actualizar el entorno puede provocar incompatibilidades, pérdida de soporte o errores de ejecución, afectando directamente al proyecto.

## 2.5 Generación de ejecutables a partir de código fuente en distintos lenguajes en un mismo IDE

1.El IDE escogido fue Visual Studio Code. Para el programa en python necesitas tener python y la extensión Python mientras que en Java necesitas un JDK y la extensión de Java. En ambos lenguajes el proceso de ejecución es similar donde primero se configura el entorno (interprete para Python y JDK para java), luego escribir el código y por último la ejecución.
La diferencia está en que Python se ejecuta directamente gracias al intérprete mientras que Java requiere compilación previa a bytecode.

![VSC python](assets/images/VSC_python.png)
![VSC java](assets/images/VSC_java.png)

2.La principal diferencia en la generación del ejecutable entre Python y Java es que Python no genera un archivo ejecutable independiente, ya que se interpreta directamente con el intérprete, mientras que Java primero compila el código fuente a bytecode y luego se ejecuta en la JVM.

## 2.6 Generación de ejecutables con diferentes IDEs a partir del mismo código fuente 

1.Al ejecutar el mismo programa en los dos IDEs no se nota diferencia en la ejecución del código, ambas lo ejecutan y lo muestran en la terminal. La principal diferencia está en lo visual, ya que cada IDE tiene su interfaz.

![VSC python](assets/images/VSC_python.png)
![Pycharm python](assets/images/Pycharm_python.png)

2.En cuanto a comodidad, aunque Visual Studio Code funciona muy bien para Python, Pycharm me resulta más eficiente, ya que es un IDE especializado en Python y ofrece herramientas integradas muy utiles como puede ser el autocompletado más avanzado, debugging, integración con testing. Además, al ser el IDE que más tiempo he usado, ya me he acostumbrado a su funcionamiento, lo que hace que la programación sea más rápida y fluida.

Pero al estar probando Visual Studio Code, considero que lo prefiero para programar en multilenguaje, ya que permite trabajar con distintos lenguajes dentro del mismo IDE de manera rápida y flexible. Su sistema de extensiones facilita agregar soporte para Python, Java, JavaScript, C++ y muchos otros, todo sin necesidad de cambiar de programa.