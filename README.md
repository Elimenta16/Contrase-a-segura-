# Contrase-a-segura-
its good to start with the basics I guess :) }
import random
import string

def generar_contrasena(longitud=12, incluir_mayus=True, incluir_numeros=True, incluir_simbolos=True):
    """
    Genera una contraseña aleatoria basada en criterios de longitud y tipos de caracteres.
    """
    #Definir los conjuntos de caracteres disponibles
    caracteres = string.ascii_lowercase
    if incluir_mayus:
        caracteres += string.ascii_uppercase
    if incluir_numeros:
        caracteres += string.digits
    if incluir_simbolos:
        caracteres += string.punctuation
    
    #Verificar si hay suficientes caracteres para generar la contraseña
    if not caracteres:
        return "Error: Debe incluir al menos un tipo de caracter."
    
    #Asegurar que la longitud sea razonable
    if longitud < 4:
        longitud = 4
        
    #Generar la contraseña seleccionando caracteres al azar
    contrasena = ''.join(random.choice(caracteres) for i in range(longitud))
    
    return contrasena

# Ejemplo de uso:
longitud_deseada = 16
contrasena_fuerte = generar_contrasena(longitud_deseada, True, True, True)
contrasena_simple = generar_contrasena(8, False, True, False)

print(f"Contraseña Fuerte ({longitud_deseada} chars): {contrasena_fuerte}")
print(f"Contraseña Simple (8 chars): {contrasena_simple}")
