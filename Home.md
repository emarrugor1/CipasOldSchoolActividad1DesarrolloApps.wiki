# Actividad 1 desarrollo de apps

## Proceso de desarrollo:

### 1. Clonar el proyecto.

* `git clone https://github.com/emarrugor1/CipasOldSchoolActividad1DesarrolloApps.git`

### 2. Cambiar rama master a la rama de development.

* `git checkout development`

### 3. Crear una rama feature a partir de la rama de development.

* `git checkout -b feature/nombre_de_la_funcionalidad`

Si se producen cambios en la rama development, actualizar primero la rama development y luego crear la rama feature.

1.  `git checkout development`

2. `git pull`

3. `git checkout -b feature/nombre_de_la_funcionalidad`

### 4. Trabajar la funcionalidad deseada.

En este punto, se desarrolla la funcionalidad deseada.

### 5. añadir los archivos cambiados al staging area y hacer commit.

1. `git add .` or `git add _nombre_del_archivo_`

2. `git commit -m "mensaje descriptivo del commit"`

### 6. Subir los cambios al repositorio remoto.

* `git push`

Si no existe la rama en el repositorio remoto, se debe correr el siguiente comando:

* `git push --set-upstream origin feature/nombre_de_la_funcionalidad`

### 7. Crear un pull request.

Dirigirse a la pestaña de **_Pull requests_** y luego al botón verde **_New pull request_**
![image](https://github.com/emarrugor1/CipasOldSchoolActividad1DesarrolloApps/assets/146152882/30ae1ec9-25b5-4061-9e6e-33e4bff226d4)

Seleccionar la rama origen y la rama destino

![image](https://github.com/emarrugor1/CipasOldSchoolActividad1DesarrolloApps/assets/146152882/160a6bed-971d-4224-9aca-e58469eabbe5)

Por último, presionar el botón verde **_Create pull request_**

![image](https://github.com/emarrugor1/CipasOldSchoolActividad1DesarrolloApps/assets/146152882/406adb21-1d1e-4a74-9630-ccfb431ea364)


### 8. Aprobar o desaprobar pull request por los miembros del equipo de desarrollo.

Se aprueba o desaprueba el pull request por parte de los miembros del equipo