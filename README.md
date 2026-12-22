# Femboy Kiss Café

**Sistema de pedidos y ventas de una cafetería temática**

## 1. Contexto del problema

Femboy Kiss Café es una cafetería temática inspirada en la estética cute y la cultura femboy, que ofrece una variedad de bebidas, postres y alimentos en un ambiente creativo e inclusivo. Debido a la variedad de productos y combinaciones que pueden solicitar los clientes, el establecimiento necesita una herramienta que facilite la gestión de los pedidos y el cálculo de las compras. Actualmente, realizar estos procesos manualmente puede ocasionar errores en los precios, las cantidades y los valores totales. Por esta razón, se propone desarrollar un sistema en Java que permita visualizar el menú, seleccionar productos, registrar cantidades, calcular automáticamente los valores de cada pedido y generar un resumen de la compra de manera rápida y organizada.

## 2. Análisis de requerimientos

El sistema deberá cumplir con las siguientes funcionalidades:

1. Mostrar un menú principal con las categorías de productos disponibles.
2. Permitir seleccionar bebidas, postres y alimentos.
3. Mostrar los productos disponibles y sus respectivos precios.
4. Solicitar la cantidad de unidades que desea comprar el cliente.
5. Validar que las opciones seleccionadas sean correctas.
6. Evitar el ingreso de precios o cantidades no válidas.
7. Permitir agregar varios productos a un mismo pedido.
8. Calcular automáticamente el subtotal y los impuestos correspondientes.
9. Calcular el total de la compra.
10. Mostrar un resumen detallado del pedido.
11. Permitir realizar un nuevo pedido o finalizar el programa.

### Herramientas de desarrollo

- Lenguaje de programación: Java.
- Entorno de desarrollo: IDE compatible con Java.
- Estructuras de control: if-else, switch, while y do-while.

## 3. Diagrama de flujo de la aplicación

**Descripción del proceso:**

1. **Inicio:** El sistema comienza su ejecución.
2. **Mostrar menú principal:** Se presentan las categorías disponibles: bebidas, postres y alimentos.
3. **Seleccionar categoría:** El usuario ingresa la categoría que desea consultar.
4. **Validar categoría:** Si la opción es válida, se muestran los productos correspondientes. Si no es válida, aparece un mensaje de error porque se ingresó una opción que no pertenece al menú y se solicita nuevamente la selección.
5. **Seleccionar producto:** El usuario elige un producto de la categoría seleccionada. Si el producto existe, se continúa con el pedido; de lo contrario, se muestra un error porque el producto no está disponible en esa categoría y se solicita otra selección.
6. **Ingresar cantidad:** Se solicita la cantidad de unidades que desea comprar el cliente. Si es mayor que cero, se continúa; si es cero o negativa, se muestra un mensaje de error y se solicita nuevamente.
7. **Agregar producto al pedido:** Se calcula el importe del producto multiplicando su precio por la cantidad solicitada y se añade al pedido.
8. **Agregar otro producto:** Si el cliente desea otro producto, regresa al menú de categorías. Si no, continúa con el cálculo de la compra.
9. **Calcular compra:** El sistema calcula el subtotal, el IVA y el total que deberá pagar el cliente.
10. **Mostrar resumen:** Se presenta el detalle de los productos seleccionados, sus cantidades, precios y el valor total.
11. **Realizar otro pedido:** Si el cliente desea realizar otra compra, regresa al menú principal. Si no, se muestra un mensaje de agradecimiento y finaliza el programa.
12. **Fin:** Termina la ejecución del sistema.
