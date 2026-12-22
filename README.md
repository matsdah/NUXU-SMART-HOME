# NUXU

Una aplicación web para manejar una casa inteligente desde un solo lugar: controlás diez tipos de dispositivos, los organizás por casa y ambiente, y los automatizás con rutinas.

![Página de inicio de NUXU](docs/landing.png)

Hecha con Vue 3 y TypeScript para la materia **Interacción Hombre-Computadora** del [ITBA](https://www.itba.edu.ar/). También hay una [versión nativa para Android](https://github.com/matsdah/SMART-HOME-ANDROID).

## Funciones

- **Dispositivos:** luces, aires acondicionados, persianas, alarmas, parlantes, hornos, heladeras, puertas, canillas y aspiradoras, cada uno con su propio panel de control.
- **Casas y ambientes:** varias casas con sus ambientes, que se reordenan arrastrándolos.
- **Rutinas:** combinan acciones de varios dispositivos y se ejecutan a mano o en un horario. Los horarios funcionan mientras la página de rutinas está abierta.
- **Historial:** registro de eventos con filtros.
- **Cambios en vivo:** los dispositivos se actualizan por Socket.IO, si se configura la URL del servidor.
- **Cuentas:** registro, inicio de sesión, verificación por email y recuperación de contraseña.
- **Configuración:** preferencias del usuario y de la casa.
- **Diseño adaptable:** funciona en computadoras y celulares.

## Tecnologías

| Área | Tecnología |
| --- | --- |
| Framework | Vue 3 (Composition API) |
| Lenguaje | TypeScript |
| Compilación | Vite |
| Estado | Pinia |
| Rutas | Vue Router |
| Tiempo real | Socket.IO |
| Emails | EmailJS |
| Validación de estilos y HTML | Stylelint, html-validate |

## Requisitos

- Node.js `^20.19.0` o `>=22.12.0`
- npm

## Empezar

1. **Cloná el repositorio**

   ```bash
   git clone https://github.com/matsdah/NUXU-SMART-HOME.git
   cd NUXU-SMART-HOME/frontend
   ```

2. **Instalá las dependencias**

   ```bash
   npm install
   ```

3. **Configurá las variables de entorno**

   ```bash
   cp .env.example .env
   ```

   | Variable | Obligatoria | Para qué sirve |
   | --- | --- | --- |
   | `VITE_API_BASE_URL` | Sí | URL base de la API de la materia |
   | `VITE_API_KEY` | Sí | Tu clave de la API |
   | `VITE_WS_URL` | No | Servidor de Socket.IO; sin ella no hay cambios en vivo |
   | `VITE_EMAILJS_*` | Para los emails | Verificación de cuenta y recuperación de contraseña |

4. **Iniciá el servidor de desarrollo**

   ```bash
   npm run dev
   ```

## Comandos

| Comando | Qué hace |
| --- | --- |
| `npm run dev` | Inicia el servidor de desarrollo |
| `npm run build` | Verifica los tipos y compila para producción |
| `npm run preview` | Muestra la versión compilada |
| `npm run type-check` | Verifica los tipos de TypeScript |
| `npm run validate:html` | Valida el HTML de los componentes de Vue |
| `npm run validate:css` | Revisa el CSS con Stylelint |

## Estructura del proyecto

```text
frontend/src/
├── app/                  # Configuración general (rutas y estado)
├── modules/
│   ├── auth/             # Ingreso, registro, recuperación y verificación
│   ├── devices/          # Tarjetas y controles de dispositivos
│   ├── homes/            # Administración de casas
│   ├── logs/             # Historial de actividad
│   ├── rooms/            # Ambientes
│   ├── routines/         # Creación y horarios de rutinas
│   └── settings/         # Configuración del usuario y de la casa
├── services/             # Cliente de la API, WebSocket y emails
└── shared/               # Componentes, composables y estilos reutilizables
```

## Autores

Mateo Andrioli, Santino Giambelluca, Carolina Goldbaum y Santiago Fraga. ITBA, 2026.

## Licencia

[MIT](LICENSE.md)
