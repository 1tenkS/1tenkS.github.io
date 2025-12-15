import React from 'react';

// --- Placeholder de Imagen para el Vibe Luxury Street Food ---
// Usamos placehold.co y picsum.photos como ejemplos visuales.
// ¡Reemplaza estas URLs con las fotos reales de tus hamburguesas!

// Placeholder simple (Fondo negro con texto dorado)
const IMAGE_PLACEHOLDER_URL = (name) => `https://placehold.co/600x400/1e1e1e/D4AF37?text=${name.replace(/\s/g, '+')}&font=roboto`;

// URL de la "Cuarto de Libra" proporcionada por el usuario
const CUARTO_DE_LIBRA_URL = 'https://i.imgur.com/wisIP5J.jpeg'; 

// URL de la "Avocado Melt Burger" proporcionada por el usuario
const AVOCADO_MELT_URL = 'https://i.imgur.com/apPuI20.jpeg'; 

// URL de la "Melt Burger" proporcionada por el usuario
const MELT_BURGER_URL = 'https://i.imgur.com/Wx8v7hE.jpeg'; 

// URL de la "BBQ Rings Burger" proporcionada por el usuario
const BBQ_RINGS_URL = 'https://i.imgur.com/ZZVC3uS.jpeg';

// URL de la "Sweet Burger" proporcionada por el usuario
const SWEET_BURGER_URL = 'https://i.imgur.com/NUTZitC.jpeg';

// URL de la "Cheese Burger" proporcionada por el usuario
const CHEESE_BURGER_URL = 'https://i.imgur.com/wz21tdo.jpeg';

// --- Datos del Menú (ORDENADOS por priorización visual/Best Seller) ---
const BURGERS = [
  // 1. BEST SELLER (con Imagen)
  {
    name: 'Sweet Burger',
    description: 'Carne, queso cheddar, salsa de queso cheddar, cebolla caramelizada, tocino y salsa de la casa.',
    imageUrl: SWEET_BURGER_URL,
    isBestSeller: true, 
    // Aplicamos zoom para que se vea dominante (coincide con el fondo blanco de la foto)
    needsZoomAdjustment: true, 
    customScale: 'scale(1.08)',
  },
  // 2. Hamburguesas con Fotos Reales (Visuales)
  {
    name: 'Cuarto de Libra',
    description: 'Carne, queso cheddar, salsa de queso cheddar, pepinillos, cebolla, ketchup y mostaza.',
    isBestSeller: false, 
    imageUrl: CUARTO_DE_LIBRA_URL, 
    // El zoom está desactivado para evitar que el texto se corte
    needsZoomAdjustment: false, 
  },
  {
    name: 'Melt Burger',
    // Descripción corregida: Cebolla crispy en vez de papas hilo
    description: 'Carne, queso cheddar, salsa de queso cheddar, mermelada de pimentón, cebolla crispy y mayonesa.', 
    imageUrl: MELT_BURGER_URL,
  },
  {
    name: 'Avocado Melt Burger',
    description: 'Carne, salsa de queso cheddar, palta, cebolla morada en cubos y mayonesa.',
    imageUrl: AVOCADO_MELT_URL,
  },
  {
    name: 'BBQ Rings Burger',
    description: 'Carne, queso cheddar, aros de cebolla, tocino y salsa BBQ.',
    imageUrl: BBQ_RINGS_URL,
  },
  {
    name: 'Cheese Burger',
    description: 'Doble Carne, doble queso cheddar, salsa de queso cheddar, tocino y salsa de la casa.',
    imageUrl: CHEESE_BURGER_URL, 
    needsZoomAdjustment: true, 
    customScale: 'scale(1.1)', // Mantenemos el zoom adicional
  },
  // 3. Hamburguesas Clásicas/Restantes (con Placeholder)
  {
    name: 'Fresh Burger',
    description: 'Carne, queso cheddar, salsa de queso cheddar, lechuga, tomate, cebolla y salsa de la casa.',
    imageUrl: IMAGE_PLACEHOLDER_URL('Fresh Burger'),
  },
  {
    name: 'Oklahoma Burger',
    description: 'Carne, queso cheddar, salsa de queso cheddar y cebolla a la plancha.',
    imageUrl: IMAGE_PLACEHOLDER_URL('Oklahoma Burger'),
  },
  {
    name: 'Italian Burger',
    description: 'Carne, queso cheddar, salsa de queso cheddar, tomate, palta y mayonesa.',
    imageUrl: IMAGE_PLACEHOLDER_URL('Italian Burger'),
  },
];

const PRICE = '$6.990';

// Componente para la Tarjeta de Hamburguesa
const BurgerCard = ({ name, description, isBestSeller, imageUrl, needsZoomAdjustment, customScale }) => {
  // Clases base para el borde y el hover, usando el Dorado Metálico
  const baseClasses = 'group relative rounded-xl border-2 border-gray-800 bg-[#111111] transition-all duration-300 overflow-hidden shadow-2xl';
  
  // Clases específicas para el Best Seller
  const bestSellerClasses = isBestSeller
    ? 'border-[#D4AF37] shadow-yellow-700/50'
    : 'hover:border-[#D4AF37] hover:shadow-yellow-700/30';

  // Estilo para el aumento de brillo del 10% en todas las imágenes
  const brightnessStyle = {
    filter: 'brightness(1.1)', 
  };
  
  // Estilo condicional de zoom
  const zoomAdjustmentStyle = needsZoomAdjustment
    ? { transform: customScale || 'scale(1.08)' } 
    : {};
    
  // Sweet Burger tiene fondo blanco, el resto usa gris por defecto.
  const isSweetBurger = name === 'Sweet Burger';

  // Combinar estilos: el brillo es para todas, el ajuste de zoom es condicional.
  const combinedStyle = { ...brightnessStyle, ...zoomAdjustmentStyle };

  return (
    <div className={`${baseClasses} ${bestSellerClasses} flex flex-col`}> 
      
      {/* 1. Área de la Imagen */}
      {/* Fondo blanco para Sweet Burger, gris oscuro para las demás */}
      <div className={`relative w-full aspect-video flex-shrink-0 ${isSweetBurger ? 'bg-white' : 'bg-gray-900'}`}> 
        <img
          src={imageUrl}
          alt={name}
          // El hover sigue aplicando un zoom sutil
          className="w-full h-full object-cover object-center transition-transform duration-500 group-hover:scale-[1.08]" 
          style={combinedStyle} // Aplica brillo y el ajuste de zoom condicional.
          // Fallback en caso de error de carga: si la URL falla, muestra el placeholder simple
          onError={(e) => {
            e.target.onerror = null;
            e.target.src = IMAGE_PLACEHOLDER_URL('Imagen No Disponible');
          }}
        />
        {/* Etiqueta BEST SELLER (si aplica), superpuesta en la imagen */}
        {isBestSeller && (
          <div className="absolute top-4 right-4 px-3 py-1 bg-[#D4AF37] text-[#111111] font-extrabold text-xs tracking-wider rounded-full shadow-lg shadow-yellow-800/50 transform rotate-0 z-10">
            BEST SELLER
          </div>
        )}
      </div>

      {/* 2. Área de Contenido de la Tarjeta */}
      <div className="p-5 flex flex-col flex-grow"> 
        {/* Nombre de la Hamburguesa (Tipografía Gruesa/Urbana) */}
        <div className="flex justify-between items-start mb-2 flex-shrink-0"> 
            {/* Tamaño de texto en 2xl y leading-tight para evitar recorte */}
            <h3 className="text-2xl font-['Anton',_Impact,_sans-serif] text-[#D4AF37] uppercase tracking-wider leading-tight">
                {name}
            </h3>
            {/* Precio Fijo */}
            <p className="text-xl font-bold text-white ml-4 whitespace-nowrap">
                {PRICE}
            </p>
        </div>

        {/* Descripción (Tipografía Limpia) */}
        <p className="text-sm font-['Inter',_Roboto,_sans-serif] text-gray-400 mb-4 flex-grow"> 
          {description}
        </p>

        {/* Botón de Pedido (Estético) */}
        <button className="w-full py-3 mt-2 font-bold uppercase tracking-widest text-[#111111] bg-[#D4AF37] rounded-lg transition-all duration-300 hover:bg-yellow-400 hover:shadow-xl hover:shadow-yellow-700/50 flex-shrink-0"> 
            LO QUIERO
        </button>
      </div>
    </div>
  );
};


// Componente Principal de la Aplicación
const App = () => {
  // Definición de la fuente Anton (o similar impactante) y Inter
  const fontUrl = 'https://fonts.googleapis.com/css2?family=Anton&family=Inter:wght@400;700;900&display=swap';

  return (
    <div className="min-h-screen bg-[#111111] font-sans">
      {/* Carga de fuentes */}
      <link href={fontUrl} rel="stylesheet" />

      {/* Sección del Menú */}
      <main className="max-w-7xl mx-auto pt-12 pb-12 px-4 sm:px-6 lg:px-8">
        
        {/* Título de la Sección (Centrado) */}
        <div className="text-center mb-20 pt-4"> 
          <h2 className="text-4xl sm:text-5xl font-['Anton',_Impact,_sans-serif] text-white uppercase mb-4"> 
            BURGERBOOM
          </h2>
          
          {/* LÍNEA DE IMPACTO: FLAVOUR SMASH JUICY */}
          <p className="text-xl sm:text-2xl font-['Anton',_Impact,_sans-serif] text-white uppercase tracking-wider">
            FLAVOUR SMASH <span className="text-[#D4AF37] ml-1"> • JUICY</span>
          </p>
        </div>

        {/* Grid de Hamburguesas (Responsive) */}
        <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
          {BURGERS.map((burger, index) => (
            <BurgerCard
              key={index}
              name={burger.name}
              description={burger.description}
              isBestSeller={burger.isBestSeller || false}
              imageUrl={burger.imageUrl}
              needsZoomAdjustment={burger.needsZoomAdjustment || false}
              customScale={burger.customScale}
            />
          ))}
        </div>
      </main>

      {/* FOOTER AMPLIADO Y PROFESIONAL */}
      <footer className="py-8 sm:py-12 bg-black border-t-4 border-[#D4AF37]">
        <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          {/* Grid responsive de 3 columnas para la información */}
          <div className="grid grid-cols-1 sm:grid-cols-3 gap-8 text-center sm:text-left">
            
            {/* Columna 1: Marca y Derechos de Autor */}
            <div>
              <h4 className="text-2xl font-['Anton',_Impact,_sans-serif] text-white uppercase tracking-widest mb-2">
                BURGER BOOM
              </h4>
              <p className="text-xs text-gray-600 mt-4">
                © 2025 BURGERBOOM. Todos los derechos reservados.
              </p>
            </div>

            {/* Columna 2: Servicio y Contacto */}
            <div>
              <h4 className="text-sm font-bold text-[#D4AF37] uppercase tracking-widest mb-3">
                Servicio
              </h4>
              <p className="text-white text-base mb-1">
                VISÍTANOS EN NUESTRO LOCAL
              </p>
              <p className="text-white text-base">
                PIDE Y RECOGE
              </p>
            </div>

            {/* Columna 3: Ubicación */}
            <div>
              <h4 className="text-sm font-bold text-[#D4AF37] uppercase tracking-widest mb-3">
                Ubicación
              </h4>
              <p className="text-white text-base">
                ENCUÉNTRANOS EN
              </p>
              <p className="text-white text-lg font-bold">
                CHUQUICAMATA 567
              </p>
            </div>
          </div>
        </div>
      </footer>
    </div>
  );
};

export default App;
