# GEOFIT — Alimentación saludable cerca de la USM San Joaquín

Aplicación web hecha con **Django** que ayuda a estudiantes a encontrar comida **económica, nutritiva y compatible con su dieta o alergias** cerca del campus San Joaquín (UTFSM).

Proyecto de la asignatura **IWG400 – Proyecto Inicial**, Equipo 4 **Pentabyte**.
Integrantes: Cristóbal González, Laura Guajardo, Leslie Guerra, Sebastián Guzmán y Vicente Henríquez.

## Qué hace

* **Buscar**: filtra locales por presupuesto, tipo de alimentación (vegano, vegetariano, sin gluten), alérgenos a excluir (maní, lactosa, gluten, marisco) y momento del día. Se puede ordenar por precio o por cercanía al campus, y cada resultado muestra distancia, calorías, proteínas y un botón "Cómo llegar".
* **Menú del día**: arma desayuno + almuerzo + cena que no superen el presupuesto y se acerquen lo más posible a la meta de calorías. El botón "Otra combinación" muestra alternativas distintas.
* **Modo oscuro** (se recuerda entre visitas) y diseño adaptable a celular.

## Cómo ejecutarlo

Requisitos: Python 3.10 o superior y Django (`pip install django`). Para ver el mapa se necesita internet (Leaflet y OpenStreetMap se cargan desde la web).

```bash
cd mi_proyecto          # la carpeta que contiene manage.py
python manage.py runserver
```

Abrir <http://127.0.0.1:8000>.

> Si PowerShell/VS Code dice que no encuentra `manage.py`, es porque falta el `cd mi_proyecto`.

## Estructura

```
mi_proyecto/
├── manage.py
└── mi_proyecto/
    ├── views.py          # lógica: filtros, distancia, menú diario
    ├── urls.py           # rutas: /, /api/buscar/, /api/menu-diario/
    ├── locales.csv       # local, categoria, direccion, lat, lon
    ├── menus.csv         # platos de cada local (ver abajo)
    ├── buscar_locales.py # script opcional: baja locales desde OpenStreetMap (Overpass)
    └── templates/index.html   # interfaz (HTML + CSS + JS, sin frameworks)
```

## Datos: cómo agregar un local o un plato

Los datos viven en dos CSV; **no hay que tocar el código**.

1. Agregar el local en `locales.csv` (`local,categoria,direccion,lat,lon`). Un local sin platos en `menus.csv` no aparece en la app.
2. Agregar sus platos en `menus.csv`. El nombre en la columna `local` debe ser igual al de `locales.csv`.

Columnas de `menus.csv`: `local, plato, precio, tipo, kcal, prot, momento, compartir, alergenos`

| Columna | Valores |
|---|---|
| `tipo` | `vegano`, `vegetariano`, `sin_gluten` o vacío (un plato vegano también cuenta como vegetariano) |
| `momento` | `desayuno`, `almuerzo`, `cena`, separados por `\|` |
| `compartir` | `si` si es para varias personas (no entra al menú del día) |
| `alergenos` | `gluten`, `lactosa`, `marisco`, `mani` separados por coma. **Vacío = no declarado** (al excluir un alérgeno, ese plato se descarta por seguridad). `ninguno` = declarado sin alérgenos |

Las calorías y proteínas son **estimaciones referenciales** por porción, no mediciones oficiales.

## Pruebas manuales (resultados con los datos actuales)

| # | Prueba | Resultado esperado |
|---|---|---|
| 1 | Presupuesto $3.500 + Vegetariano | 8 locales: Achoclonados $1.490, Doggis, Restaurant Hong Ta, Xin Chun, McDonald's, Starbucks, Subway, Pedro, Juan y Diego |
| 2 | $4.000 + Vegano + excluir Gluten | Restaurant Hong Ta, Xin Chun y McDonald's |
| 3 | Menú del día: $10.000 y 2.000 kcal | Desayuno Mariano's $4.500 · Almuerzo Doggis $2.500 · Cena Mariano's $2.900 → **$9.900 y 1.950 kcal** |
| 4 | Menú del día con $4.000 | Aviso: no alcanza, se necesitan al menos $6.080 |
| 5 | Ordenar por cercanía | Primero Subway (43 m), El Fito Restaurante (50 m), Little Caesars (223 m) |

## Cómo subir los cambios a GitHub (VS Code)

1. `git pull` antes de empezar, para traer lo último del equipo.
2. Cambiar archivos → pestaña **Source Control** → mensaje de commit → **Commit** → **Sync Changes**.
3. Si aparece un conflicto en un archivo `.pyc`, eliminarlo (`git rm -f ruta/archivo.pyc`); con el `.gitignore` incluido no debería volver a pasar.

## Limitaciones conocidas

* Solo aparecen los locales que tienen platos cargados en `menus.csv`.
* Calorías, proteínas y alérgenos son estimados por el equipo; confirmar siempre con el local si hay una alergia real.
* El mapa requiere conexión a internet.
