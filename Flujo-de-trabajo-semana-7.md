## Repositorios
|Nombre|Ubicación (url/directorio)|Propósito|
|------|--------------------------|---------|
|MISW-4101-202411-Grupo025|https://github.com/MISW-4101-Practicas/MISW4101-202411-Grupo025|Gestionar los cambios y avances del código del proyecto del curso.
|Respositorio local de desarrollo| * /Users/laura/Documents/Universidad/practicas/MISW4101-202411-Grupo025|Gestionar los cambios y avances del código que se hagan localmente|
|| * /Users/santiagopaeres/MEGA/Universidad/2024-I/AGILISMO/MISW4101-202411-Grupo025 |Gestionar los cambios y avances del código que se hagan localmente|

## Ramas
|Nombre rama|Propósito|Responsable(s)|
|-----------|---------|--------------|
|main             |Almacenar la versión funcional más reciente del código del proyecto y versionar los cambios realizados al código.|Santiago y Laura|
|develop          |Integrar las ramas de funcionalidades.|Santiago y Laura|
|feature/hu002    |Almacenar el código de la funcionalidad de la [HU002](HU002).|Santiago|
|feature/hu003    |Almacenar el código de la funcionalidad de la [HU003](HU003).|Santiago|
|feature/hu006    |Almacenar el código de la funcionalidad de la [HU006](HU006).|Laura|
|feature/hu009    |Almacenar el código de la funcionalidad de la [HU009](HU009).|Santiago y Laura|
|feature/hu011    |Almacenar el código de la funcionalidad de la [HU011](HU011).|Laura|
|release          |Almacenar la versión funcional más reciente del código del proyecto y versionar los cambios realizados al código _antes_ de hacer merge con main.|Santiago y Laura|

## Acuerdos
|Acción|Quién|Cuándo|Dónde|
|------|-----|------|-----|
|Descargar cambios (pull) desde repositorio remoto.|Santiago y Laura|Al finalizar la integración de funcionalidades.|Rama main local|
|Descargar cambios (pull) desde repositorio remoto.|Santiago y Laura|Al finalizar el desarrollo de una funcionalidad y antes de integrarla.|Rama develop local|
|Solucionar conflictos.|Santiago y Laura|Al actualizar los cambios desde repositorio remoto y recibir una notificación de conflicto en el repositorio local.|Rama develop local|
|Subir cambios (push) a repositorio remoto en ciclo TDD.|Santiago y Laura|Al escribir una prueba que falla en el ciclo TDD, y al escribir el código que hace que una prueba pase en el ciclo TDD. <br> El mensaje de commit de la prueba que falla debe tener el estándar <código historia>_<caso de prueba>_(Rojo), por ejemplo, “HU001_Verificar que los campos no estén vacíos_(Rojo)”. <br> El mensaje de commit del código que hace que la prueba pase debe tener el estándar <código historia>_<caso de prueba>_(Verde), por ejemplo, “HU001_Verificar que los campos no estén vacíos_(Verde)”.|Ramas feature remotas| 
|Hacer un release del proyecto.|Santiago y Laura|Al haber implementado todas las HUs indicadas con sus pruebas corriendo exitosamente y tener un front funcional de acuerdo a los criterios de aceptación.|Repositorio remoto, bajo el nombre Release v1.0.0| 
