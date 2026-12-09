# Aether Studio

Sitio web de **Aether Studio**, mi estudio de diseño y desarrollo web para personas, emprendedores y pequeñas empresas que necesitan una web profesional a bajo costo.

🔗 **Sitio en vivo:** [aether-studio-seven.vercel.app](https://aether-studio-seven.vercel.app)

## Por qué existe

Quiero que tener una web de calidad no dependa del presupuesto. Además, Aether Studio es mi forma de financiar la universidad y de seguir creciendo como desarrollador: cada proyecto que hago aquí es práctica real con clientes reales.

## Servicios que muestra el sitio

| Servicio | Precio referencial |
|---|---|
| Diseño de portafolio (hasta 3 páginas) | Desde $35 |
| E-commerce estándar (catálogo + pedidos por WhatsApp) | Desde $120 |
| E-commerce avanzado | Desde $400 |

Los servicios se cargan desde [`src/data/products.json`](src/data/products.json), así que agregar uno nuevo no requiere tocar componentes.

## Secciones

Hero, servicios, beneficios, vitrina de productos con vista previa de plantillas, carrusel de tecnologías, testimonios, nosotros y una página de detalle por servicio (`/product/:id`). Las secciones aparecen con animaciones al hacer scroll (hook `useScrollAnimation`).

## Tecnologías

- React 19 + Vite (Rolldown)
- React Router 7
- Íconos de Lucide
- CSS por componente
- Desplegado en Vercel con Speed Insights

## Ejecutar en local

```bash
git clone https://github.com/willzkn/AetherStudio.git
cd AetherStudio
npm install
npm run dev
```

| Comando | Qué hace |
|---|---|
| `npm run dev` | Servidor de desarrollo |
| `npm run build` | Build de producción en `dist/` |
| `npm run preview` | Sirve el build localmente |
| `npm run lint` | ESLint |

## Estructura

```
src/
├── components/   Navbar, Hero, Services, Benefits, ProductShowcase, Testimonials, Footer…
├── pages/        Home, About, ProductDetails
├── data/         products.json (catálogo de servicios)
└── hooks/        useScrollAnimation
public/           Logo e imágenes
```
