
# Taller 2: Fundamentos de Python para Ciencia de Datos (Caso AndesLog)
# ==============================================================================

# Definir la variable UMBRAL (constante para parametrizar la regla de negocio)
UMBRAL = 20_000

#Crear la lista de diccionarios'pedidos'
pedidos = [
    {"id": 1, "sucursal": "Norte", "monto": 125000, "atrasado": False},
    {"id": 2, "sucursal": "Centro", "monto": 18000, "atrasado": True},
    {"id": 3, "sucursal": "Sur", "monto": 52000, "atrasado": False},
    {"id": 4, "sucursal": "Norte", "monto": None, "atrasado": True},
]

# Crear acumuladores (inicializados antes del bucle)
cantidad_validos = 0
total_montos = 0
conteo_sobre_umbral = 0

# Recorrer los pedidos con bucle for
for pedido in pedidos:
    monto = pedido["monto"]

    #Condición para detectar monto ausente (None) y omitirlo
    if monto is None:
        continue  # Omite registros incompletos sin eliminarlos

    # Aplicar operadores y condicionales para acumular datos válidos
    cantidad_validos += 1
    total_montos += monto

    if monto > UMBRAL:
        conteo_sobre_umbral += 1

#  Calcular el promedio de los montos válidos
if cantidad_validos > 0:
    promedio = total_montos / cantidad_validos
else:
    promedio = 0.0

# Mostrar resultados en consola
print("----- RESULTADOS CASO ANDESLOG -----")
print("Cantidad válida:", cantidad_validos)
print("Total:", total_montos)
print("Promedio:", promedio)
print("Sobre el umbral 20000:", conteo_sobre_umbral)
