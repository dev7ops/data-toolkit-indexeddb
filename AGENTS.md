# Instrucciones de desarrollo

## Política transversal de utilidades

Aplicar estos pasos antes de implementar una operación auxiliar en cualquier biblioteca Data Toolkit, incluidas las nuevas.

1. Buscar una implementación compatible en la API pública de `data-toolkit-util`. Comparar entradas, salidas, errores, efectos, mutabilidad, rendimiento y entornos soportados.
2. Reutilizarla si aporta valor y respeta el contrato de esta biblioteca. Fijar y verificar la revisión cuando se incorpore una dependencia.
3. Evaluar la centralización en Util de operaciones genéricas con reutilización demostrada. Util debe seguir siendo independiente de otros paquetes.
4. Mantener local la lógica especializada o cuya extracción no esté justificada. Respetar las restricciones particulares de ejecución y distribución.
5. Evitar duplicaciones sin justificación técnica. Documentar las diferencias y comprobar equivalencia y regresiones antes de retirar la implementación anterior con aprobación de QA.

## Política transversal de validación

Antes de añadir o cambiar una validación en cualquier biblioteca Data Toolkit, incluidas las nuevas, aplicar estos criterios junto con la política de utilidades.

1. Distinguir los predicados elementales de Util, las reglas y restricciones genéricas de Validator y los contratos, invariantes y políticas del dominio.
2. Consultar las API públicas de `data-toolkit-util` y `data-toolkit-validator` y comparar su semántica con la requerida.
3. Reutilizar la operación compatible cuando aporte valor. Considerar composición e inyección explícita y verificar las revisiones y entornos admitidos.
4. Evaluar la centralización en Validator cuando haya demanda real de una regla genérica reutilizable.
5. Ampliar las capacidades existentes sólo con una necesidad comprobada. Compartir la implementación de las reglas individuales y declarativas.
6. Conservar localmente las validaciones especializadas o cuya extracción no se justifique. Documentar el impacto de las restricciones de independencia y sus alternativas.
7. Evitar duplicaciones sin justificación técnica. No imponer dependencias por similitud superficial ni introducir ciclos. Util no depende de Validator y Validator no depende de los consumidores.
8. Preservar presencia, nulabilidad, tipos, resultados, orden, mensajes, códigos, rutas y efectos observables. Verificar equivalencia y regresiones y obtener aprobación de QA antes de retirar una implementación.
