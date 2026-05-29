# webapp_hector13

## 1. Crear un ambiente virtual (Virtual Enviroment)

Crear un virtual emvironment para instalar las librerías necesarias de python.

````shell
python3 -m vent .venv
````

## 2. Iniciar el Virtual Environment

Iniciar el virtual environment para instalar las librerías necesarias para el proyecto.

````shell
source .venv/bin/activate
````

## 3. Actualizar **PIP**

Actualizar el instalador de paquetes de Python **pip**

````shell
pip install --upgrade pip
````

## 4. Install el micro-framework **web.py**

Intalar el micro-framework **web.py** para la creación de Aplicaciones Web utilizando python.

````shell
pip install web.py
````

## 5. Crear el archivo  **requirements.txt**

Crear el archivo **requirements.txt** con la lista de las librerías y versiones de cada una, necesarias para el proyecto.

````shell
pip freeze > requirements.txt
````

## 6. Crear el archivo **runtime.txt**

Crear el **archivo.txt** con la versión de python3 utilizada.

````shell
python3 -V > runtime.txt
````

## 7. Crear el archivo **.gitignore**

Crear el archivo **.gitignore** para indicar las carpetas y archivos que no se van a sincronizar el el repositorio.

````shell
*.pyc
__cache__/
.venv/
````

## 8. Indexar las carpetas y archivos
Indexar ñas carpetas y archivos creados o modificados.

````shell
git add .
````

## 9. Crear el punto de control **commit**

Crear el punto de control con los cambios realizados al proyecto.

````shell
git commit -m "CREATED configuración del virtual enviroment"
````

## 10. Sincronizar los cambios al repositorio 

Sincronizar los cambios realizados al proyecto con el repositorio.

````shell
git push -u origin main//
````