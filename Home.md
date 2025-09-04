Welcome to the mi-talento wiki!
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <title>Mi Talento</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <script src="https://cdn.tailwindcss.com"></script>
</head>
<body class="bg-rose-50 text-gray-800 font-sans">
  <!-- Header -->
  <header class="bg-white shadow-sm">
    <div class="max-w-5xl mx-auto px-6 py-6 flex items-center justify-between">
      <div>
        <h1 class="text-3xl font-extrabold text-rose-700">Mi Talento</h1>
        <p class="text-sm text-rose-500">Asesoría en Recursos Humanos para Trabajadores</p>
      </div>
      <nav class="space-x-6 text-sm">
        <a href="#inicio" class="hover:underline text-rose-600">Inicio</a>
        <a href="#quienes-somos" class="hover:underline text-rose-600">Quiénes somos</a>
        <a href="#ubicacion" class="hover:underline text-rose-600">Ubicación Barrio Santo Domingo</a>
        <a href="#servicios" class="hover:underline text-rose-600">Servicios</a>
        <a href="#pqr" class="hover:underline text-rose-600">PQR</a>
        <a href="#contacto" class="bg-rose-600 text-white px-3 py-2 rounded-lg hover:bg-rose-700 transition">Contacto</a>
      </nav>
    </div>
  </header>

  <!-- Main Content -->
  <main class="max-w-5xl mx-auto px-6 py-10">

    <!-- Inicio -->
    <section id="inicio" class="bg-white p-8 rounded-2xl shadow mb-10">
      <h2 class="text-3xl font-extrabold mb-3 text-rose-700">Bienvenido a <span class="text-rose-500">Mi Talento</span></h2>
      <p class="text-gray-600 mb-4">
        Apoyamos a trabajadores brindando información clara y práctica sobre derechos laborales, contratos, salarios, permisos y más. 
        Consulta nuestros servicios o contáctanos para asesoría personalizada.
      </p>
      <div class="flex gap-4">
        <a href="#contacto" class="bg-rose-600 text-white px-5 py-2 rounded-lg font-semibold hover:bg-rose-700 transition">Solicita Asesoría</a>
        <a href="#servicios" class="px-5 py-2 rounded-lg border border-rose-600 text-rose-600 hover:bg-rose-50 transition">Ver Servicios</a>
      </div>
    </section>

    <!-- Quiénes Somos -->
    <section id="quienes-somos" class="bg-white p-8 rounded-2xl shadow mb-10">
      <h2 class="text-2xl font-bold mb-2 text-rose-700">Quiénes Somos</h2>
      <p class="text-gray-700">
        Somos un equipo especializado en Recursos Humanos dedicado a resolver tus dudas laborales, brindando asesoría confiable y actualizada.<br>
        Nuestra misión es empoderar a los trabajadores con información y acompañamiento profesional.
      </p>
    </section>

    <!-- Ubicación -->
    <section id="ubicacion" class="bg-white p-8 rounded-2xl shadow mb-10">
      <h2 class="text-2xl font-bold mb-2 text-rose-700">Ubicación</h2>
      <p class="text-gray-700 mb-1">
        <span class="font-medium text-rose-600">📍 Barrio Santo Domingo</span>
      </p>
      <p class="text-gray-700">
        Atendemos virtualmente a todo el país. ¡Contáctanos desde cualquier ciudad!
      </p>
    </section>

    <!-- Servicios -->
    <section id="servicios" class="bg-white p-8 rounded-2xl shadow mb-10">
      <h2 class="text-2xl font-bold mb-2 text-rose-700">Servicios</h2>
      <ul class="list-disc pl-6 text-gray-700 space-y-1">
        <li><span class="text-rose-600 font-semibold">Asesoría sobre contratos laborales y prestaciones</span></li>
        <li><span class="text-rose-600 font-semibold">Orientación en casos de despido, renuncia o liquidación</span></li>
        <li><span class="text-rose-600 font-semibold">Consulta sobre permisos, vacaciones y licencias</span></li>
        <li><span class="text-rose-600 font-semibold">Revisión de nómina y derechos salariales</span></li>
        <li><span class="text-rose-600 font-semibold">Atención de PQR (Preguntas, Quejas y Reclamos)</span></li>
      </ul>
    </section>

    <!-- PQR -->
    <section id="pqr" class="bg-white p-8 rounded-2xl shadow mb-10">
      <h2 class="text-2xl font-bold mb-2 text-rose-700">PQR (Preguntas, Quejas y Reclamos)</h2>
      <p class="text-gray-700 mb-3">
        ¿Tienes dudas, inquietudes o necesitas reportar una situación? Escríbenos a través del formulario y te orientaremos de manera confidencial.
      </p>
      <a href="#contacto" class="inline-block bg-rose-600 text-white px-4 py-2 rounded-lg hover:bg-rose-700 transition">Ir a formulario de consulta</a>
    </section>

    <!-- Contacto -->
    <section id="contacto" class="bg-white p-8 rounded-2xl shadow mb-10">
      <h2 class="text-2xl font-bold mb-2 text-rose-700">Contacto</h2>
      <form class="space-y-6">
        <div>
          <label for="nombre" class="block text-sm font-medium text-rose-700">Nombre</label>
          <input type="text" id="nombre" name="nombre" required class="mt-1 block w-full rounded-lg border-rose-300 shadow-sm focus:ring-rose-600 focus:border-rose-600">
        </div>
        <div>
          <label for="correo" class="block text-sm font-medium text-rose-700">Correo electrónico</label>
          <input type="email" id="correo" name="correo" required class="mt-1 block w-full rounded-lg border-rose-300 shadow-sm focus:ring-rose-600 focus:border-rose-600">
        </div>
        <div>
          <label for="mensaje" class="block text-sm font-medium text-rose-700">Mensaje o Consulta</label>
          <textarea id="mensaje" name="mensaje" rows="4" required class="mt-1 block w-full rounded-lg border-rose-300 shadow-sm focus:ring-rose-600 focus:border-rose-600"></textarea>
        </div>
        <button type="submit" class="w-full bg-rose-700 text-white py-3 rounded-lg font-bold hover:bg-rose-800 transition">Enviar Consulta</button>
      </form>
    </section>
  </main>

  <!-- Footer -->
  <footer class="bg-white border-t py-4">
    <div class="max-w-5xl mx-auto px-6 text-center text-rose-400 text-sm">
      © 2025 Mi Talento. Todos los derechos reservados.
    </div>
  </footer>
</body>
</html>