---
title: Data Model Rules de XSIAM — ejemplo práctico
aliases: [XDM Rule, MODEL XSIAM, Regla de normalización XDM]
tags: [xsiam, xdm, normalizacion, data-model-rules, fundamentos]
estado: ejemplo-educativo
actualizado: 2026-12-02
---

# Data Model Rules: ¿cómo se ve una regla XDM?

> Una **Data Model Rule** indica cómo se interpretan los campos de un **dataset de origen** mediante el esquema común **XDM**. No es una regla de detección de amenazas.

## 1. Ejemplo sencillo: un firewall con campos propios

El equipo recibe un log sintético del firewall:

```json
{
  "src_ip": "192.0.2.10",
  "dst_ip": "198.51.100.8",
  "action": "allow"
}
```

La fuente proporciona `src_ip`, pero XDM necesita que el origen se represente mediante su campo normalizado.

### Regla mínima

```sql
[MODEL: dataset=firewall_laboratorio]
alter xdm.source.ipv4 = src_ip;
```

**Ejemplo educativo, no probado en un tenant.** `firewall_laboratorio` es un dataset ficticio y `src_ip` un campo de ejemplo. `xdm.source.ipv4` y la estructura `[MODEL: dataset=...]` están documentados por Palo Alto. Solo funcionará si el dataset y el campo de origen existen, el valor es compatible con el esquema y la regla puede aplicarse en vuestro entorno.

**Lectura línea por línea:**

- `[MODEL: dataset=firewall_laboratorio]`: define a qué dataset se aplica el mapeo. Una sección `MODEL` es obligatoria por dataset que se quiera modelar.
- `alter`: asigna un valor a un campo durante el modelado.
- `xdm.source.ipv4`: campo común XDM que representa una dirección IPv4 de origen.
- `src_ip`: campo de origen que contiene la dirección.
- `;`: final de la sección.

Esta regla **no crea un registro nuevo** ni demuestra que hubo comunicación exitosa. Solo indica cómo presentar el valor en el modelo normalizado cuando corresponda.

## 2. Un nivel más técnico: reutilizar lógica con RULE y CALL

La documentación de Palo Alto distingue la sección obligatoria `MODEL` y una sección opcional `RULE` que permite reutilizar transformaciones:

```sql
[RULE: mapear_ip_origen]
alter xdm.source.ipv4 = src_ip;

[MODEL: dataset=firewall_laboratorio]
call mapear_ip_origen;
```

**Ejemplo educativo:** `mapear_ip_origen` es el nombre de una rutina de modelado, **no una regla de detección**. `call` ejecuta la transformación definida en la sección `RULE`; para aplicar esta misma lógica a otro origen, deben existir los campos y condiciones compatibles. La estructura `RULE` + `MODEL` + `call` está descrita en la documentación oficial.

## 3. Qué ocurre por debajo

1. Un producto genera un log con sus campos nativos.
2. La integración y, cuando corresponda, las **Parsing Rules** permiten recibirlo y extraerlo en un dataset.
3. La **Data Model Rule** define cómo convertir o asignar ciertos atributos al esquema `xdm.*`.
4. Las consultas y las funciones de análisis que utilizan XDM pueden trabajar con nombres y tipos más homogéneos.

El *parsing* y el *modelado* son etapas conceptualmente distintas: **extraer `src_ip` no garantiza que esté mapeado correctamente a `xdm.source.ipv4`**. Los campos del sistema `_time`, `_insert_time`, `_vendor` y `_product` se mapean automáticamente desde sus campos homónimos, según la documentación oficial.

## 4. ¿Qué ocurre si un campo no aparece en XDM?

| Comprobación | Qué queremos saber |
|---|---|
| Raw log | ¿La fuente envió realmente la IP? |
| Parsing / dataset | ¿`src_ip` existe como campo consultable? |
| Data Model Rule | ¿El mapeo corresponde al dataset y campo correctos? |
| Esquema y tipos | ¿El destino `xdm.*` es válido y del tipo esperado? |
| Consulta | ¿Consultamos el modelo y periodo correctos? |

Que XDM no muestre un valor **no prueba** que el evento original careciera de él.

## 5. Comparación con Google SecOps y Sentinel/Azure

| Cortex XSIAM | Google SecOps (Chronicle) | Microsoft Sentinel |
|---|---|---|
| Data Model Rule que mapea a XDM | Parser y mapeo de campos al UDM | Parser/función ASIM, o normalización de ingesta cuando corresponda |
| Campos `xdm.*` | Campos estructurados del UDM | Campos normalizados de ASIM |
| `[MODEL: dataset=...]` | Configuración de parser, no hay sintaxis idéntica | Funciones/tablas KQL, no hay sintaxis idéntica |

La equivalencia es **de finalidad**, no de lenguaje ni momento de ejecución. El objetivo común es reducir la dependencia de los nombres específicos de cada fabricante.

## 6. Ejercicio para el equipo

Una regla XDM mapea `src_ip` a `xdm.source.ipv4`, pero los eventos solo contienen `client_ip`.

**Pregunta:** ¿por qué el modelo podría mostrar el campo vacío? ¿Qué dos capas revisarías antes de modificar el mapeo?

**Respuesta:** el nombre de origen no coincide; revisar primero el log original y la extracción de campos en el dataset, y después corregir el mapeo solo si se confirma el campo real.

## Fuentes oficiales

- [MODEL — sintaxis oficial de Cortex XSIAM](https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/data-management/data-model-rules/data-model-rules-file-structure-and-syntax/model.md)
- [Estructura y sintaxis de Data Model Rules](https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/data-management/data-model-rules/data-model-rules-file-structure-and-syntax.md)
- [Data Model Rules — documentación de Palo Alto](https://docs-cortex.paloaltonetworks.com/r/Cortex-XSIAM/Cortex-XSIAM-3.x-Documentation/What-are-Data-Model-Rules)

**Relacionado:** [Datasets, presets y XDM](02-Datasets-Presets-y-XDM.md).
