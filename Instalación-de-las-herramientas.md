# Compilador

## GCC en Windows

### Paso 1. Descargar el compilador:

1. [descarga](https://github.com/brechtsanders/winlibs_mingw/releases/download/13.2.0-16.0.6-11.0.0-ucrt-r1/winlibs-x86_64-posix-seh-gcc-13.2.0-llvm-16.0.6-mingw-w64ucrt-11.0.0-r1.zip)

2. Descompacten el zip de forma que ver el directorio `mingw64`. 
[Botón derecho sobre el archivo descargado, y dar a la opción de “Extraer aquí”]

3. debiera de quedar una carpeta llamada `mingw64`, sobre esa carpeta, 
click derecho y usando la opción "Mover a la carpeta" -> Disco Local (C:) y apretás Mover

![imagen](https://github.com/INGCOM-UNRN-P1/cursada-2023/assets/56625/43340f3e-a0f1-4821-be6f-2e7a6e45b7b4)

![imagen](https://github.com/INGCOM-UNRN-P1/cursada-2023/assets/56625/eb18691b-2d36-4e57-a4a2-edc502c56252)

De forma que quede «`C:\mingw64`»

(Pasos mejorados por JeanFranco99)

4. Configuren la ruta de acceso a las herramientas:

Haciendo clic derecho sobre “Este Equipo” en el Explorador de archivos.

![imagen](https://github.com/INGCOM-UNRN-P1/cursada-2023/assets/56625/75af989d-988e-42ec-b66a-17c29a9c47b5)

(También pueden acceder vía Configuración de Windows ⇾ Acerca de)

![imagen](https://github.com/INGCOM-UNRN-P1/cursada-2023/assets/56625/6fc7446a-43c3-4809-930d-eca8b8d6186e)

Ahí, clic en `Configuración avanzada del sistema`

![imagen](https://github.com/INGCOM-UNRN-P1/cursada-2023/assets/56625/2a7cf191-d133-46e3-9f7c-9b576963ce5a)

Clic en "Variables de entorno"

![imagen](https://github.com/INGCOM-UNRN-P1/cursada-2023/assets/56625/540457c2-b254-4706-aaca-3dafab8200b8)

Ubiquen la "Variable de Sistema" ⇾ `Path`⇾ `Editar`

![imagen](https://github.com/INGCOM-UNRN-P1/cursada-2023/assets/56625/cdfd255c-e564-47bf-90db-afc83ac4ffd0)

Ahí, usen el botón “Nuevo” y agreguen la dirección `C:\mingw64\bin` (exactamente como está)

![imagen](https://github.com/INGCOM-UNRN-P1/cursada-2023/assets/56625/2bf3879b-2504-4d70-819d-4f9f5d8061d0)

De forma que quede:

![imagen](https://github.com/INGCOM-UNRN-P1/cursada-2023/assets/56625/7105fecd-6b84-4326-aec3-bb5d77620116)

5. Cierren sesión en Windows (o reinicien)
6. En una terminal (Con la tecla `WIN+R`, `cmd` y enter), prueben ejecutar `gcc --version`

## Visual Studio Code

Instalen desde [Visual Studio Code](https://code.visualstudio.com/) el entorno.