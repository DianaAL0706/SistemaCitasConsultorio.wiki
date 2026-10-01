# Guías

En esta sección se describen los pasos necesarios para configurar, ejecutar y generar un archivo JAR ejecutable del Sistema de Administración de Citas para Consultorio Clínico.

## Configuración del proyecto

1. Instalar Java Development Kit (JDK) 11.
2. Instalar IntelliJ IDEA.
3. Instalar y configurar Git.
4. Clonar o descargar el repositorio del proyecto desde GitHub.
5. Abrir IntelliJ IDEA y seleccionar la opción para abrir un proyecto existente.
6. Seleccionar la carpeta `SistemaCitasConsultorio`.
7. Verificar que el JDK 11 se encuentre configurado como SDK del proyecto.
8. Esperar a que IntelliJ IDEA cargue y configure los archivos del proyecto.

La aplicación utiliza una carpeta llamada `db` para almacenar la información de doctores, pacientes y citas. Los archivos de datos no se incluyen en el repositorio debido a la configuración del archivo `.gitignore`. Si los archivos no existen al ejecutar el programa, la aplicación los genera automáticamente.

## Ejecución del programa

1. Abrir el proyecto `SistemaCitasConsultorio` en IntelliJ IDEA.
2. Localizar la clase `Main.java` dentro de la carpeta `src`.
3. Abrir la clase `Main.java`.
4. Ejecutar el método `main` mediante la opción **Run 'Main.main()'** de IntelliJ IDEA.
5. Introducir las credenciales del administrador cuando el programa las solicite.
6. Seguir las instrucciones mostradas en la consola para registrar doctores, pacientes y crear citas.

Al iniciar la aplicación, el sistema carga automáticamente la información almacenada previamente en los archivos de la carpeta `db`.

## Generación del archivo JAR ejecutable

Para generar el archivo JAR ejecutable desde IntelliJ IDEA se deben seguir los siguientes pasos:

1. Abrir el proyecto `SistemaCitasConsultorio` en IntelliJ IDEA.
2. Ir al menú **File > Project Structure**.
3. Seleccionar la sección **Artifacts**.
4. Presionar el botón **+** y seleccionar **JAR > From modules with dependencies**.
5. Seleccionar el módulo `SistemaCitasConsultorio`.
6. En **Main Class**, seleccionar la clase `Main`.
7. Seleccionar la opción **extract to the target JAR**.
8. Confirmar la configuración mediante **Apply** y **OK**.
9. Ir al menú **Build > Build Artifacts**.
10. Seleccionar `SistemaCitasConsultorio:jar` y posteriormente **Build**.
11. El archivo generado se encontrará en la carpeta:`out/artifacts/SistemaCitasConsultorio_jar/SistemaCitasConsultorio.jar`

## Ejecución del archivo JAR

Una vez generado el archivo JAR, puede ejecutarse desde IntelliJ IDEA seleccionando el archivo `SistemaCitasConsultorio.jar` y utilizando la opción **Run 'SistemaCitasConsultorio.jar'**.

El JAR contiene las clases necesarias del proyecto y tiene configurada la clase `Main` como punto de entrada de la aplicación.