# 🌟 Proyecto: Aurora Booking System

**Descripción:**  
Aurora Booking System es un sistema elegante de gestión de reservas, diseñado para manejar espacios (salas, citas, canchas, coworking) de manera eficiente y profesional. La aplicación aplica **Clean Architecture** en TypeScript, separando claramente las responsabilidades en capas para facilitar escalabilidad, mantenimiento y testeo.

---

## 🧱 Estructura del proyecto

```

src/

├── index.ts # Punto de entrada / Orquestador

├── models/ # Contratos / definición de datos

│   ├── booking.ts

│   └── room.ts

├── data/ # Acceso a datos / persistencia

│   └── bookingRepository.ts

├── services/ # Lógica de negocio

│   └── bookingService.ts

└── utils/ # Funciones auxiliares

    └── dateUtils.ts

```
---

## 🔁 Flujo de la aplicación

1. **index.ts** → Orquesta la aplicación y llama a los servicios.  
2. **services** → Aplica reglas de negocio, validaciones y cálculos (ej. evitar conflictos de horarios).  
3. **data** → Accede a la base de datos o almacenamiento para leer/escribir reservas.  
4. **models** → Define la forma de los objetos (Booking, Room, etc.)  

---

## 📦 Capas y responsabilidades

| Capa        | Responsabilidad | Ejemplo |
|------------|----------------|---------|
| **Models** | Definir datos y contratos | `interface Booking { id: string; startTime: Date; endTime: Date; }` |
| **Data**   | Acceso a la base de datos o almacenamiento | `getBookings()` y `saveBooking()` |
| **Services** | Lógica de negocio | Validar conflictos de horario, duración máxima, reglas de cancelación |
| **Index**  | Orquestador | Inicializa la app y conecta todas las capas |

---

## ⚙️ Funcionalidades principales

- Crear reservas evitando conflictos de horarios.  
- Limitar duración de reservas por regla de negocio.  
- Escalar fácilmente a multiusuario.  
- Preparado para integrarse con bases de datos reales y APIs externas.  

---

## 💡 Principios aplicados

- **Clean Architecture**: lógica de negocio independiente de la infraestructura.  
- **Separación de responsabilidades**: cada capa tiene un propósito claro.  
- **Escalabilidad y mantenibilidad**: fácil de añadir nuevas reglas o funcionalidades.  
- **Testabilidad**: se pueden testear servicios sin depender de la DB.  

---

## 🔮 Evoluciones posibles

- Multiusuario con permisos y roles.  
- Dashboard con estadísticas y disponibilidad en tiempo real.  
- Algoritmos de optimización de reservas.  
- Notificaciones automáticas y recordatorios.  

---

## 🧩 Resumen final

Aurora Booking System = Sistema de reservas elegante y profesional, desarrollado con Clean Architecture en TypeScript, listo para escalar y mantener reglas de negocio complejas sin perder claridad ni modularidad.