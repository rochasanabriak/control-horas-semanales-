# control-horas-semanales-
Programa en Python para calcular las horas semanales trabajadas por varios empleados y clasificar su jornada como horario estándar o sobretiempo.
# Matriz: Nombre, Lunes, Martes, Miercoles, Jueves, Viernes

recursos = [
    ["Ana", 6, 9, 8, 7, 6],
    ["Carlos", 9, 10, 9, 8, 8],
    ["María", 7, 8, 8, 8, 7],
    ["Luis", 10, 9, 8, 9, 10]
]
 
# Funcion para calcular horas semanales y clasificar jornada

def calcular_jornada(horas):
    total = sum(horas)

    if total > 40:
        clasificacion = "Sobretiempo"
    else:
        clasificacion = "Horario Estandar"

    return total, clasificacion


print("REPORTE DE HORAS SEMANALES\n")

for recurso in recursos:
    nombre = recurso[0]
    horas = recurso[1:]

    total, clasificacion = calcular_jornada(horas)

    print("Nombre:", nombre)
    print("Total de horas:", total)
    print("Clasificacion:", clasificacion)
    print("-" * 30)
