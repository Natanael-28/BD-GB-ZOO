# Base de datos del zoológico

Diseño y construcción de una base de datos relacional en PostgreSQL para la
gestión de un zoológico: animales, especies y su clasificación taxonómica,
cuidadores con sus especialidades, hábitats con su clima y ubicación, estados de
conservación y registro de visitantes.

El repositorio cubre el ciclo completo del diseño: modelo entidad-relación,
normalización documentada, definición física de las tablas, carga de datos de
prueba y un conjunto de consultas que ejercita las operaciones del álgebra
relacional.

## Modelo entidad-relación

![Diagrama entidad-relación de la base de datos del zoológico](models/ERD/Diagrama.png)

El diagrama editable está en `models/ERD/diagrama.drawio`.

## Estructura del repositorio

```
BD-GB-ZOO/
├── models/ERD/              Diagrama entidad-relación (PNG y fuente de draw.io)
├── docs/
│   ├── FormasNormales.xlsx  Análisis de normalización hasta 3FN
│   └── diccionario_datos.xlsx
└── Scripts/
    ├── DDL/
    │   ├── create_users.sql     Rol de administración y creación de la base
    │   └── create_tables.sql    Definición de tablas y claves foráneas
    ├── DML/
    │   ├── INSERT/              Carga de datos, numerada por dependencias
    │   ├── SELECT/              Consultas agrupadas por tipo de operación
    │   └── DELETE/delete_safe.sql
    └── Scripts_auto/            Automatización de la carga en Windows
```

## Requisitos

PostgreSQL 14 o superior, con `psql` disponible en la línea de comandos.

## Puesta en marcha

Primero el rol y la base de datos. **Antes de ejecutarlo, reemplace la
contraseña del marcador de posición** en `create_users.sql`:

```bash
psql -U postgres -f Scripts/DDL/create_users.sql
```

Luego la estructura:

```bash
psql -U adminzoo -d zoologico -f Scripts/DDL/create_tables.sql
```

Los datos de prueba se cargan en orden, porque los archivos están numerados
según sus dependencias de clave foránea: las tablas independientes primero y los
animales al final.

```bash
for f in Scripts/DML/INSERT/*.sql; do psql -U adminzoo -d zoologico -f "$f"; done
```

En Windows, los archivos por lotes de `Scripts/Scripts_auto/` hacen lo mismo.

## Consultas incluidas

Los archivos de `Scripts/DML/SELECT/` están organizados por el tipo de operación
que ejercitan, de lo más simple a lo más compuesto:

| Archivo | Qué practica |
|---|---|
| `01_initial_queries.sql` | Proyección, selección y ordenamiento |
| `02_join_queries.sql` | Reunión de tablas por clave foránea |
| `03_agg_function.sql` | Funciones de agregación |
| `04_group_by_queries.sql` | Agrupamiento |
| `05_having_queries.sql` | Filtrado sobre grupos |
| `06_strings_queries.sql` | Operaciones sobre cadenas |
| `07_set_queries.sql` | Operaciones de conjuntos |

`delete_safe.sql` elimina registros respetando el orden inverso de las
dependencias, para no violar la integridad referencial.

## Decisiones de diseño

**La taxonomía se separa en tablas propias.** Especie, familia taxonómica y
estado de conservación no son atributos del animal: varios animales comparten
especie y varias especies comparten familia. Mantenerlos aparte evita la
redundancia que el análisis de formas normales documenta.

**El hábitat referencia clima y ubicación.** Un hábitat tiene un clima y una
ubicación dentro del zoológico, y ambos se repiten entre hábitats, así que
viven en sus propias tablas.

**Los archivos de carga van numerados.** El orden no es cosmético: insertar un
animal antes que su cuidador, su hábitat o su especie viola las claves foráneas.
