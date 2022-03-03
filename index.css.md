:root{
    --ancho-pagina:1200px;
}
header{
    width: var(--ancho-pagina);
    height: 100px;
    background-color: rgb(255, 255, 255);
    margin: auto;
}
nav{
    width: var(--ancho-pagina);
    height: 80px;
    background-color: aqua;
    margin: auto;
}
.menu{
    float: left;
    text-align: center;
    height: 80px;
    margin: auto;
}
.opcion1{
    background-color: rgba(3, 3, 3, 0.979);
    width: 100%;
}
.contenido{
    width: var(--ancho-pagina);
    height: 300px;
    background-color: rgb(160, 12, 116);
    margin: auto;
}
/* contenido del carrousel */
.contenido2{
    width: var(--ancho-pagina);
    height: 385px;
    background-color:rgb(87, 11, 11);
    margin: auto;
}
/* Acá irán las tablas */
.datos{
    width: 50%;
    float: left;
    height: 240px;
}
.izquierda{
    background-color: rgb(160, 12, 116);
}
.derecha{
    background-color: rgb(160, 12, 116);
}
.enlaces{
    width: var(--ancho-pagina);
    height: 200px;
    background-color: blueviolet;
    margin: auto;
}
.enlaces section{
    width: 25%;
    height: 200px;
    float: left;
}
.azul{
    background-color: rgb(150, 151, 60);
}
.rojo{
    background-color: rgb(245, 118, 118);
}
.gris{
    background-color: rgb(253, 78, 78);
}
.sos{
    background-color: rgb(231, 133, 198);
}
footer{
    width: var(--ancho-pagina);
    height: 35px;
    background-color: rgb(131, 6, 6);
    color: white;
    margin: auto;
}

table {
	width: 80%;
    color: rgb(247, 247, 248);
    background-color: rgb(194, 50, 50);
}


.boton {
    border: 1px solid #2e518b; /*anchura, estilo y color borde*/
    padding: 10px; /*espacio alrededor texto*/
    background-color: #2e518b; /*color botón*/
    color: #ffffff; /*color texto*/
    text-decoration: none; /*decoración texto*/
    text-transform: uppercase; /*capitalización texto*/
    font-family: 'Helvetica', sans-serif; /*tipografía texto*/
    border-radius: 50px; /*bordes redondos*/
    }
h1{
    color: white;
    margin-left: 2ex;
}
h3{
    color: rgb(216, 240, 8);
}
body{
    display: flexbox;
}