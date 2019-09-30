# Desarrollo del Curso 
## Vídeo 1 Presentación.
[Volver](https://github.com/AlvaroRubilar/PildorasHtml5/wiki/Desarrollo-del-Curso#desarrollo-del-curso)
## Vídeo 2 Conceptos Básicos.
* Creación archivo primera_web.html

[Volver](https://github.com/AlvaroRubilar/PildorasHtml5/wiki/Desarrollo-del-Curso#desarrollo-del-curso)
## Vídeo 3
* Etiquetas title, link y estructura del cuerpo
* Seguimos trabajando con el archivo primera_web.html
### Organización del body
#### Cabecera
```html
<heather> </heather>

```
#### Barra de navegación
```html
<nav> </nav>
```
#### Barra Lateral
```html
<aside> </aside>
```
#### Conenido Principal
```html
<section> </section>
```
#### Información Institucional
```html
<footer> </footer>
```
#### Modelo caja contenedor (Tipo tabla)
```html
<div> </div>
```
[Volver](https://github.com/AlvaroRubilar/PildorasHtml5/wiki/Desarrollo-del-Curso#desarrollo-del-curso)
## Vídeo 4
* Estructura del cuerpo.
* Nuevos Elementos Organizativos.
* Padres hijos y hermanos.
```html
<section>
    <article>
        <h1></h1>
        <p></p>
        <footer></footer>
    </article>
</section>

```
* En Firefox y Chrome se debe hacer solo un`<h1>` porque los demás cambian de tamaño.
* Seguimos trabajando con el archivo primera_web.html

[Volver](https://github.com/AlvaroRubilar/PildorasHtml5/wiki/Desarrollo-del-Curso#desarrollo-del-curso)
## Vídeo 5
### Etiquetas figure y figcaption,Nuevas y viejas etiquetas
* figure inserta imagen
* figcaption comentario de la imagen.
* Nuevas y viejas etiquetas.


| Etiqueta | Uso Semántico en HTML5 |
| --- | --- |
| `<mark></mark>` | **Marcar un texto**, sin importancia ni énfasis. (De acuerdo a las circunstancias del momento) |
| `<em></em>` | Para indicar **énfasis** en cursiva. Sustituye a la etiqueta `<i></i>`|
| `<strong></strong>` | Marcar texto importante en negrita|
|`<b></b>`| En desuso |
|`<small></small>`| Presentar textos legales |
| `<cite></cite>`| Títulos de libros, canciones, películas, trabajos propios |
| `<address></address>`| Para información de contacto. Debe ir dentro del **footer** |
|`<time></time>`| Representa fecha y hora`<time datetime="2014-09-11">`|
* Seguimos trabajando con el archivo primera_web.html.


[Volver](https://github.com/AlvaroRubilar/PildorasHtml5/wiki/Desarrollo-del-Curso#desarrollo-del-curso)
## Vídeo 6 Trabajando la apariencia
### Evolución
<ol>
 <li>HTML con atributos de etiquetas</li>
 <li> Separación de estructura y apariencia
  <ul>
   <li>Estructura= HTML Apariencia=CSS</li>
  </ul>
 </li>
 <li>Estructura=HTML5 Apariencia=CSS3</li>
</ol>

### ¿Dónde colocar el código CSS?
1. En un archivo independiente
    * Archivo independiente con extensión CSS.
2. En la cabecera de documento HTML
    * Dentro de la etiqueta head.
3. Dentro de etiqueta
    * Estilo inline. Casos muy concretos.
### Selectores comunes en CSS

* Hay selectores por etiqueta( body, h1, etc.), por id o por clase.
* seguimos trabajando con primera_web.html y se ha incorporado miHojaDeEstilos.css


[Volver](https://github.com/AlvaroRubilar/PildorasHtml5/wiki/Desarrollo-del-Curso#desarrollo-del-curso)
## Vídeo 7 Modelo caja-contenedor. Float, margin y padding
* `display: inline;` se distribuyen de forma horizontal y desaparecen los puntos
* `float: left;` hace que el aside(barra lateral) este ubicado en la izquierda flotando.
* `height:1200px` da el tamaño del bloque.
* `margin-top:-4px;` disminuye el margen 4 hacia abajo.
* `padding-top: 5px;` espacio entre el borde y el bloque.


![margin padding border width height  ](https://sabe.io/classes/css/css-box-model-padding-border-margin/css-box-model.png "margin padding border width height" )
* `<style></style>` tiene prioridad sobre el archivo  en el documento, se ubica en el head.
* ` <li style="background-color: deepskyblue">` estilo en linea tiene prioridad sobre head y el archivo.
* Seguimos trabajando con primera_web.html y se ha modifcado miHojaDeEstilos.css


[Volver](https://github.com/AlvaroRubilar/PildorasHtml5/wiki/Desarrollo-del-Curso#desarrollo-del-curso)
## Vídeo 8 CSS3: Nuevos Selectores, Nuevas Reglas

* El selector de clase `.miestilo` se puede aplicar a varios elementos, en cambio el selector de id `#mi estilo` solo se aplica a un elemento.
* Se aplica el selector CSS atributo valor ` p[name="misElementos"]`.
* Si se usa el acento circunflejo ^ `p[name ^= "mis"]` se aplica a todos los valores que comiencen con "mis".
* Si se usa el símbolo $ `p[name $= "os"]` se aplica a todos los valores que terminan con "os"
* Si se usa el símbolo `*` `p[name *= "n"]` solo se aplica a los valores que contengan la letra "n"
* La pseudoclase`p:nth-child(2)` se aplica al segundo hijo del grupo de hermanos. Al usar `p:nth-child(odd)` se aplica solo a los hijos impares.
* La pseudoclase `p:first-child` se aplica solo a los primer hijo.
* La pseudoclase `p:last-child` se aplica a los último hijo.
* La pseudoclase `p:only-child` se aplica solo a los hijos únicos.
* La etiqueta `<span></span>` solo sirve para aplicar estilo a lo que está dentro de ella, no tiene otra particularidad.
```css
 #principal{
      width: 500px;/* define ancho */
      background-color:crimson;
      text-align: center;
      margin: 15px auto;/* [arriba,abajo] [izquierda,derecha] */
      padding: 15px;/* [arriba, derecha, abajo, izquierda] */
      border: 3px solid; /* [arriba, derecha, abajo, izquierda] */
      border-color:darkred;
      border-radius: 20px 5px 15px 40px;/* arriba, derecha, abajo e izquierda */
      box-shadow: rgb(97, 96, 96) 5px 5px 10px;/* color derecha abajo difuminado*/

  }
  #título{
      font: 36px Verdana,Genova,sans-serif;
      text-shadow:rgb(40, 50, 139) 3px 3px 5px;
  }
```

[Volver](https://github.com/AlvaroRubilar/PildorasHtml5/wiki/Desarrollo-del-Curso#desarrollo-del-curso)
## Vídeo 9 CSS3: Degradados, Transisicones y Efectos Dinámicos
* Usar fuente propia en CSS
```css
 @font-face{
    font-family:"MiPropiaFuente";
    src:url("BAUHS93.TTF")format('opentype');
  }
```
* Degradado lineal según el explorador
```css
#principal{
      background: -moz-linear-gradient(left, blue 70% , azure );/*mozilla*/
      background: -webkit-linear-gradient(left, blue , azure  );/* chrome y edge*/
      background: -ms-linear-gradient(left, blue, azure);
      background: -o-linear-gradient(left, blue, azure);/* opera */
  }
```
* Degradado radial según explorador
```css
#principal{
      background: -moz-radial-gradient(center,circle, salmon, yellow);
      background: -webkit-radial-gradient(center,ellipse, red,rgb(231, 248, 133));
  }

```
* Transparencia de color 
```css
#título{

      color: rgba(10, 10, 10, 0.9);
  }

```
* Borde exterior
```css
#principal{
      outline: 2px dashed rgba(24, 7, 172, 0.9);
      outline-offset: 15px;
   }
```
* Escalas
```css
#principal{
      -moz-transform: scale(0.5,-1);
   }
```
* Rotación
```css
#principal{
       -moz-transform: rotate(22deg);
   }
```
* Perspectiva o skew
```css
#principal{
        -moz-transform: skew(28deg);
   }
```
* Rotación animada ` -moz-transition: -moz-transform 2s case 0.5s;`
``` css
 #principal:hover{
    -moz-transform: rotate(5deg);
  }
```