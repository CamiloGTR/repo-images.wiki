# Descripción
Colección de distintos cambios que fueron necesarias realizar en la máscara de trabajo social usando para ello herramientas que permitieran llevar a cabo la tarrea de la mejor manera posible, sin eliminar partes del código que son fundamentales para el funcionamiento de la máscara.

Abrimos Visual Studio Code y nos traemos el código de la máscara desde Moodle

![Código Moodle](https://raw.githubusercontent.com/CamiloGTR/repo-images/main/images/c%C3%B3digo-trabajo-social01.png)

Pegamos el código en Visual Studio Code y presionamos en la parte inferior "Plain Text". Eso abrirá una barra de búsqueda, en donde escribimos HTML. Eso nos permitirá tener el código con colores para una lectura más fácil:

![HTML Visual Studio Code](https://raw.githubusercontent.com/CamiloGTR/repo-images/main/images/c%C3%B3digo-trabajo-social02.png)
(Este paso sólo se realiza una vez)

Una vez que tenemos los colores, sugiero usar la opción de "Word Wrap" para una mejor lectura del código. Lo que hace es encapsular el código en la ventana de trabajo para navegar de manera vertical. En Windows🤖 se hace con ALT+Z y en MAC🍎 con CMD+Z (creo).

![Word Wrap](https://raw.githubusercontent.com/CamiloGTR/repo-images/main/images/c%C3%B3digo-trabajo-social03.png)

Con Word Wrap navego por el código de manera vertical:👌


![Word Wrap](https://raw.githubusercontent.com/CamiloGTR/repo-images/main/images/c%C3%B3digo-trabajo-social04.png)


Sin Word Wrap debo navegar de manera vertical y horizontal:👎


![Word Wrap](https://raw.githubusercontent.com/CamiloGTR/repo-images/main/images/c%C3%B3digo-trabajo-social05.png)

## Cambiar Link
Los enlaces están definidos dentro de la función:
```
<li>Link a la página</li>
```
![Función listar](https://raw.githubusercontent.com/CamiloGTR/repo-images/main/images/c%C3%B3digo-trabajo-social06.png)

En este caso, se puede ver la URL al recurso de Moodle. Basta con cambiar lo que está entre comillas para redireccionar el enlace a otro recurso. Ejemplo:
```
  <li><a href="https://eva.ecampus.usek.cl/mod/page/view.php?id=105910"><span class="imgA"></span><p>Presentación de los Docentes</p></a></li>
```

```
  <li><a href="https://google.com"><span class="imgA"></span><p>Presentación de los Docentes</p></a></li>
```

Ojo con **evitar comerse alguna comilla**, sino el sistema explota 💣💥

## Cambiar Texto del botón
El texto de un botón estará entre las funciones 
```
<p>Texto del botón</b>.
```
Al mirar el código completo veremos:
```
<div class="botoneraB paddingResp">
     <ul>
       <li><a href="https://www.google.com"><span class="img4"></span><p>Recursos de aprendizaje de la Unidad</p></a></li>
       <li><a href="https://www.google.com"><span class="img4"></span><p>Videos clases zoom</p></a></li>
      </ul>
</div>
```
Por lo tanto para cambiar el texto tendremos que hacer los cambios respetivos según corresponda:
```
<div class="botoneraB paddingResp">
     <ul>
       <li><a href="ENLACE A UN RECURSO"><span class="img4"></span><p>TEXTO DEL BOTÓN</p></a></li>
       <li><a href="ENLACE A UN RECURSO"><span class="img4"></span><p>TEXTO DEL BOTÓN</p></a></li>
      </ul>
</div>
```
