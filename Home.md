**1. Objetivo**
Validar que el sistema de préstamos funcione correctamente al registrar solicitudes, calcular el valor de las cuotas, registrar pagos y calcular el saldo pendiente. También se busca comprobar que el sistema valide correctamente los datos ingresados y cumpla las reglas de negocio establecidas.
Las pruebas serán realizadas manualmente desde la terminal, verificando que para cada escenario el sistema muestre una confirmación cuando la operación sea correcta o un mensaje de error cuando los datos no sean válidos.
________________________________________
**2. Tipos de pruebas**
Pruebas funcionales
Permiten verificar que cada funcionalidad del sistema realice correctamente la operación para la cual fue desarrollada.
Se aplican a:

* •	Registrar solicitud de préstamo.
* •	Registrar monto solicitado.
* •	Registrar número de cuotas.
* •	Calcular valor de cuota.
* •	Registrar pagos.
* •	Calcular saldo pendiente.
**Pruebas de validación de datos**

Permiten comprobar que el sistema no acepte datos vacíos, valores no numéricos, valores negativos o valores fuera de los rangos permitidos.
Pruebas de error y escenarios negativos
Permiten comprobar que el sistema controle situaciones incorrectas y muestre mensajes de error claros sin realizar operaciones inválidas.
Pruebas de lógica de negocio
Permiten comprobar que se cumplan las reglas principales del sistema:

* •	El monto debe ser mayor que 0.
* •	El número de cuotas debe estar entre 1 y 60.
* •	Un pago no puede ser superior al saldo pendiente.
* •	Un cliente no puede solicitar un nuevo préstamo si tiene un préstamo en mora.
________________________________________
**3. Casos de prueba**

**CP-01 – Registrar solicitud con datos válidos**

Tipo: Funcional / Exitoso
Entrada:

* •	Cliente existente. 1038798848
* •	Monto: 5.000.000
* •	Cuotas: 24

**Resultado esperado:**

El sistema debe registrar correctamente la solicitud y mostrar un mensaje de confirmación.

**Resultado:  **

<img width="921" height="489" alt="image" src="https://github.com/user-attachments/assets/725df3a5-570f-415c-b2cf-0f337a323818" />

________________________________________
**CP-02 – Registrar solicitud con monto igual a cero**

Tipo: Validación / Fallido

Entrada:
* •	Cliente existente.
* •	Monto: 0
* •	Cuotas: 24

**Resultado esperado:**

El sistema debe rechazar la solicitud y mostrar un mensaje indicando que el monto debe ser mayor que 0.

**Resultado:  **

<img width="921" height="489" alt="image" src="https://github.com/user-attachments/assets/de269de1-dafc-4176-8497-08150289e9f4" />

________________________________________
**CP-03 – Registrar solicitud con monto negativo**

Tipo: Validación / Fallido

Entrada:

* •	Cliente existente.
* •	Monto: -500.000
* •	Cuotas: 24

**Resultado esperado:**

El sistema debe rechazar la solicitud y mostrar un mensaje de error indicando que el monto debe ser mayor que 0.

**Resultado:  **
<img width="921" height="489" alt="image" src="https://github.com/user-attachments/assets/58648185-567a-4a74-a552-0407ed21a411" />

________________________________________
CP-04 – Registrar solicitud sin ingresar monto
Tipo: Validación / Fallido
Entrada:
•	Cliente existente.
•	Monto: vacío.
•	Cuotas: 24
Resultado esperado:
El sistema debe indicar que el monto es obligatorio y no debe registrar la solicitud.
Resultado:  
<img width="921" height="489" alt="image" src="https://github.com/user-attachments/assets/2b1de7c2-cba4-49b0-bfbb-f87718a28e05" />

________________________________________
CP-05 – Registrar solicitud con monto no numérico
Tipo: Validación / Fallido
Entrada:
•	Cliente existente.
•	Monto: "abc"
•	Cuotas: 24
Resultado esperado:
El sistema debe rechazar el valor e indicar que el monto debe ser numérico.
Resultado:  
<img width="921" height="489" alt="image" src="https://github.com/user-attachments/assets/612fe269-8be5-4c9b-afa5-d0aafe1c080f" />

________________________________________
CP-06 – Registrar solicitud con una cuota válida mínima
Tipo: Lógica de negocio / Exitoso
Entrada:
•	Cliente existente.
•	Monto: 1.000.000
•	Cuotas: 1
Resultado esperado:
El sistema debe aceptar la solicitud porque 1 es un número de cuotas permitido.
Resultado:  
<img width="921" height="489" alt="image" src="https://github.com/user-attachments/assets/14e8aa0b-5fc7-4bfa-893c-3ed9df9f8898" />

________________________________________
CP-07 – Registrar solicitud con 60 cuotas
Tipo: Lógica de negocio / Exitoso
Entrada:
•	Cliente existente.
•	Monto: 6.000.000
•	Cuotas: 60
Resultado esperado:
El sistema debe aceptar la solicitud porque 60 es el límite máximo permitido.
Resultado:  
<img width="921" height="489" alt="image" src="https://github.com/user-attachments/assets/00a37d50-7970-4847-afc3-0100357bf40a" />

________________________________________
CP-08 – Registrar solicitud con cero cuotas
Tipo: Validación / Fallido
Entrada:
•	Cliente existente.
•	Monto: 1.000.000
•	Cuotas: 0
Resultado esperado:
El sistema debe rechazar la solicitud porque el número de cuotas debe estar entre 1 y 60.
Resultado:  
<img width="921" height="489" alt="image" src="https://github.com/user-attachments/assets/5e7cd961-a734-4fdf-bb51-a8f1b8af6d85" />

________________________________________
CP-09 – Registrar solicitud con más de 60 cuotas
Tipo: Validación / Fallido
Entrada:
•	Cliente existente.
•	Monto: 1.000.000
•	Cuotas: 61
Resultado esperado:
El sistema debe rechazar la solicitud porque supera el máximo permitido.
Resultado:  
<img width="921" height="489" alt="image" src="https://github.com/user-attachments/assets/b19245dd-1a69-46a3-b887-84de3936a7ca" />

________________________________________
CP-10 – Registrar solicitud con número de cuotas negativo
Tipo: Validación / Fallido
Entrada:
•	Cliente existente.
•	Monto: 1.000.000
•	Cuotas: -5
Resultado esperado:
El sistema debe rechazar la solicitud porque el número de cuotas no se encuentra dentro del rango permitido.
Resultado:  
<img width="921" height="489" alt="image" src="https://github.com/user-attachments/assets/f8b5695f-2f39-4827-82a0-87f18a75f516" />

________________________________________
CP-11 – Registrar solicitud sin ingresar número de cuotas
Tipo: Validación / Fallido
Entrada:
•	Cliente existente.
•	Monto: 1.000.000
•	Cuotas: vacío.
Resultado esperado:
El sistema debe indicar que el número de cuotas es obligatorio.
Resultado:  
<img width="921" height="489" alt="image" src="https://github.com/user-attachments/assets/757c8f0c-1177-46fe-b879-f43ef608770e" />

________________________________________
CP-12 – Registrar solicitud con cuotas no numéricas
Tipo: Validación / Fallido
Entrada:
•	Cliente existente.
•	Monto: 1.000.000
•	Cuotas: "doce"
Resultado esperado:
El sistema debe rechazar el valor e indicar que el número de cuotas debe ser numérico.
Resultado:  
<img width="921" height="489" alt="image" src="https://github.com/user-attachments/assets/1df789b8-4fa9-4321-879a-432354ed2948" />

________________
______________________
CP-13 – Registrar solicitud de cliente inexistente
Tipo: Validación / Fallido
Entrada:
•	Cliente inexistente.
•	Monto: 1.000.000
•	Cuotas: 12
Resultado esperado:
El sistema debe rechazar la operación e indicar que el cliente no existe.
Resultado:  
<img width="921" height="489" alt="image" src="https://github.com/user-attachments/assets/84013b58-1948-4432-b1b9-3925442fae3c" />

________________________________________
CP-14 – Solicitar nuevo préstamo teniendo un préstamo en mora
Tipo: Lógica de negocio / Fallido
Entrada:
•	Cliente con un préstamo en estado de mora.
•	Monto: 1.000.000
•	Cuotas: 5
Resultado esperado:
El sistema debe rechazar la nueva solicitud e indicar que el cliente tiene un préstamo en mora.
Resultado:  
<img width="921" height="489" alt="image" src="https://github.com/user-attachments/assets/3711427d-fd48-4864-a28a-36128e59a330" />

________________________________________
Cálculo del valor de la cuota
CP-15 – Calcular cuota con datos válidos
Tipo: Funcional / Exitoso
Entrada:
•	Monto: 1.200.000
•	Cuotas: 12
Resultado esperado:
El sistema debe calcular correctamente el valor de la cuota.
Si no se manejan intereses, el resultado esperado es:
1.200.000 / 12 = 100.000
Resultado: 
<img width="921" height="489" alt="image" src="https://github.com/user-attachments/assets/c6d6a8c1-5be8-4a54-9ef2-7041bfaaa3e6" />
 
________________________________________
CP-16 – Calcular cuota con monto igual a cero
Tipo: Validación / Fallido
Entrada:
•	Monto: 0
•	Cuotas: 12
Resultado esperado:
El sistema debe rechazar la operación porque el monto debe ser mayor que 0.
Resultado:  
<img width="921" height="489" alt="image" src="https://github.com/user-attachments/assets/85f6613c-be81-4301-a676-d4b9c2fd8d57" />

________________________________________
CP-17 – Calcular cuota con cuotas fuera del rango
Tipo: Validación / Fallido
Entrada:
•	Monto: 1.200.000
•	Cuotas: 61
Resultado esperado:
El sistema debe rechazar la operación porque las cuotas deben estar entre 1 y 60.
Resultado:  
<img width="921" height="489" alt="image" src="https://github.com/user-attachments/assets/e318ffae-c0c1-4879-8de9-04bbe3b688ac" />

________________________________________
Registro de pagos
CP-18 – Registrar pago válido
Tipo: Funcional / Exitoso
Precondición:
Existe un préstamo con un saldo pendiente de 1.000.000.
Entrada:
•	Préstamo existente.
•	Pago: 200.000
Resultado esperado:
El sistema debe registrar correctamente el pago y actualizar el saldo:
1.000.000 - 200.000 = 800.000
Resultado:  
<img width="921" height="489" alt="image" src="https://github.com/user-attachments/assets/f613d3af-7ca0-4fd0-b7b1-a44222f18331" />

________________________________________
CP-19 – Registrar pago igual al saldo pendiente
Tipo: Lógica de negocio / Exitoso
Precondición:
Saldo pendiente: 175.000
Entrada:
•	Pago: 175.000
Resultado esperado:
El sistema debe aceptar el pago, actualizar el saldo a 0 y marcar el préstamo como pagado.
Resultado:  
<img width="921" height="489" alt="image" src="https://github.com/user-attachments/assets/3ef4d82a-23b9-4ada-9eee-7aa42db342ed" />

________________________________________
CP-20 – Registrar pago superior al saldo pendiente
Tipo: Lógica de negocio / Fallido
Precondición:
Saldo pendiente: 5.000.000.
Entrada:
•	Pago: 6.000.000
Resultado esperado:
El sistema debe rechazar el pago y mostrar un mensaje indicando que el pago no puede ser superior al saldo pendiente.
El saldo debe permanecer en 6.000.000.
Resultado:  
<img width="921" height="489" alt="image" src="https://github.com/user-attachments/assets/2deb0a07-ac67-4e0f-ba35-a95cab7c43dc" />

________________________________________
CP-21 – Registrar pago igual a cero
Tipo: Validación / Fallido
Entrada:
•	Pago: 0
Resultado esperado:
El sistema debe rechazar el pago porque el valor debe ser mayor que 0.
Resultado:  
<img width="921" height="489" alt="image" src="https://github.com/user-attachments/assets/2ceef6ad-f998-4a23-8b78-2c57b77ea4e5" />

________________________________________
CP-22 – Registrar pago negativo
Tipo: Validación / Fallido
Entrada:
•	Pago: -5.000.000
Resultado esperado:
El sistema debe rechazar el pago porque el valor no puede ser negativo.
Resultado:  
<img width="921" height="489" alt="image" src="https://github.com/user-attachments/assets/043de712-65c7-4904-8b04-e5ca6e288346" />

________________________________________
CP-23 – Registrar pago sin ingresar valor
Tipo: Validación / Fallido
Entrada:
•	Pago: vacío.
Resultado esperado:

El sistema debe indicar que el valor del pago es obligatorio.
Resultado:  
<img width="921" height="489" alt="image" src="https://github.com/user-attachments/assets/188fab13-5ce2-47b1-bc68-b634e5751539" />
________________________________________
CP-24 – Registrar pago con valor no numérico
Tipo: Validación / Fallido
Entrada:
•	Pago: "doscientos mil"
Resultado esperado:
El sistema debe rechazar el valor e indicar que el pago debe ser numérico.
Resultado:  
<img width="921" height="489" alt="image" src="https://github.com/user-attachments/assets/aeb1295d-0173-4b40-8f14-29d39c09b10c" />

________________________________________
CP-25 – Registrar pago para un préstamo inexistente
Tipo: Validación / Fallido
Entrada:
•	Loan ID: 999
•	Pago: 100.000
Resultado esperado:
El sistema debe indicar que el préstamo no existe y no debe registrar el pago.
Resultado:  
<img width="921" height="489" alt="image" src="https://github.com/user-attachments/assets/3980feed-5303-4ed0-8c14-f8b4db97fe8e" />

________________________________________
Consulta del saldo pendiente
CP-26 – Consultar saldo de un préstamo existente
Tipo: Funcional / Exitoso
Precondición:
Existe un préstamo con un saldo pendiente.
Entrada:
•	ID de préstamo válido.
Resultado esperado:
El sistema debe mostrar correctamente el saldo pendiente.
Resultado:  
<img width="921" height="489" alt="image" src="https://github.com/user-attachments/assets/79513092-f490-420c-b441-0d4b7e29c5fe" />

________________________________________
CP-27 – Consultar saldo de un préstamo completamente pagado
Tipo: Funcional / Exitoso
Precondición:
El préstamo tiene un saldo de 0.
Entrada:
•	ID de préstamo válido.
Resultado esperado:
El sistema debe mostrar un saldo pendiente de 0 y el estado correspondiente como pagado.
Resultado:  
<img width="921" height="489" alt="image" src="https://github.com/user-attachments/assets/4e83b073-51ab-4714-8053-b80fff1abdaf" />

________________________________________
CP-28 – Consultar saldo de préstamo inexistente
Tipo: Validación / Fallido
Entrada:
•	ID de préstamo inexistente.
Resultado esperado:
El sistema debe mostrar un mensaje indicando que el préstamo no existe.
Resultado:  
<img width="921" height="489" alt="image" src="https://github.com/user-attachments/assets/36a4ebf0-cfcf-49c9-ac71-e7cba507abe2" />

________________________________________
CP-29 – Consultar saldo con ID no numérico
Tipo: Validación / Fallido
Entrada:
•	Loan ID: "ABC"
Resultado esperado:
El sistema debe rechazar el valor e indicar que el identificador debe ser numérico.
Resultado:  
<img width="921" height="489" alt="image" src="https://github.com/user-attachments/assets/ef911eb8-ee2f-4a17-9594-f27a5ee65d58" />


