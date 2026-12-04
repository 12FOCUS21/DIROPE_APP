# Arquitectura recomendada para DIROPE Calc

## Decisión

Mantener **un solo motor de cálculo en Python**, sin Tkinter, JavaScript, red ni persistencia en el núcleo. El escritorio llama al motor directamente; la web lo ejecuta con Pyodide en un Web Worker. Los dos usan los mismos datos de práctica, reglas, pasos e informes. **No añadir un servidor ni reescribir el motor** para mejorar la presentación.

## Separación de responsabilidades

| Capa | Tecnología y responsabilidad |
|---|---|
| Dominio | Python, `dataclasses`, `Decimal` y `Fraction` donde afecta el redondeo de personal. Produce `Resultado` y `Paso`: operación, sustitución, valor, unidad y explicación. Los adaptadores no recalculan las fórmulas. |
| Escritorio actual | Tkinter/ttk. Mantiene el ZIP con Python y Tcl/Tk y el trabajo sin conexión. La biblioteca local sigue usando JSON versionado; no se toca al actualizar la interfaz. |
| Web actual | HTML, CSS y JavaScript nativos. GitHub Pages puede servirlos sin backend; el formulario se habilita antes de Pyodide. MathML presenta fracciones y exponentes sin descargar una biblioteca de fórmulas. |
| Exportación | HTML autocontenido y ReportLab opcional para generar PDF sin internet. El texto, el informe y la interfaz usan el mismo formateador de resultados. |
| Verificación | Framework de Python `unittest`: referencias numéricas independientes, relectura de sustituciones, orden de los pasos, unidades y pruebas de Tk. Playwright comprueba la web y el diseño móvil. |

## Cuándo cambiar de tecnología

- **PySide6 (Qt for Python)** es el candidato para un rediseño de escritorio, si se busca una interfaz con tablas más completas, navegación por teclado y una distribución autocontenida. Antes de migrar, prototipar un solo módulo y comparar arranque, tamaño del instalador, calidad al ampliar la escala, accesibilidad y condiciones de licencia/distribución. El motor, las pruebas y el formato del historial se mantienen.
- **FastAPI** tendría sentido si aparece un requisito de cuentas, sincronización o una API para terceros. Debería envolver ese mismo motor, con un contrato de datos versionado. No conviene hoy: exigiría servidor, conexión para calcular y decisiones sobre protección de datos. **Django** sería razonable solo si se requiere además un portal con administración y autenticación.
- **Streamlit o Dash** son útiles para prototipos y demostraciones, pero su modelo con servidor activo no encaja mejor que GitHub Pages y Tkinter con el requisito actual de cálculo local y funcionamiento sin conexión en el escritorio. Un framework de interfaz web como React o Vue se justifica si crece la complejidad de navegación, no para una calculadora con diez formularios de esquema común.

## Contrato de presentación

1. El procedimiento muestra las operaciones en orden de dependencia; un detalle complementario no reemplaza un cálculo pedido por el enunciado.
2. Cada paso conserva por separado fórmula, sustitución, explicación, valor y unidad. En cálculos de personal se muestran los operandos exactos del techo.
3. Los informes y pantallas comparten los valores, diferencian porcentajes de puntos porcentuales y no convierten automáticamente unidades ni monedas declaradas por el usuario.
