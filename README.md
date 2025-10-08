# Gestor-de-presupuestos
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Gestor de Presupuesto</title>
</head>
<body>
  <h1>Gestor de Presupuesto</h1>
  <div id="salida"></div>

  <script type="module">
    import { actualizarPresupuesto, mostrarPresupuesto, CrearGasto } from './js/gestionPresupuesto.js';

    // Configuramos el presupuesto inicial
    actualizarPresupuesto(1000);

    // Creamos algunos gastos
    const gasto1 = CrearGasto("Alquiler", 500);
    const gasto2 = CrearGasto("Comida", 200);
    const gasto3 = CrearGasto("Transporte", 100);

    // Mostramos el presupuesto y los gastos en la página
    const salida = document.getElementById("salida");
    salida.innerHTML = `
      <p>${mostrarPresupuesto()}</p>
      <p>${gasto1.mostrarGasto()}</p>
      <p>${gasto2.mostrarGasto()}</p>
      <p>${gasto3.mostrarGasto()}</p>
    `;
  </script>
</body>
</html>



// Variable global para el presupuesto
let presupuesto = 0;

// Función para actualizar el presupuesto
function actualizarPresupuesto(valor) {
  if (typeof valor === "number" && valor >= 0) {
    presupuesto = valor;
    return presupuesto;
  } else {
    console.error("Error: el valor debe ser un número no negativo.");
    return -1;
  }
}

// Función para mostrar el presupuesto
function mostrarPresupuesto() {
  return `Tu presupuesto actual es de ${presupuesto} €`;
}

// Función constructora para crear un gasto
function CrearGasto(descripcion, valor) {
  if (typeof valor !== "number" || valor < 0) {
    valor = 0;
  }

  return {
    descripcion: descripcion,
    valor: valor,
    mostrarGasto: function () {
      return `Gasto correspondiente a ${this.descripcion} con valor ${this.valor} €`;
    },
    actualizarDescripcion: function (nuevaDescripcion) {
      this.descripcion = nuevaDescripcion;
    },
    actualizarValor: function (nuevoValor) {
      if (typeof nuevoValor === "number" && nuevoValor >= 0) {
        this.valor = nuevoValor;
      }
    },
  };
}

// Exportamos las funciones para usar en HTML o tests
export { actualizarPresupuesto, mostrarPresupuesto, CrearGasto };


