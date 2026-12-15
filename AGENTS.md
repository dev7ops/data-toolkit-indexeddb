# Instrucciones de desarrollo

## Política transversal de utilidades

Aplicar estos pasos antes de implementar una operación auxiliar en cualquier biblioteca Data Toolkit, incluidas las nuevas.

1. Buscar una implementación compatible en la API pública de `data-toolkit-util`. Comparar entradas, salidas, errores, efectos, mutabilidad, rendimiento y entornos soportados.
2. Reutilizarla si aporta valor y respeta el contrato de esta biblioteca. Fijar y verificar la revisión cuando se incorpore una dependencia.
3. Evaluar la centralización en Util de operaciones genéricas con reutilización demostrada. Util debe seguir siendo independiente de otros paquetes.
4. Mantener local la lógica especializada o cuya extracción no esté justificada. Respetar las restricciones particulares de ejecución y distribución.
5. Evitar duplicaciones sin justificación técnica. Documentar las diferencias y comprobar equivalencia y regresiones antes de retirar la implementación anterior con aprobación de QA.
