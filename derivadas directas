<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Calculadora de Derivadas</title>

<script src="https://cdnjs.cloudflare.com/ajax/libs/nerdamer/1.1.13/nerdamer.core.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/nerdamer/1.1.13/Algebra.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/nerdamer/1.1.13/Calculus.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/nerdamer/1.1.13/Solve.min.js"></script>

<style>
body{
    font-family: Arial, sans-serif;
    background:#f4f4f4;
    padding:30px;
}
.container{
    max-width:700px;
    margin:auto;
    background:white;
    padding:20px;
    border-radius:10px;
    box-shadow:0 0 10px rgba(0,0,0,.1);
}
input{
    width:100%;
    padding:12px;
    font-size:18px;
    margin-bottom:10px;
}
button{
    padding:12px 20px;
    font-size:18px;
    cursor:pointer;
}
.resultado{
    margin-top:20px;
    padding:15px;
    background:#eef;
    border-radius:8px;
    font-size:20px;
}
</style>
</head>
<body>

<div class="container">
    <h2>Calculadora de Derivadas</h2>

    <p>Escribe una función en x:</p>

    <input
        type="text"
        id="funcion"
        placeholder="Ejemplo: x^3+2*x^2+5*x+1"
    >

    <button onclick="derivar()">Derivar</button>

    <div class="resultado" id="resultado">
        La derivada aparecerá aquí.
    </div>
</div>

<script>
function derivar() {
    const funcion = document.getElementById("funcion").value;

    try {
        const derivada = nerdamer.diff(funcion, "x").toString();

        document.getElementById("resultado").innerHTML =
            "<b>f(x):</b> " + funcion +
            "<br><br><b>f'(x):</b> " + derivada;
    }
    catch(error){
        document.getElementById("resultado").innerHTML =
            "Error: expresión inválida.";
    }
}
</script>

</body>
</html>
