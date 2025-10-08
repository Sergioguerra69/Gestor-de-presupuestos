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
