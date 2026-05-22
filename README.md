# ============================================================
#  ZONA ENDURO RD — GUÍA COMPLETA DE CONFIGURACIÓN
# ============================================================

## ESTRUCTURA DE CARPETAS

zona-enduro-rd/
│
├── index.html              ← Página principal (rifas)
├── verificador.html        ← Verificador de boletos
├── README.md               ← Este archivo
│
├── config/
│   └── config.js           ← ⚙️ ARCHIVO PRINCIPAL DE CONFIGURACIÓN
│
├── uploads/
│   └── rifas/              ← Imágenes de las rifas (jpeg/png/webp)
│       ├── mercedes.jpg
│       ├── mazda.jpg
│       ├── iphones.jpg
│       └── efectivo.jpg
│
└── comprobantes/           ← Donde se guardan los comprobantes de pago
    └── .gitkeep


## PASO 1 — CONFIGURAR config/config.js

Crea el archivo config/config.js con el siguiente contenido
y edita cada valor con tu información real:

-----------------------------------------------------------
// config/config.js
// ⚙️ CONFIGURACIÓN CENTRAL DE ZONA ENDURO RD
// Edita este archivo para actualizar teléfono, métodos de pago, etc.
-----------------------------------------------------------

window.CONFIG = {

  // ─── CONTACTO ─────────────────────────────────────────
  // Número WhatsApp SIN el signo +, con código de país
  // República Dominicana: 1 + 809/829/849 + número
  whatsapp: "18299648009",

  // Mensaje por defecto cuando alguien hace clic en el botón flotante
  whatsapp_mensaje_dudas: "Hola, tengo dudas sobre el proceso de compra de boletos 🎫",

  // ─── MÉTODOS DE PAGO ──────────────────────────────────
  // Agrega, quita o edita los métodos que uses.
  // "id" es interno, "nombre" aparece en el selector,
  // "cuenta" es el número/email que el cliente debe usar para transferir.
  // "titular" es el nombre del dueño de la cuenta.
  metodos_pago: [
    {
      id: "bhd",
      nombre: "BHD (Ahorro)",
      cuenta: "000-000000-0",          // ← Pon tu número de cuenta BHD
      titular: "Zona Enduro RD"        // ← Nombre del titular
    },
    {
      id: "popular",
      nombre: "Popular (Corriente)",
      cuenta: "000-000000-1",          // ← Pon tu número de cuenta Popular
      titular: "Zona Enduro RD"
    },
    {
      id: "qik",
      nombre: "QIK",
      cuenta: "8299648009",            // ← Número de teléfono QIK
      titular: "Zona Enduro RD"
    },
    {
      id: "reservas",
      nombre: "Reservas (Ahorro)",
      cuenta: "000-000000-2",          // ← Pon tu número de cuenta Reservas
      titular: "Zona Enduro RD"
    },
    {
      id: "scotiabank",
      nombre: "Scotiabank (Corriente)",
      cuenta: "000-000000-3",          // ← Pon tu número de cuenta Scotiabank
      titular: "Zona Enduro RD"
    },
    {
      id: "paypal",
      nombre: "PayPal ⚠️ +$1 USD adicional",
      cuenta: "pagos@tudominio.com",   // ← Tu email de PayPal
      titular: "Zona Enduro RD",
      nota: "El pago por PayPal incluye $1 USD adicional por comisión."
    }
  ],

  // ─── RIFAS ACTIVAS ────────────────────────────────────
  // Agrega o quita rifas desde aquí.
  // "imagen" es el nombre del archivo dentro de uploads/rifas/
  rifas: [
    {
      id: "mercedes",
      titulo: "Mercedes Benz C300 AMG",
      categoria: "autos",
      tag: "Premium",
      precio: 300,
      total_boletos: 2000,
      vendidos: 680,
      fecha_sorteo: "Fecha con el 80% vendido",
      imagen: "mercedes.jpg",
      descripcion: "Lujo alemán en estado puro. Sorteo en vivo vía Instagram al llegar al 80% vendido."
    },
    {
      id: "mazda",
      titulo: "Mazda Demio Sport 2020",
      categoria: "autos",
      tag: "Premium",
      precio: 200,
      total_boletos: 2000,
      vendidos: 1980,
      fecha_sorteo: "7 de Marzo 12:55 PM vía Instagram",
      imagen: "mazda.jpg",
      descripcion: ""
    },
    {
      id: "iphones",
      titulo: "4 iPhones 17 Pro Max",
      categoria: "tech",
      tag: "Tech",
      precio: 100,
      total_boletos: 2000,
      vendidos: 1720,
      fecha_sorteo: "Fecha con el 80% vendido",
      imagen: "iphones.jpg",
      descripcion: ""
    },
    {
      id: "efectivo",
      titulo: "2 Premios de RD$100,000",
      categoria: "efectivo",
      tag: "Efectivo",
      precio: 50,
      total_boletos: 2000,
      vendidos: 1340,
      fecha_sorteo: "Fecha con el 80% vendido",
      imagen: "efectivo.jpg",
      descripcion: ""
    }
  ],

  // ─── TEXTOS DEL SITIO ─────────────────────────────────
  hero_titulo_linea1: "Juega,",
  hero_titulo_linea2: "Participa",
  hero_descripcion: "La plataforma #1 en seguridad y premios de lujo en República Dominicana. Accede a la élite de los ganadores.",

  // ─── REDES SOCIALES ───────────────────────────────────
  instagram: "https://www.instagram.com/zonaendurord",
  facebook:  "https://www.facebook.com/zonaendurord",
  tiktok:    "",   // Deja vacío si no tienes TikTok

  // ─── VERIFICADOR ──────────────────────────────────────
  // URL de tu API (si usas backend propio)
  api_url: "/api",

  // ─── CORREO ───────────────────────────────────────────
  email_contacto: "contacto@zonaendurord.com"

};


## PASO 2 — CONECTAR config.js A LOS HTML

En index.html, ANTES del cierre de </body>, agrega esta línea:
<script src="config/config.js"></script>

En verificador.html, haz lo mismo.

Luego en el JavaScript de cada página, reemplaza los valores 
hardcodeados por referencias al config. Por ejemplo:

  ANTES:  href="https://wa.me/18299648009?text=..."
  DESPUÉS: href=`https://wa.me/${CONFIG.whatsapp}?text=${encodeURIComponent(CONFIG.whatsapp_mensaje_dudas)}`

  ANTES:  <option value="bhd" data-cuenta="000-000-0">BHD (Ahorro)</option>
  DESPUÉS: generado dinámicamente con CONFIG.metodos_pago.forEach(...)


## PASO 3 — AGREGAR IMÁGENES DE LAS RIFAS

Coloca las imágenes dentro de uploads/rifas/
con los nombres que pusiste en CONFIG.rifas[].imagen

  Recomendado: 800×500px mínimo, formato .webp o .jpg
  Peso máximo: 200KB por imagen (usa https://squoosh.app para comprimir)


## PASO 4 — CÓMO ACTUALIZAR UNA RIFA

Para cambiar precio, nombre, progreso o cualquier dato:

1. Abre config/config.js
2. Encuentra la rifa en el array CONFIG.rifas[]
3. Edita el valor que necesitas
4. Guarda el archivo
5. Refresca el navegador — los cambios se aplican automáticamente

Ejemplo — cambiar el progreso del Mercedes:
  vendidos: 680   ← cambia este número
  (el porcentaje se calcula automático: vendidos / total_boletos)


## PASO 5 — AGREGAR UNA RIFA NUEVA

En config/config.js, dentro del array CONFIG.rifas[], agrega un bloque nuevo:

    {
      id: "nueva-rifa",
      titulo: "Nombre del Premio",
      categoria: "autos",          // autos | tech | efectivo | motos
      tag: "Premium",              // etiqueta visual
      precio: 150,                 // precio por boleto en RD$
      total_boletos: 2000,
      vendidos: 0,
      fecha_sorteo: "Fecha con el 80% vendido",
      imagen: "nueva-rifa.jpg",    // archivo en uploads/rifas/
      descripcion: "Descripción opcional"
    }


## PASO 6 — CONFIGURAR PAYPAL

1. Entra a paypal.com → Configuración → Email de pago
2. Copia tu email y pégalo en config.js → metodos_pago[paypal].cuenta
3. En config.js también puedes editar el texto de aviso:
   nota: "El pago por PayPal incluye $1 USD adicional por comisión."


## PASO 7 — CORRER EN LOCAL (sin servidor)

Opción A — Abrir directo en el navegador:
  Arrastra index.html al navegador. Funciona para ver el diseño,
  pero las imágenes locales y el config.js pueden no cargar por CORS.

Opción B — Servidor local simple con Python (RECOMENDADO):
  1. Abre una terminal en la carpeta del proyecto
  2. Ejecuta: python3 -m http.server 8080
  3. Abre en el navegador: http://localhost:8080

Opción C — VS Code + extensión Live Server:
  1. Instala la extensión "Live Server" en VS Code
  2. Haz clic derecho en index.html → "Open with Live Server"
  3. Se abre automáticamente en el navegador


## PASO 8 — SUBIR A PRODUCCIÓN (hosting)

Para subir el proyecto a un hosting compartido (cPanel, etc.):

1. Comprime todos los archivos en un .zip
2. Entra al panel de hosting → Administrador de archivos
3. Sube el .zip a public_html
4. Extrae el archivo
5. Listo — visita tu dominio

Para conectar la API real (verificador de boletos):
  El verificador usa fetch('/api/verificar-boleto?q=...')
  Eso apunta a tu backend. Si usas Node.js/PHP/Python,
  el endpoint debe devolver JSON con esta estructura:

  {
    "success": true,
    "data": {
      "boletos": [
        {
          "numero_boleto": "00123",
          "rifa_titulo": "Mercedes Benz C300 AMG",
          "rifa_imagen": "mercedes.jpg",
          "rifa_categoria": "autos",
          "cliente_nombre": "Juan Pérez",
          "cliente_telefono": "8091234567",
          "fecha_compra": "2025-02-01",
          "es_ganador": false
        }
      ],
      "total_pages": 1
    }
  }


## RESUMEN RÁPIDO — COSAS QUE DEBES CAMBIAR SÍ O SÍ

  ✅ config/config.js → whatsapp (tu número real)
  ✅ config/config.js → metodos_pago → cuenta de cada banco
  ✅ config/config.js → metodos_pago → paypal cuenta (tu email)
  ✅ config/config.js → redes sociales (instagram, facebook)
  ✅ uploads/rifas/ → imágenes reales de los premios
  ✅ config/config.js → rifas → vendidos (actualizar el progreso)


## SOPORTE

Si tienes dudas sobre la configuración, comunícate por WhatsApp
al número que configuraste en config.js 😄
