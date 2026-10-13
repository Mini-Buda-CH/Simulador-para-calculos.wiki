
3) Página: Estructura del proyecto

```markdown
# Estructura del proyecto

```text
/
├── assets/
│   └── logo.png              # Logo opcional del proyecto
├── css/
│   ├── styles.css            # Estilos base de la interfaz
│   └── simulador.css         # Estilos específicos del simulador
├── js/
│   ├── app.js                # Control general del menú y navegación
│   ├── calculos.js          # Lógica principal de cálculos
│   ├── datos.js             # Gestión de datos del simulador
│   ├── formato.js           # Utilidades de formato de valores
│   ├── graficas.js          # Renderizado de gráficos
│   ├── esqueleto.js         # Generación de estructuras reutilizables
│   ├── inicio.js            # Lógica de la pantalla inicial
│   ├── ruta-vertical.js     # Funciones auxiliares de layout o ruta
│   ├── vendor/
│   │   └── chart.umd.min.js # Biblioteca de gráficos
│   └── modulos/
│       ├── valor-emision.js
│       ├── spei.js
│       ├── ruta-operacion.js
│       ├── rendimiento.js
│       ├── credito.js
│       ├── estado-resultados.js
│       ├── balance-general.js
│       ├── datos-bmv.js
│       └── exportar.js
├── index.html               # Pantalla de entrada de datos
├── simulador.html           # Vista principal del simulador
├── LICENSE                  # Licencia del repositorio
└── README.md               # Si se agrega más adelante, puede incluir documentación ampliada