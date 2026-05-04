# Pokedex_Modulo4
A través de importación de librerías, manejo de archivos, protección de datos y consumo de APIS, en el presente código podrás buscar tu Pokémon favorito.

Cómo verán más adelante en el código adjunto, utilicé 5 librerias: request, matplotlib, PIL, urllib.request, os y json. 

<img width="1920" height="985" alt="Captura de pantalla 2026-05-03 223604" src="https://github.com/user-attachments/assets/e5f82c85-8921-475d-a0ab-5881588f0d6c" />

# A continuación adjunto el código comentado:

#Iniciamos importando las librerías necesarias
import requests
import matplotlib.pyplot as plt
from PIL import Image
from urllib.request import urlopen

#Creamos la carpeta en donde se guardaran nuestros archivos .json
import os
import json
if not os.path.exists("pokedex"):
    os.makedirs("pokedex")
    print("Carpeta pokedex creada con éxito.")

pokemon= input("Ingrese el nombre del Pokémon: ")

#Construimos la URL para hacer la solicitud a la API
url= f"https://pokeapi.co/api/v2/pokemon/" + pokemon
respuesta= requests.get(url)

if respuesta.status_code != 200:
    print("Pokémon no encontrado")
    exit()

datos=respuesta.json()

#Verificamos si llamamos correctamente a la API y que el Pokémon existe
try:
    url_imagen=datos["sprites"]["front_default"]
    imagen= Image.open(urlopen(url_imagen))
    
except:
    print("El Pokémon no tiene imagen disponible")
    exit()

peso=datos["weight"]
tamaño=datos["height"]
movimientos=datos["moves"]
habilidades= [h["ability"]["name"] for h in datos["abilities"]]
tipos=datos["types"][0]["type"]["name"]


# Convertir peso a kg y tamaño a metros
peso_kg= datos ["weight"]/10
tamaño_m= datos ["height"]/10
tipos=[t["type"]["name"] for t in datos["types"]]
movimientos=[m["move"]["name"] for m in datos["moves"]]

#Imprimir los datos ya guardados
print(f"Datos de: {datos ['name'].capitalize()}")
print(f"Peso: {peso_kg} kg")
print(f"Tamaño: {tamaño_m} m")
print(f"Movimientos: {', '.join(movimientos[:10])}")  
print(f"Habilidades: {', '.join(habilidades)}")
print(f"Tipos: {', '.join(tipos)}")

# Para mostrar la imagen del Pokémon
plt.title(datos["name"])
imgplot= plt.imshow(imagen)
plt.show()

#A continuación, recaudamos la información del último Pokémon consultado
ficha_pokemon={
    "nombre": pokemon,
    "peso": f"{peso_kg} kg",
    "tamaño": f"{tamaño_m} m",
    "movimientos": movimientos,
    "habilidades": habilidades,
    "tipos": tipos,
    "url_imagen": url_imagen
}

# Guardar información en un archivo JSON
with open(f"pokedex/{pokemon.lower()}.json", "w") as f:
    json.dump(ficha_pokemon, f, indent=4)

print(f"Información de {pokemon} guardada en pokedex/{pokemon.lower()}.json")

# Reflexiones del módulo
A lo largo de este módulo he enrriquecido ampliamente mis conocimientos sobre el lenguaje de programación de Python  y reconozco que no imaginé el alcance que tenía. Curioso por que el curso es de fundamentos. Estoy muy emocionada por aprender más y quiero agradecer a todos los que contribuyeron a que este módulo fuera tan dínamico y productivo. Admito que tuve retos y problemas, como cuando descargue mi primer libreria: vaya, eso si que se me dificulto. Pero todos y cada uno fueron superado gracias a las buenas explicaciones y a la perseverancia.
