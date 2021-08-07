# Contenidos
* ## [Unidad SIMD](#unidad-simd-1)
* ## [Registros SIMD](#registros-simd-1)
* ## [Instrucciones SIMD](#instrucciones-simd-1)
    * Intrucciones de Transferencia para vectores de elementos en Punto flotante
    * Instrucciones Aritméticas para vectores de elementos en punto flotante
    * Intrucciones de Comparación para vectores de elementos en Punto flotante
    * Intrucciones para Barajar vectores de elementos en punto flotante
    * Intrucciones Lógicas para vectores de elementos en punto flotante
* ## Ejemplo
# Unidad SIMD

En [otra](Punto-Flotante-y-Convenciones-de-llamadas-a-función) guía se hizo una presentación breve de la unidad **SIMD** y del uso de los registros **XMM** para operaciones con números en punto flotante. En esta guía se presentará una extensión del conjunto de instrucciones SSE para operaciones vectoriales con números en punto flotante. [↑](#contenidos)

# Registros SIMD

Como ya se mencionó, hay un conjunto dedicado de registros, referidos como registros **XMM**, empleados para dar soporte a las instrucciones en punto flotante. Estos mismos registros dan soporte a las instrucciones en vectoriales y dependiendo del tipo de dato podrán almacenar una cantidad diferente de elementos. Por ejemplo, el registro **xmm0** por ser de 128 bits puede contener **4 floats**, o **2 doubles**. [↑](#contenidos)

# Instrucciones SIMD

La presentación de las instrucciones para operaciones vectoriales será breve. Solo serán cubiertas las más básicas y serán presentadas en el siguiente orden:

* Instrucciones de transferencia para vectores de elementos en punto flotante.
* Instrucciones aritméticas para vectores de elementos en punto flotante.
* Intrucciones de comparación para vectores de elementos en Punto flotante.
* Intrucciones para chocolatear vectores de elementos en punto flotante.
* Intrucciones lógicas para vectores de elementos en punto flotante.

# Ejemplo