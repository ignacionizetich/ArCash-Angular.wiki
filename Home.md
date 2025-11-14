
 DOCUMENTACIÓN ARQUITECTURA ARCASH


1. Descripción General del Proyecto
ArCash es una innovadora aplicación de billetera virtual diseñada para revolucionar la gestión de finanzas personales, ofreciendo a los usuarios una herramienta potente, eficiente y segura. Su desarrollo se ha centrado en la modernidad, la escalabilidad y la robustez tecnológica, utilizando un stack de tecnologías de vanguardia:
 Stack Tecnológico
Backend: Java 21 + Spring Boot 3.4.5 (Puerto 8080)
Frontend: Angular 20 + TypeScript (Puerto 4200)
Base de Datos: MySQL con JPA/Hibernate
Autenticación: JWT (JSON Web Tokens)
Documentación API: Swagger/OpenAPI
Servicios Externos: DolarAPI, Resend Email
 Objetivos Principales
El objetivo principal de ArCash es proporcionar una solución para todas las necesidades de gestión financiera diaria:
 Gestión de Transacciones: Transferencias rápidas y seguras
 Control de Saldo: Seguimiento en tiempo real
 Cálculo de Impuestos: Información precisa sobre costos en USD
 Administración de Contactos: Favoritos para transferencias
 Panel Administrativo: Gestión completa de usuarios
 Seguridad Avanzada: Autenticación JWT y validación por email

2. Arquitectura del Sistema
 Estructura de Directorios
ArCash-Angularr/
├──  frontend/                    # Aplicación Angular 20
│   ├── src/app/
│   │   ├──  components/          # Componentes reutilizables (footer, etc.)
│   │   ├──  pages/               # Páginas principales (home, login, dashboard, admin)
│   │   ├──  services/            # Servicios Angular (HTTP, autenticación, etc.)
│   │   ├──  models/              # Interfaces TypeScript (User, Transaction, etc.)
│   │   ├──  guards/              # Protección de rutas (auth, admin, guest)
│   │   ├──  core/interceptors/   # Interceptores HTTP (JWT)
│   │   ├── app.routes.ts           # Configuración de rutas
│   │   └── app.config.ts           # Configuración principal
│   └── ...
├──  backend/                     # Aplicación Spring Boot
│   ├── src/main/java/com/EDJ/ArCash/
│   │   ├──  Controller/          # REST Controllers (API + Web)
│   │   ├──  Service/             # Servicios de negocio
│   │   ├──  Repository/          # Repositorios JPA
│   │   ├──  Models/              # Entidades JPA
│   │   ├──  Security/            # Configuración JWT y seguridad
│   │   ├──  Config/              # Configuraciones (CORS, OpenAPI)
│   │   └──  DTO/                 # Data Transfer Objects
│   └── src/main/resources/
│       ├── application.properties  # Configuración aplicación
│       ├── static/                 # Recursos estáticos (CSS, JS, imágenes)
│       └── templates/              # Plantillas Thymeleaf
└──  arquitectura/                # Documentación técnica


3. Arquitectura Detallada
 Frontend (Angular 20 + TypeScript)
3.1 Componentes (Pages)
// Páginas principales de la aplicación
├── Home           // Página de inicio
├── Login          // Autenticación de usuarios
├── Register       // Registro de nuevos usuarios
├── Forgot         // Recuperación de contraseña
├── Dashboard      // Panel principal del usuario
└── Admin          // Panel administrativo
 

3.2 Servicios
// Servicios que manejan la lógica de negocio
├── AuthService          // Autenticación y manejo de tokens
├── AdminService         // Operaciones administrativas
├── TransactionService   // Gestión de transacciones
├── DataService          // Comunicación con APIs
├── ThemeService         // Gestión de temas (claro/oscuro)
├── CacheService         // Gestión de caché local
├── DeviceService        // Información del dispositivo
├── FavoriteService      // Gestión de contactos favoritos
├── ModalService         // Gestión de modales
└── UtilService          // Utilidades generales

3.3 Modelos (Interfaces)
// Estructuras de datos TypeScript
├── User Interface       // Datos del usuario
├── Transaction         // Información de transacciones
├── Admin Interface     // Datos administrativos
├── Common Interface    // Interfaces comunes
├── QR Data            // Datos para códigos QR
├── Transfer Interface  // Información de transferencias
└── Favorite Contact   // Contactos favoritos

3.4 Guards (Protección de Rutas)
├── AuthGuard          // Protege rutas autenticadas
├── AdminGuard         // Protege rutas de administrador
├── GuestGuard         // Protege rutas de invitados
└── HomeGuard          // Lógica de redirección de inicio

3.5 Interceptores
└── JWT Interceptor    // Agrega automáticamente tokens JWT a las peticiones

 Backend (Spring Boot 3.4.5 + Java 21)
3.6 Controllers (Endpoints REST)
// Controladores API REST
├── AuthController          // /api/auth/* - Autenticación
├── UserController          // /api/user/* - Gestión de usuarios
├── TransactionController   // /api/transactions/* - Transacciones
├── AdminController        // /api/admin/* - Administración
├── AccountController      // /api/accounts/* - Cuentas
├── FavoriteController     // /api/favorite/* - Favoritos
├── TaxController          // /api/impuestos/* - Cálculo de impuestos
└── TokenController        // /validate - Validación de tokens

// Controladores Web (Templates)
├── AdminController        // /adminDashboard - Panel admin
└── RecoverController      // /recover - Recuperación de contraseña

3.7 Services (Lógica de Negocio)
├── AuthService              // Autenticación y tokens JWT
├── UserService              // Gestión de usuarios
├── TransactionService       // Operaciones financieras
├── AccountService           // Gestión de cuentas
├── AdminService             // Operaciones administrativas
├── EmailService             // Envío de emails
├── TaxService               // Cálculo de impuestos
├── FavoriteContactService   // Gestión de favoritos
├── CotizationUsdService     // Cotización USD
├── CredentialsService       // Gestión de credenciales
├── ValidationTokenService   // Validación por email
├── RecoveryTokenService     // Recuperación de contraseña
├── RefreshTokenCleanupService // Limpieza de tokens
└── TokenCleanupService      // Limpieza general de tokens

3.8 Models (Entidades JPA)
├── User                // Usuario del sistema
├── Account             // Cuenta de usuario
├── Transaction         // Transacción financiera
├── Credentials         // Credenciales de usuario
├── FavoriteContact     // Contacto favorito
├── ValidationToken     // Token de validación email
├── RecoveryToken       // Token de recuperación
├── RefreshToken        // Token de renovación JWT
└── Permissions (Enum)  // Permisos del sistema

3.9 Repositories (Acceso a Datos)
├── UserRepository              // CRUD usuarios
├── AccountRepository           // CRUD cuentas
├── TransactionRepository       // CRUD transacciones
├── CredentialsRepository       // CRUD credenciales
├── FavoriteContactRepository   // CRUD favoritos
├── ValidationTokenRepository   // CRUD tokens validación
├── RecoveryTokenRepository     // CRUD tokens recuperación
└── RefreshTokenRepository      // CRUD tokens refresh

3.10 Security (Seguridad)
├── JwtUtils                   // Utilidades JWT
├── JwtAuthenticationFilter    // Filtro de autenticación
├── SecurityConfig             // Configuración de seguridad
└── UserDetailServiceImp       // Implementación UserDetails

3.11 Configuration
├── OpenApiConfig             // Configuración Swagger
├── CorsConfig                // Configuración CORS
└── WebConfig                 // Configuración Web


4. Flujo de Datos y Comunicación
 Flujo Principal de Autenticación



 Flujo de Transacciones

5. Rutas y Navegación
 Rutas Frontend (Angular)
├── "/" (Home)           → Página principal [homeGuard]
├── "/register"          → Registro de usuario [guestGuard]
├── "/login"             → Inicio de sesión [guestGuard]
├── "/forgot"            → Recuperar contraseña
├── "/dashboard"         → Panel del usuario [authGuard]
└── "/admin"             → Panel administrativo [authGuard + adminGuard]

 Endpoints Backend (Spring Boot)
// Autenticación
├── POST /api/auth/login          → Iniciar sesión
├── POST /api/auth/logout         → Cerrar sesión
├── POST /api/auth/refresh        → Renovar token
└── GET  /api/auth/username       → Obtener username

// Usuarios
├── POST /api/user/register       → Registrar usuario
├── GET  /api/user/profile        → Obtener perfil
└── PUT  /api/user/profile        → Actualizar perfil

// Transacciones
├── POST /api/transactions        → Crear transacción
├── GET  /api/transactions        → Listar transacciones
└── GET  /api/transactions/{id}   → Obtener transacción

// Administración
├── GET  /api/admin/users         → Listar usuarios
├── PUT  /api/admin/users/{id}/disable → Deshabilitar usuario
├── PUT  /api/admin/users/{id}/enable  → Habilitar usuario
└── POST /api/admin/users/create-admin → Crear administrador

// Cuentas
├── GET  /api/accounts           → Obtener cuenta del usuario
├── GET  /api/accounts/alias     → Obtener alias
└── PUT  /api/accounts/alias     → Actualizar alias

// Favoritos
├── GET  /api/favorite          → Listar favoritos
├── POST /api/favorite          → Agregar favorito
└── DELETE /api/favorite/{id}   → Eliminar favorito

// Impuestos
├── GET  /api/impuestos/usd     → Calcular impuestos USD
└── GET  /api/impuestos/pesos   → Calcular impuestos ARS

// Validación
└── GET  /validate?token=       → Validar email


6. Características Técnicas Avanzadas
 Seguridad
 JWT Authentication: Tokens seguros con expiración
 Password Encryption: BCrypt para contraseñas
 Email Validation: Tokens de verificación por email
 CORS Configuration: Configuración segura entre dominios
 Role-based Access: Control de acceso por roles (USER/ADMIN)
 Funcionalidades Principales
 Gestión de Usuarios: Registro, login, validación, recuperación
 Transacciones: Transferencias, consultas, historial
 Administración: Panel completo para administradores
 Cálculo de Impuestos: Integración con cotizaciones en tiempo real
 Contactos Favoritos: Gestión de destinatarios frecuentes
 Códigos QR: Generación y escaneo para transferencias
 Temas: Modo claro y oscuro
 Responsive Design: Adaptable a todos los dispositivos
Performance y Escalabilidad
 Connection Pooling: Gestión eficiente de conexiones DB
 Lazy Loading: Carga bajo demanda en Angular
 Caching: Sistema de caché en frontend
Async Operations: Operaciones asíncronas con RxJS
 Token Cleanup: Limpieza automática de tokens expirados

7. Integración con Servicios Externos
 APIs Externas
├── DolarAPI           → Cotización del dólar oficial
├── Resend API         → Servicio de envío de emails
└── MySQL Database     → Base de datos principal

 Configuración de Email
spring.mail.password=${RESEND_API_KEY}

 Integración de Cotizaciones
@Service
public class CotizationUsdService {
    // Integración con DolarAPI para obtener cotización USD/ARS
}


8. Métricas del Proyecto
 Estadísticas de Código
Total de líneas funcionales: 26,632 líneas
Backend (Java): 4,778 líneas + 3,086 HTML + 2,522 XML
Frontend (TypeScript): 4,254 líneas + 10,358 JSON config
JavaScript personalizado: 1,594 líneas
Archivos de configuración: 40 líneas properties
 Estructura de Componentes
164 archivos Java (Controllers, Services, Models, etc.)
98 archivos TypeScript (Components, Services, Guards, etc.)
7 páginas principales en Angular
12+ servicios especializados por funcionalidad
4 guards de protección de rutas
8+ modelos de datos principales
 Distribución del Código
Frontend: ~14,612 líneas (55%)
Backend: ~12,020 líneas (45%)

9. Patrones de Diseño Implementados
 Arquitecturales
 MVC (Model-View-Controller): Separación clara de responsabilidades
 Repository Pattern: Abstracción del acceso a datos
 Service Layer: Lógica de negocio centralizada
 Dependency Injection: IoC con Spring Framework


 Frontend
 Component-Based Architecture: Componentes reutilizables
 Reactive Programming: RxJS para manejo asíncrono
 Guard Pattern: Protección de rutas
 Interceptor Pattern: Manejo global de HTTP

 Seguridad
 Token-Based Authentication: JWT implementation
 Role-Based Access Control: Permisos por roles
 Filter Chain: Filtros de seguridad



10. Configuración de Desarrollo
 Tecnologías y Versiones
{
  "frontend": {
    "angular": "^20.3.0",
    "typescript": "~5.9.2",
    "rxjs": "~7.8.0",
    "node": ">=18.0.0"
  },
  "backend": {
    "java": "21",
    "spring-boot": "3.4.5",
    "maven": "3.6+",
    "mysql": "8.0+"
  }
}

 Variables de Entorno
# Backend Configuration
PORT=8080
DB_URL=jdbc:mysql://localhost:3306/arcash
DB_USERNAME=root
DB_PASS=password
SIGNED_JWT=your_jwt_secret
RESEND_API_KEY=your_resend_key

 Comandos de Ejecución
# Frontend (Puerto 4200)
cd frontend
npm install
npm start

# Backend (Puerto 8080)
cd backend
./mvnw spring-boot:run


11. Conclusión
ArCash representa un proyecto full-stack robusto y bien estructurado que implementa las mejores prácticas de desarrollo moderno. La arquitectura claramente separada entre frontend y backend, junto con el uso de tecnologías de vanguardia como Angular 20 y Spring Boot 3.4.5, garantiza:
 Escalabilidad: Fácil crecimiento y mantenimiento
 Seguridad: Implementación robusta de autenticación y autorización
 Performance: Optimización en ambos extremos de la aplicación
 Mantenibilidad: Código limpio y bien documentado
Usabilidad: Interfaz moderna y responsiva
Con 26,632 líneas de código funcional distribuidas inteligentemente entre frontend y backend, ArCash demuestra ser una aplicación de nivel empresarial lista para producción y escalamiento futuro.



