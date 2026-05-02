# 📚 Planificador Inteligente de Biblioteca

Aplicación web para gestionar la reserva de recursos reutilizables en una biblioteca (salas, equipos, personal).  
Desarrollada con **Flask** y **SQLite**, incorpora reglas de co‑requisito y exclusión, búsqueda automática de horarios alternativos y cálculo de disponibilidad mediante prefix sum en SQL.

## ✨ Características principales

- **Gestión de recursos con cantidades** (ej. 2 salas grandes, 3 proyectores).
- **Eventos planificados** con fecha/hora de inicio y fin, y asignación de múltiples recursos.
- **Validación automática** de conflictos horarios y restricciones personalizadas.
- **Co‑requisitos**: un recurso principal requiere otro complementario (ej. proyector → técnico audiovisual).
- **Exclusiones mutuas**: dos recursos no pueden usarse juntos en el mismo evento (ej. proyector y portátil).
- **Sugerencias inteligentes**: cuando un evento no se puede crear, el sistema muestra horarios alternativos y permite precargar el formulario con un solo clic.
- **Agenda por recurso**: consulta las reservas de cualquier recurso en un rango de fechas.
- **Persistencia en SQLite** con índices optimizados.
- **Cálculo de disponibilidad mínima** mediante funciones de ventana (`PARTITION BY`) para evaluar intervalos completos de forma eficiente.

## 🧰 Tecnologías utilizadas

- Python 3.12+
- Flask
- SQLite3
- HTML5 / CSS (diseño responsivo básico)
- Jinja2 templates

## 🏛️ Dominio: Biblioteca

El dominio incluye los siguientes recursos, restricciones y eventos de ejemplo:

### Recursos (con cantidades)

| Recurso | Cantidad | Tipo |
|---------|----------|------|
| Sala de reuniones grande | 2 | instalación |
| Sala de estudio individual | 5 | instalación |
| Proyector multimedia | 3 | equipo |
| Portátil de préstamo | 6 | equipo |
| Bibliotecario de referencia | 3 | personal |
| Técnico de soporte audiovisual | 1 | personal |
| Colección de reserva | 4 | equipo |
| Mesa de trabajo colaborativa | 4 | instalación |

### Restricciones

- **Co‑requisito**: `Proyector multimedia` requiere `Técnico de soporte audiovisual`.
- **Co‑requisito**: `Colección de reserva` requiere `Bibliotecario de referencia`.
- **Exclusión**: `Proyector multimedia` y `Portátil de préstamo` no pueden usarse juntos (incompatibilidad técnica).

### Eventos de ejemplo (se crean automáticamente al iniciar)

- *Club de lectura matutino* (10:00–12:00): Sala grande + Bibliotecario.
- *Taller de investigación* (11:00–13:00): Sala grande + Proyector + Técnico AV.

Ambos eventos se solapan en el uso de la Sala grande, lo que permite mostrar conflictos y sugerencias.

## 🚀 Instalación y ejecución

### Requisitos previos

- Python 3.12 o superior
- pip
- (Opcional) git

### Pasos

1. **Clonar o descargar el repositorio**
   ```bash
   git clone https://github.com/tuusuario/biblioteca-planificador.git
   cd biblioteca-planificador
