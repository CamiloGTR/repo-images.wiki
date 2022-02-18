# Descripción

Establecer **una carpeta embedada en Moodle**, la cual contiene videos que son obtenidos desde Google Drive correspondientes a las clases realizadas por los docentes. De esta manera se evita subir los videos a Youtube y basta con el docente o Jefe de Carrera suba sus videos a las carpetas indicadas, para que luego Moodle sea capaz de embedar la información.

Al compartir un enlace por Google Drive se genera una URL similar a esta:
```
https://drive.google.com/drive/folders/1rPc4tkKFjOJe1X8Of7boPOydkshQ7O7W?usp=sharing
```
De esta dirección debemos obtener el código ID, el cual está después del símbolo "/" y antes del "?". Para nuestro ejemplo corresponde a: "1rPc4tkKFjOJe1X8Of7boPOydkshQ7O7W"
```
https://drive.google.com/drive/folders/1rPc4tkKFjOJe1X8Of7boPOydkshQ7O7W?usp=sharing
```
Luego tomamos ese código y lo pegamos en donde dice IDCARPETA
```
<iframe src="https://drive.google.com/embeddedfolderview?id=IDCARPETA#grid" width="100%" height="500" frameborder="0"></iframe>
```
El  código se debería ver así:
```
<iframe src="https://drive.google.com/embeddedfolderview?id=1rPc4tkKFjOJe1X8Of7boPOydkshQ7O7W#grid" width="100%" height="500" frameborder="0"></iframe>
```
![Código Embed Google Drive Video en Moodle](https://raw.githubusercontent.com/CamiloGTR/repo-images/main/images/zoom-id-carpeta-google.png)

De esta manera, Moodle podrá leer y mostrar el contenido de la carpeta dentro de un aula virtual realizando cualquier tipo de cambio que el usuario realice (cambio de nombre, agregar o eliminar archivo, etc) de forma automática. 