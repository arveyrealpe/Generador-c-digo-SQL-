<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Mini App SQL</title>

<style>
body{
font-family:Arial;
background:#f2f4f7;
padding:20px;
}

.container{
max-width:800px;
margin:auto;
background:white;
padding:20px;
border-radius:10px;
box-shadow:0 3px 10px rgba(0,0,0,0.2);
}

h2{
text-align:center;
}

input,select,textarea,button{
width:100%;
padding:10px;
margin-top:8px;
margin-bottom:10px;
border-radius:6px;
border:1px solid #ccc;
}

button{
background:#2563eb;
color:white;
border:none;
}

button:hover{
background:#1e40af;
}

textarea{
height:200px;
}

.row{
display:flex;
gap:10px;
}
</style>

</head>

<body>

<div class="container">

<h2>Generador SQL</h2>

<label>Nombre de la tabla</label>
<input id="tabla" placeholder="ej: estudiantes">

<div id="columnas"></div>

<button onclick="agregar()">Agregar columna</button>

<button onclick="crearSQL()">Generar CREATE TABLE</button>

<button onclick="insertSQL()">Generar INSERT</button>

<button onclick="selectSQL()">Generar SELECT</button>

<label>Resultado SQL</label>

<textarea id="resultado"></textarea>

<button onclick="copiar()">Copiar SQL</button>

</div>

<script>

function agregar(){

let div=document.createElement("div")
div.className="row"

div.innerHTML=`

<input placeholder="nombre_columna">

<select>

<option>INT</option>
<option>VARCHAR(100)</option>
<option>TEXT</option>
<option>DATE</option>
<option>BOOLEAN</option>

</select>

`

document.getElementById("columnas").appendChild(div)

}

function obtenerColumnas(){

let filas=document.querySelectorAll("#columnas .row")

let columnas=[]

filas.forEach(f=>{

let nombre=f.children[0].value

let tipo=f.children[1].value

if(nombre){

columnas.push({nombre,tipo})

}

})

return columnas

}

function crearSQL(){

let tabla=document.getElementById("tabla").value

let columnas=obtenerColumnas()

let sql="CREATE TABLE "+tabla+" (\\n"

columnas.forEach((c,i)=>{

sql+="  "+c.nombre+" "+c.tipo

if(i<columnas.length-1) sql+=","

sql+="\\n"

})

sql+=");"

document.getElementById("resultado").value=sql

}

function insertSQL(){

let tabla=document.getElementById("tabla").value

let columnas=obtenerColumnas()

let nombres=columnas.map(c=>c.nombre).join(",")

let valores=columnas.map(c=>"''").join(",")

let sql="INSERT INTO "+tabla+" ("+nombres+") VALUES ("+valores+");"

document.getElementById("resultado").value=sql

}

function selectSQL(){

let tabla=document.getElementById("tabla").value

let sql="SELECT * FROM "+tabla+";"

document.getElementById("resultado").value=sql

}

function copiar(){

let text=document.getElementById("resultado")

text.select()

document.execCommand("copy")

alert("SQL copiado")

}

</script>

</body>
</html>
