# Taller 2 (Laboratorio): Configuración de uso de Git y GitHub

## Actividades

En el presente repositorio realizar la siguientes tareas:

1. Clonar (git clone) el repositorio en sus máquinas personales; usar git-bash
<img width="733" height="157" alt="image" src="https://github.com/user-attachments/assets/5c993c0b-acb3-446d-9dc6-373d3983fe3e" />
2. Crear un proyecto con el **IDE de programación Netbeans**, llamado **proyecto01**, el proyecto debe **ser ubicado en la carpeta** creada mediante el proceso de clonación.
<img width="308" height="117" alt="image" src="https://github.com/user-attachments/assets/264e8f08-ab85-478f-89f9-96bde2ec819e" />

3. En la clase Java (.java) creada mediante el proyecto de Netbeans, agregar el siguiente texto, **dentro del método main**, para que se presente dicha información al ejecutar el programa:


```
Ejemplo básico de Java
Versionado a través de Git
Manejado desde GitHub
```
  Recuerde usar la sentencia

```java
System.out.println("Ejemplo básico de Java Versionado a través de Git Manejado desde GitHub");
```
<img width="542" height="285" alt="image" src="https://github.com/user-attachments/assets/ddfb361a-1e9d-4df8-b251-9d58ab380bfd" />

4. Regresar al git-bash (verificar que estemos dentro de la carpeta clonada, pwd)
<img width="472" height="71" alt="image" src="https://github.com/user-attachments/assets/0ec6bdc5-5751-4e36-8666-ad4c5d1c982a" />

5. Ejecutar el comando

```
git status
<img width="798" height="207" alt="image" src="https://github.com/user-attachments/assets/fa839074-60fd-4ddc-96ca-87dcd496a83a" />

```
Analizar la salida en consola

6. Ejecutar el comando

```
git add .
```
<img width="711" height="265" alt="image" src="https://github.com/user-attachments/assets/c5b56ded-baec-4444-acd3-8c396376c4a5" />

7. Ejecutar el comando

```
git commit -a -m "primer commit"
```
<img width="730" height="217" alt="image" src="https://github.com/user-attachments/assets/1e3916af-ee12-4a16-8dfa-ddad56309c12" />

8. Ejecutar el comando

```
git push
```
<img width="756" height="187" alt="image" src="https://github.com/user-attachments/assets/4b9f4ea1-af9f-4127-b561-2034a7dd0faa" />

Es posible que deba usar el proceso de autenticación con el token (creado previamente)

9. Verificar que el repositorio en su cuenta de GitHub esté actualizado; en caso de no estar actualizado, **debe revisar los casos previos**.

10. Regresar al IDE Netbeans, en su máquina persona y modificar la clase de Java creada en el proyecto de Netbeans, con el siguiente texto, para que se muestre cuando se ejecute el programa:

```
Ejemplo de Java
Manejado desde GitHub
Versionado a través de Git
Creado por <ubicar su usuario de github>
```
<img width="551" height="140" alt="image" src="https://github.com/user-attachments/assets/474abe6c-5d0f-42b8-9013-07cdcfa0fd30" />

11. Ejecutar el comando

```
git add .
<img width="712" height="115" alt="image" src="https://github.com/user-attachments/assets/a84ae062-9bcf-4282-a679-07243c1a78cb" />

```
En esta **circunstacia el comando git add sería opcional**; pues, no hay archivos nuevos que gestionar, solo archivos modificados.

12. Ejecutar el comando

```
git commit -a -m "segundo commit"
```
<img width="697" height="117" alt="image" src="https://github.com/user-attachments/assets/97bf0e98-4829-45ac-8bac-63d41668e302" />

13. Ejecutar el comando

```
git push
```
<img width="713" height="62" alt="image" src="https://github.com/user-attachments/assets/40db79df-04e3-4f87-9db6-06ae57d0a196" />

14. Verificar que el repositorio en su cuenta de github esté actualizado.

15. Crear un proyecto con el **IDE de programación Netbeans**, llamado proyecto02, el proyecto debe ser ubicado en la carpeta creada mediante el proceso de clonación.
<img width="231" height="178" alt="image" src="https://github.com/user-attachments/assets/2f22b15d-7c91-46f0-9c77-74a0ffa5f8ad" />

16. En la clase de Java creada mediante el proyecto de Netbeans, agregar el siguiente texto, para que se presente al ejecutar el programa:

```
Ejemplo dos básico de Java
Versionado a través de Git
Manejado desde GitHub
Además se usar GitHubClassroom
```
<img width="465" height="281" alt="image" src="https://github.com/user-attachments/assets/cf98be20-1e0b-4a3f-b3e1-e06c1fdb7edf" />


# Cambio en GitHub
* Este cambio fue hecho directamente en GitHub
17. Regresar al git-bash (verificar que estemos dentro de la carpeta clonada)
18. Ejecutar el comando

```
git status
```
<img width="693" height="275" alt="image" src="https://github.com/user-attachments/assets/f8b1421f-11b4-4b3b-92af-dce56bd848f7" />

Analizar la salida en consola

19. Ejecutar el comando

```
git add .
```
<img width="797" height="42" alt="image" src="https://github.com/user-attachments/assets/ef05ce73-c681-4c4c-a828-4dfd0191a3a9" />


20. Ejecutar el comando

```
git commit -a -m "tercer commit, trabajando con Git y GitHubClassroom"
```
<img width="796" height="198" alt="image" src="https://github.com/user-attachments/assets/d5e9656d-fac9-4300-8aae-134c9be2ce6f" />

21. Ejecutar el comando

```
git push
<img width="806" height="181" alt="image" src="https://github.com/user-attachments/assets/f55cab89-0203-45da-8260-a447aea7c973" />

```
22. Verificar que el repositorio en su cuenta de **GitHub** esté actualizado.

23. Simular un cambio remoto, para ello se generará un cambio directo en la plataforma GitHub

* Localiza el archivo README.md
* Haz clic en el ícono de edición (lápiz) para modificar el archivo directamente en GitHub.
* Agrega una línea de texto simple, como:

```md
# Cambio en GitHub
* Este cambio fue hecho directamente en GitHub
```
* Haz Commit del cambio directamente en la interfaz web de GitHub (usando el botón "Commit changes")
* **Atención**: El repositorio en GitHub tiene un commit que tu máquina local aún no tiene.

24. Sincronizar cambios a la Máquina Local (Usando git pull)
* Regresar a Git-Bash en tu máquina local (dentro de la carpeta clonada)
* Analizar la salida en consola: Git mostrará que ha descargado un commit y ha fusionado (merged) los cambios en tu rama local.

25. Verificar la integración del Cambio

* Abrir el archivo README.md y verificar que la línea que agregaste en GitHub
