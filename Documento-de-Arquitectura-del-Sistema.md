<html>
<body>
<!--StartFragment--><h1 data-section-id="1pp0ihj" data-start="192" data-end="237" class="PDq2pG_selectionAnchorContainer">Documento de Arquitectura del Sistema (DAS)<span aria-hidden="true" class="PDq2pG_selectionAnchor"></span></h1>
<h2 data-section-id="1j1fnrl" data-start="239" data-end="316">Sistema de Control de Inventario y Ventas - PetShop "Entre Perros y Gatos"</h2>
<p data-start="318" data-end="358"><strong data-start="318" data-end="330">Versión:</strong> 1.0<br data-start="334" data-end="337">
<strong data-start="337" data-end="347">Fecha:</strong> 12/06/2026</p>
<h3 data-section-id="rcqjjq" data-start="360" data-end="377">Elaborado por</h3>
<ul data-start="378" data-end="496">
<li data-section-id="1vdcfzr" data-start="378" data-end="398">
Brenda Castiblanco
</li>
<li data-section-id="18oyvq4" data-start="399" data-end="415">
Camilo Hurtado
</li>
<li data-section-id="kxssvz" data-start="416" data-end="439">
Juan Pablo Valderrama
</li>
<li data-section-id="5k96gv" data-start="440" data-end="457">
Juan Camilo Gil
</li>
<li data-section-id="1fg57sc" data-start="458" data-end="478">
Robinson Almonacid
</li>
<li data-section-id="ev07nq" data-start="479" data-end="496">
Mauren Gonzalez
</li>
</ul>
<hr data-start="498" data-end="501">
<h1 data-section-id="1qay8no" data-start="503" data-end="527">Historial de Versiones</h1>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
Versión | Fecha | Autor | Descripción
-- | -- | -- | --
1.0 | 05/06/2026 | Equipo de desarrollo | Creación del documento

</div></div>
<hr data-start="686" data-end="689">
<h1 data-section-id="12q5wz1" data-start="691" data-end="705">Introducción</h1>
<p data-start="707" data-end="884">El sistema fue desarrollado para el PetShop <strong data-start="751" data-end="777">"Entre Perros y Gatos"</strong> con el propósito de optimizar los procesos relacionados con inventario, ventas, clientes y administración.</p>
<p data-start="886" data-end="1072">La solución centraliza toda la información en una plataforma web, mejorando la trazabilidad de las operaciones, la seguridad de los datos y la eficiencia en los procesos administrativos.</p>
<hr data-start="1074" data-end="1077">
<h1 data-section-id="8j30i4" data-start="1079" data-end="1089">Problema</h1>
<p data-start="1091" data-end="1185">La gestión manual o distribuida de la información genera diversos inconvenientes, entre ellos:</p>
<ul data-start="1187" data-end="1371">
<li data-section-id="1t7pb5n" data-start="1187" data-end="1218">
Inconsistencias en los datos.
</li>
<li data-section-id="3ogwxp" data-start="1219" data-end="1263">
Dificultades para controlar el inventario.
</li>
<li data-section-id="p9xelv" data-start="1264" data-end="1299">
Errores en el registro de ventas.
</li>
<li data-section-id="1jjr0i2" data-start="1300" data-end="1371">
Baja disponibilidad de información para apoyar la toma de decisiones.
</li>
</ul>
<hr data-start="1373" data-end="1376">
<h1 data-section-id="1a53blr" data-start="1378" data-end="1398">Solución Propuesta</h1>
<p data-start="1400" data-end="1556">Se plantea el desarrollo de una aplicación web basada en una <strong data-start="1461" data-end="1508">arquitectura cliente-servidor de tres capas</strong>, que permita administrar de forma centralizada:</p>
<ul data-start="1558" data-end="1626">
<li data-section-id="11ue60t" data-start="1558" data-end="1568">
Usuarios
</li>
<li data-section-id="izmqhz" data-start="1569" data-end="1579">
Clientes
</li>
<li data-section-id="1e05su6" data-start="1580" data-end="1592">
Categorías
</li>
<li data-section-id="1gybj5r" data-start="1593" data-end="1604">
Productos
</li>
<li data-section-id="18c8n77" data-start="1605" data-end="1617">
Inventario
</li>
<li data-section-id="9hwf5f" data-start="1618" data-end="1626">
Ventas
</li>
</ul>
<p data-start="1628" data-end="1738">La plataforma contará con una interfaz segura y centralizada para facilitar la gestión de toda la información.</p>
<hr data-start="1740" data-end="1743">
<h1 data-section-id="mxeu8j" data-start="1745" data-end="1756">Objetivos</h1>
<h2 data-section-id="1imyet" data-start="1758" data-end="1777">Objetivo General</h2>
<p data-start="1779" data-end="1898">Implementar un sistema web que permita administrar eficientemente el inventario y las ventas del PetShop, garantizando:</p>
<ul data-start="1900" data-end="1992">
<li data-section-id="1pfo8hy" data-start="1900" data-end="1931">
Integridad de la información.
</li>
<li data-section-id="1e2pudz" data-start="1932" data-end="1957">
Control del inventario.
</li>
<li data-section-id="kiuopq" data-start="1958" data-end="1992">
Trazabilidad de las operaciones.
</li>
</ul>
<h2 data-section-id="3h5v3h" data-start="1994" data-end="2018">Objetivos Específicos</h2>
<ul data-start="2020" data-end="2270">
<li data-section-id="1sbc89f" data-start="2020" data-end="2049">
Gestionar usuarios y roles.
</li>
<li data-section-id="1hzs6na" data-start="2050" data-end="2086">
Administrar clientes y categorías.
</li>
<li data-section-id="140qqs0" data-start="2087" data-end="2122">
Registrar productos e inventario.
</li>
<li data-section-id="323un6" data-start="2123" data-end="2184">
Controlar las ventas y actualizar automáticamente el stock.
</li>
<li data-section-id="1bqkfup" data-start="2185" data-end="2216">
Generar consultas y reportes.
</li>
<li data-section-id="vrukdn" data-start="2217" data-end="2270">
Garantizar la seguridad mediante autenticación JWT.
</li>
</ul>
<hr data-start="2272" data-end="2275">
<h1 data-section-id="o4t96p" data-start="2277" data-end="2303">Arquitectura del Sistema</h1>
<h2 data-section-id="2wrt9p" data-start="2305" data-end="2329">Estilo Arquitectónico</h2>
<p data-start="2331" data-end="2472">El sistema implementa una <strong data-start="2357" data-end="2404">Arquitectura en Capas (3-Tier Architecture)</strong> utilizando el patrón <strong data-start="2426" data-end="2446">Cliente-Servidor</strong> y servicios <strong data-start="2459" data-end="2471">API REST</strong>.</p>
<h3 data-section-id="6wid3a" data-start="2474" data-end="2483">Capas</h3>
<h3 data-section-id="1jb4w7d" data-start="2485" data-end="2509">Capa de Presentación</h3>
<p data-start="2511" data-end="2556">Responsable de la interacción con el usuario.</p>
<p data-start="2558" data-end="2573"><strong data-start="2558" data-end="2573">Tecnologías</strong></p>
<ul data-start="2575" data-end="2602">
<li data-section-id="16pevk0" data-start="2575" data-end="2582">
HTML5
</li>
<li data-section-id="1j40wpk" data-start="2583" data-end="2589">
CSS3
</li>
<li data-section-id="1oinkpn" data-start="2590" data-end="2602">
JavaScript
</li>
</ul>
<hr data-start="2604" data-end="2607">
<h3 data-section-id="5wa5og" data-start="2609" data-end="2638">Capa de Lógica de Negocio</h3>
<p data-start="2640" data-end="2727">Contiene toda la lógica del sistema y procesa las solicitudes provenientes del cliente.</p>
<p data-start="2729" data-end="2744"><strong data-start="2729" data-end="2744">Tecnologías</strong></p>
<ul data-start="2746" data-end="2768">
<li data-section-id="fjub3z" data-start="2746" data-end="2755">
Node.js
</li>
<li data-section-id="18cykf9" data-start="2756" data-end="2768">
Express.js
</li>
</ul>
<hr data-start="2770" data-end="2773">
<h3 data-section-id="i893g9" data-start="2775" data-end="2792">Capa de Datos</h3>
<p data-start="2794" data-end="2850">Gestiona el almacenamiento permanente de la información.</p>
<p data-start="2852" data-end="2866"><strong data-start="2852" data-end="2866">Tecnología</strong></p>
<ul data-start="2868" data-end="2875">
<li data-section-id="16wc4lu" data-start="2868" data-end="2875">
MySQL
</li>
</ul>
<hr data-start="2877" data-end="2880">
<h1 data-section-id="12z5tgd" data-start="2882" data-end="2902">Perspectiva Lógica</h1>
<h2 data-section-id="1n35tr5" data-start="2904" data-end="2926">Actores del Sistema</h2>
<ul data-start="2928" data-end="2975">
<li data-section-id="rs2ftv" data-start="2928" data-end="2943">
Administrador
</li>
<li data-section-id="17brm8d" data-start="2944" data-end="2954">
Vendedor
</li>
<li data-section-id="ptpabu" data-start="2955" data-end="2975">
Usuario autorizado
</li>
</ul>
<h2 data-section-id="1hzcj1c" data-start="2977" data-end="2992">Casos de Uso</h2>
<ul data-start="2994" data-end="3170">
<li data-section-id="vjaskz" data-start="2994" data-end="3012">
Inicio de sesión
</li>
<li data-section-id="qumfjh" data-start="3013" data-end="3034">
Gestión de usuarios
</li>
<li data-section-id="koybjr" data-start="3035" data-end="3056">
Gestión de clientes
</li>
<li data-section-id="11unzhq" data-start="3057" data-end="3080">
Gestión de categorías
</li>
<li data-section-id="1qe3d67" data-start="3081" data-end="3103">
Gestión de productos
</li>
<li data-section-id="1s4c7tv" data-start="3104" data-end="3127">
Gestión de inventario
</li>
<li data-section-id="adtjoj" data-start="3128" data-end="3147">
Gestión de ventas
</li>
<li data-section-id="v9jh1o" data-start="3148" data-end="3170">
Consulta de reportes
</li>
</ul>
<!--EndFragment-->
</body>
</html>

<html>
<body>
<!--StartFragment--><h1 data-section-id="19iy7h8" data-start="3177" data-end="3204" class="PDq2pG_selectionAnchorContainer">Perspectiva de Desarrollo<span aria-hidden="true" class="PDq2pG_selectionAnchor"></span></h1>
<h2 data-section-id="1s0x041" data-start="3206" data-end="3229">Modelo de Despliegue</h2>
<pre class="overflow-visible! px-0!" data-start="3231" data-end="3329"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Cliente Web</span><br><span>      │</span><br><span>      ▼</span><br><span>Servidor Node.js / Express</span><br><span>      │</span><br><span>      ▼</span><br><span>Base de Datos MySQL</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<h2 data-section-id="gbp8y1" data-start="3331" data-end="3349">Modelo de Datos</h2>
<p data-start="3351" data-end="3418">El sistema está compuesto por las siguientes entidades principales:</p>
<ul data-start="3420" data-end="3488">
<li data-section-id="11ue60t" data-start="3420" data-end="3430">
Usuarios
</li>
<li data-section-id="izmqhz" data-start="3431" data-end="3441">
Clientes
</li>
<li data-section-id="1e05su6" data-start="3442" data-end="3454">
Categorías
</li>
<li data-section-id="1gybj5r" data-start="3455" data-end="3466">
Productos
</li>
<li data-section-id="18c8n77" data-start="3467" data-end="3479">
Inventario
</li>
<li data-section-id="9hwf5f" data-start="3480" data-end="3488">
Ventas
</li>
</ul>
<blockquote data-start="3490" data-end="3575">
<p data-start="3492" data-end="3575">Se recomienda anexar el diagrama Entidad-Relación (ER) correspondiente al proyecto.</p>
</blockquote>
<hr data-start="3577" data-end="3580">
<h1 data-section-id="1p7q4ix" data-start="3582" data-end="3605">Requisitos de Calidad</h1>
<h2 data-section-id="10x0pcr" data-start="3607" data-end="3619">Seguridad</h2>
<ul data-start="3621" data-end="3719">
<li data-section-id="dnq3iv" data-start="3621" data-end="3650">
Autenticación mediante JWT.
</li>
<li data-section-id="22s1se" data-start="3651" data-end="3687">
Control de acceso basado en roles.
</li>
<li data-section-id="1msodac" data-start="3688" data-end="3719">
Protección de rutas privadas.
</li>
</ul>
<h2 data-section-id="1ipdy2y" data-start="3721" data-end="3751">Rendimiento y Escalabilidad</h2>
<ul data-start="3753" data-end="3838">
<li data-section-id="c5d1z" data-start="3753" data-end="3789">
Arquitectura organizada por capas.
</li>
<li data-section-id="nsfq3l" data-start="3790" data-end="3838">
API REST preparada para futuras integraciones.
</li>
</ul>
<h2 data-section-id="y8apu4" data-start="3840" data-end="3857">Disponibilidad</h2>
<ul data-start="3859" data-end="3929">
<li data-section-id="17g5wf3" data-start="3859" data-end="3892">
Copias de seguridad periódicas.
</li>
<li data-section-id="1ho9utp" data-start="3893" data-end="3929">
Control de versiones mediante Git.
</li>
</ul>
<hr data-start="3931" data-end="3934">
<h1 data-section-id="et4jhq" data-start="3936" data-end="3960">Tecnologías Utilizadas</h1>
<h2 data-section-id="1me02td" data-start="3962" data-end="3972">Backend</h2>
<ul data-start="3974" data-end="3996">
<li data-section-id="fjub3z" data-start="3974" data-end="3983">
Node.js
</li>
<li data-section-id="18cykf9" data-start="3984" data-end="3996">
Express.js
</li>
</ul>
<h2 data-section-id="1codn6z" data-start="3998" data-end="4009">Frontend</h2>
<ul data-start="4011" data-end="4038">
<li data-section-id="16pevk0" data-start="4011" data-end="4018">
HTML5
</li>
<li data-section-id="1j40wpk" data-start="4019" data-end="4025">
CSS3
</li>
<li data-section-id="1oinkpn" data-start="4026" data-end="4038">
JavaScript
</li>
</ul>
<h2 data-section-id="1t622ws" data-start="4040" data-end="4056">Base de Datos</h2>
<p data-start="4058" data-end="4067"><strong data-start="4058" data-end="4067">Motor</strong></p>
<ul data-start="4069" data-end="4076">
<li data-section-id="16wc4lu" data-start="4069" data-end="4076">
MySQL
</li>
</ul>
<p data-start="4078" data-end="4112"><strong data-start="4078" data-end="4112">Herramientas de administración</strong></p>
<ul data-start="4114" data-end="4144">
<li data-section-id="1nnqx69" data-start="4114" data-end="4131">
MySQL Workbench
</li>
<li data-section-id="1dk1nbv" data-start="4132" data-end="4144">
PhpMyAdmin
</li>
</ul>
<hr data-start="4146" data-end="4149">
<h1 data-section-id="1dl4l5b" data-start="4151" data-end="4177">Librerías y Dependencias</h1>
<ul data-start="4179" data-end="4295">
<li data-section-id="18cykf9" data-start="4179" data-end="4191">
Express.js
</li>
<li data-section-id="1n6yehf" data-start="4192" data-end="4214">
JSON Web Token (JWT)
</li>
<li data-section-id="1cbsrrg" data-start="4215" data-end="4229">
MySQL Driver
</li>
<li data-section-id="13b9a5w" data-start="4230" data-end="4263">
Nodemon (entorno de desarrollo)
</li>
<li data-section-id="op2bi2" data-start="4264" data-end="4295">
Git para control de versiones
</li>
</ul>
<hr data-start="4297" data-end="4300">
<h1 data-section-id="ghtszt" data-start="4302" data-end="4333">Requisitos de Infraestructura</h1>
<h2 data-section-id="1g9ebil" data-start="4335" data-end="4362">Servidor de Aplicaciones</h2>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
Recurso | Especificación
-- | --
Memoria RAM | 4 GB
Procesador | 2 vCPU
Almacenamiento | 10 GB

</div></div>
<h2 data-section-id="zg24fw" data-start="4638" data-end="4658">Sistema Operativo</h2>
<ul data-start="4660" data-end="4702">
<li data-section-id="fc6rup" data-start="4660" data-end="4685">
Ubuntu Server 22.04 LTS
</li>
<li data-section-id="c6sdhu" data-start="4686" data-end="4702">
Windows Server
</li>
</ul>
<h2 data-section-id="9mqeuv" data-start="4704" data-end="4719">Servidor Web</h2>
<ul data-start="4721" data-end="4766">
<li data-section-id="16vuoim" data-start="4721" data-end="4728">
NGINX
</li>
<li data-section-id="r0wb83" data-start="4729" data-end="4766">
Despliegue directo mediante Node.js
</li>
</ul>
<hr data-start="4768" data-end="4771">
<h1 data-section-id="1ascwsx" data-start="4773" data-end="4790">Consideraciones</h1>
<p data-start="4792" data-end="4861">Para garantizar la estabilidad y seguridad del sistema se recomienda:</p>
<ul data-start="4863" data-end="5198">
<li data-section-id="ogusbp" data-start="4863" data-end="4906">
Realizar copias de seguridad diariamente.
</li>
<li data-section-id="eaplf9" data-start="4907" data-end="4948">
Mantener las dependencias actualizadas.
</li>
<li data-section-id="1unnw7g" data-start="4949" data-end="5005">
Ejecutar pruebas funcionales antes de cada despliegue.
</li>
<li data-section-id="xvuzqr" data-start="5006" data-end="5077">
Mantener separados los ambientes de desarrollo, pruebas y producción.
</li>
<li data-section-id="1f0u2km" data-start="5078" data-end="5139">
Gestionar certificados SSL/TLS para comunicaciones seguras.
</li>
<li data-section-id="3nkrpq" data-start="5140" data-end="5198">
Implementar monitoreo y registro de eventos del sistema.</li></ul><!--EndFragment-->
</body>
</html>