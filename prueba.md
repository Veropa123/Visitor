# main.py

from sales import process_sale

def main():
    print("=== Sistema de Ventas ===")
    
    total = float(input("Ingresa el total de la venta: "))

    opcion = input("¿Deseas aplicar un descuento? (s/n): ").strip().lower()

    if opcion == 's':
        discount = float(input("¿De cuánto es el descuento (%): "))
        final_total = process_sale(total, discount)
    else:
        final_total = process_sale(total)

    print(f"Total final a cobrar: {final_total}")

if _name_ == "_main_":
    main()

# sales.py

# Lambda para aplicar descuento
apply_discount = lambda total, percent: total - (total * (percent / 100))

def process_sale(total, discount_percent=None):
    """
    Procesa la venta con o sin descuento.
    """
    if discount_percent:
        total = apply_discount(total, discount_percent)
    return total

=== Sistema de Ventas ===
Ingresa el total de la venta: 100000
¿Deseas aplicar un descuento? (s/n): s
¿De cuánto es el descuento (%): 10
Total final a cobrar: 90000.0

# Sintaxis: lambda precio: precio - (precio * 0.10)
descuento_10_porciento = lambda precio: precio * 0.90 

# Uso
precio_original = 100.00
precio_con_descuento = descuento_10_porciento(precio_original)

print(f"El precio original es: ${precio_original:.2f}")
print(f"El precio con 10% de descuento es: ${precio_con_descuento:.2f}")
# Salida: El precio con 10% de descuento es: $90.00