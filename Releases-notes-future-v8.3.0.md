* [ADD] unused-logger: Enable unused-logger check with autofix
  - Se activa el hook para detectar y corregir automáticamente variables _logger no usadas.  ￼
* [ADD] xml-template-prettier-incompatible, xml-id-position-first
  - Añade checks específicos relacionados con XML: incompatibilidades con Prettier
* [ADD] xml-id-position-first: Asegurarse de que el id sea el primer atributo
* [FIX] pre-commit-config-autofix: Fix prettier to autofix xml
  - Corrección en reglas para que Prettier pueda autoreparar archivos XML correctamente.  ￼
* [ADD] xml-field-bool-without-eval, xml-field-number-without-eval
  - Checks que detectan campos booleanos o numéricos en XML sin atributo eval