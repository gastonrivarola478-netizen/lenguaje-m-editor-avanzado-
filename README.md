# Lenguaje M y Editor Avanzado: script de limpieza en M

**Alumno:** Gastón Rivarola
**Unidad:** Dominando el Lenguaje M: Transformación Avanzada de Datos (Práctica 2)

## Qué hace el script

Limpia la tabla `ventas_raw` (exportación de un sistema legacy de TechStore) escribiendo todo el código directamente en el Editor Avanzado, en cinco pasos comentados:

1. `Origen`: tabla cargada con *Especificar datos* (no se modifica).
2. `LimpiarEspacios`: `Text.Trim` sobre `nombre_producto`.
3. `EstandarizarCategoria`: `Text.Proper` sobre `categoria`.
4. `EliminarPruebas`: `Table.SelectRows` para excluir la categoría `"Prueba"`.
5. `TiparColumnas`: `Table.TransformColumnTypes` con cultura `"en-US"`.

Resultado: 5 filas, sin espacios sobrantes, categorías con un único formato y tipos de datos correctos. El código completo está en [`script_limpieza.md`](script_limpieza.md).

**Nota sobre el tipado:** con la configuración regional de Argentina (punto como separador de miles), el precio `1200.00` se interpretaba como 120000. Por eso el Paso 5 usa el tercer argumento de `Table.TransformColumnTypes`, la cultura `"en-US"`, para leer el punto como decimal.

## Estructura del repositorio

```
lenguaje-m-editor-avanzado/
├── script_limpieza.md        # código M completo y comentado
├── README.md                 # este archivo: ejecución, evidencia y respuestas
└── evidencia_resultado.png   # captura del resultado en Power BI Desktop
```

## Cómo ejecutarlo

1. En Power BI Desktop: **Inicio → Especificar datos**. Pegar la tabla de ventas (`id_venta`, `nombre_producto`, `categoria`, `precio`, `fecha_venta`), usar la primera fila como encabezados y nombrar la consulta `ventas_raw`. Hacer clic en **Transformar datos**.
2. Si Power BI agregó un paso automático **Tipo cambiado**, eliminarlo: con la configuración regional de Argentina convierte `1200.00` en 120000.
3. Abrir **Vista → Editor avanzado**, borrar el contenido y pegar el código de [`script_limpieza.md`](script_limpieza.md) (la línea `Origen` debe ser la que genera Power BI para la tabla cargada).
4. Presionar **Listo** y verificar que aparezca el mensaje *"No se han detectado errores de sintaxis"*.

## Resultado esperado y evidencia

| Criterio de aceptación | Cómo se verifica |
|---|---|
| El script se ejecuta sin errores | El Editor Avanzado no marca errores y la consulta carga |
| 5 filas tras eliminar los registros de prueba | La barra de estado muestra 5 filas (se eliminaron los ids 3 y 6) |
| Sin espacios en `nombre_producto` | Ej.: `Laptop Pro 15`, `Teclado Mecánico` |
| `categoria` estandarizada | Solo `Computación`, `Accesorios` y `Audio` |
| Tipos correctos | `id_venta` entero, `precio` decimal (1200, no 120000), `fecha_venta` fecha, el resto texto |
| Todos los pasos comentados con `//` | Ver [`script_limpieza.md`](script_limpieza.md) |

![Resultado de la consulta en Power BI](evidencia_resultado.png)

## Respuestas

### 1. Si hubiera usado `Text.Upper` en lugar de `Text.Proper`, ¿qué cambiaría en el filtro? ¿Por qué?

Tendría que cambiar el texto de comparación de `"Prueba"` a `"PRUEBA"`. M distingue mayúsculas de minúsculas (Case Sensitive), así que `"PRUEBA"` y `"Prueba"` son valores distintos. Con `Text.Upper`, todas las categorías quedarían en mayúsculas; si el filtro siguiera diciendo `each [categoria] <> "Prueba"`, nunca coincidiría con ninguna fila, no eliminaría nada y la tabla seguiría con 7 filas en lugar de 5. El filtro siempre tiene que escribirse con el mismo formato que dejó el paso de estandarización.

### 2. Si mañana llega una categoría `"prueba "` (con un espacio al final), ¿mi script la elimina?

No. `Text.Proper("prueba ")` devuelve `"Prueba "` y conserva el espacio final, porque en el Paso 2 solo se limpió `nombre_producto`, no `categoria`. Entonces `"Prueba "` es distinto de `"Prueba"` y el filtro del Paso 4 no la excluye: el registro de prueba pasaría a producción.

Para resolverlo agregaría `Text.Trim` sobre `categoria`. Lo pondría **antes** del Paso 3 (por ejemplo, ampliando el Paso 2 para limpiar las dos columnas: `{{"nombre_producto", Text.Trim, type text}, {"categoria", Text.Trim, type text}}`), así cuando llegan `Text.Proper` y el filtro, el valor ya está sin espacios.

### 3. ¿Diferencia entre `Text.Trim` y `Text.Clean`?

- `Text.Trim` elimina los espacios en blanco **al inicio y al final** del texto. No toca lo que está en el medio.
- `Text.Clean` elimina los **caracteres de control no imprimibles** (saltos de línea, tabuladores, otros caracteres invisibles) en **cualquier posición** del texto. No elimina los espacios comunes.

Son complementarios: en exportaciones de sistemas legacy suelen venir los dos problemas, espacios sobrantes en los bordes y caracteres invisibles, y se usan en conjunto.

### 4. ¿Por qué filtré los registros "PRUEBA" después de estandarizar y no antes?

Porque M es Case Sensitive. La condición `<> "PRUEBA"` solo detecta ese formato exacto: no detectaría `"prueba"` ni `"Prueba"`, que podrían llegar desde otro sistema o con otra carga. Al estandarizar primero con `Text.Proper`, todas las variantes se unifican en `"Prueba"` y alcanza con **una sola condición** en el filtro. Si se filtra antes, habría que contemplar cada variante posible o se corre el riesgo de dejar pasar registros de prueba.
