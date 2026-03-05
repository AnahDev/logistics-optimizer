# Proyecto III: Logistics Optimizer (Smart Routing) 🚚

Sistema de gestión logística desarrollado en Neo4j para optimizar rutas de entrega considerando variables dinámicas como tráfico, costo y capacidad de carga, implementando la librería Graph Data Science (GDS).

## 👥 Integrantes del Equipo

1. [Ana Santamaria]
2. [Carlos Garcia]
3. [Mariangel Antoima]

## 📂 Contenido del Repositorio

- `database/`: Contiene el dump de la base de datos para restaurar el escenario exacto.
- `scripts/Codigos_Generacion.csv`: Incluye el script de carga inicial y el diccionario con las 5 consultas complejas (Dijkstra, A\*, APOC, etc.).

## ⚙️ Instrucciones de Despliegue

### Opción 1: Restaurar el Dump (Recomendado)

Para evaluar el proyecto usando el archivo `.dump`, ejecute el siguiente comando en la terminal de Neo4j (asegúrese de que la base de datos esté detenida):

```bash
neo4j-admin database load logisticdb --from-path=./database/logisticdb-2026-03-05T06-24-34.dump
```
