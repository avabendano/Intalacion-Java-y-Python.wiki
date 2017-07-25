import pilasengine
import random

pilas = pilasengine.iniciar()
pilas.fondos.Selva() #Fondo para menu

def jugar_nivel_uno():
    pilas.escenas.Normal() # Elimina la escena del menu
    global atras, auto_2, auto_1, texto, nivel_2, fondo, v_1, v_2, x_1, x_2, flag # Variables globales
    fondo = pilas.fondos.Fondo()
    fondo.imagen = pilas.imagenes.cargar("paisaje.jpg")
    atras = pilas.interfaz.Boton("Regresar",x=250,y=175) #Boton para regresar al menu
    atras.conectar(boton_regreso)
    auto_1 = pilas.actores.Nave(x=-250,y=-135)
    auto_1.escala=0.15
    auto_1.imagen= pilas.imagenes.cargar("carro1.png")

    auto_2 = pilas.actores.Nave(x=-250,y=-200)
    auto_2.escala=0.30
    auto_2.imagen=pilas.imagenes.cargar("carro2.png")
    auto_1.x = 5
    auto_2.x = 5 
    v_1 = random.randrange(1, 5)
    v_2 = random.randrange(1, 5)
    x_1 = auto_1.x
    x_2 = auto_2.x
    flag = 1
    while(flag==1):
        x_1 += v_1
        x_2 += v_2        
        if(x_1 >= 250 or x_2 >= 250):
            flag=0
    
    pilas.utils.interpolar(auto_1,'x',x_1)
    pilas.utils.interpolar(auto_2,'x',x_2)  
     
    if(x_1 > x_2):    
         texto = pilas.actores.Texto("Rojo es el GANADOR!")
        
    elif(x_2 > x_1):
        texto = pilas.actores.Texto("Azul es el GANADOR!")
    else:
        texto = pilas.actores.Texto("Hubo EMPATE!")

                    
def jugar_nivel_dos():
    pilas.escenas.Normal()  # Elimina la escena del menu
    global atras, auto_2, auto_1, texto, nivel_2, fondo, v_1, v_2, x_1, x_2, flag  # Variables globales
    fondo = pilas.fondos.Fondo()
    fondo.imagen = pilas.imagenes.cargar("paisaje.jpg")
    atras = pilas.interfaz.Boton("Regresar",x=250,y=175) # Boton para regresar al menu
    atras.conectar(boton_regreso)
    auto_1 = pilas.actores.Nave(x=-250,y=-135)
    auto_1.escala=0.15
    auto_1.imagen= pilas.imagenes.cargar("carro1.png")

    auto_2 = pilas.actores.Nave(x=-250,y=-200)
    auto_2.escala=0.30
    auto_2.imagen=pilas.imagenes.cargar("carro2.png")
    auto_1.x = -4
    auto_2.x = -4 
    v_1 = random.randrange(2, 6)
    v_2 = random.randrange(2, 6)
    x_1 = auto_1.x
    x_2 = auto_2.x
    flag = 1
    while(flag==1):
        x_1 -= v_1
        x_2 -= v_2        
        if(x_1 <= -250 or x_2 <= -250):
            flag=0
    
    pilas.utils.interpolar(auto_1,'x',x_1)
    pilas.utils.interpolar(auto_2,'x',x_2)  
     
    if(x_1 < x_2):    
       # text = text.decir()
        texto = pilas.actores.Texto("Rojo es el GANADOR!")   
    elif(x_2 < x_1):
        texto = pilas.actores.Texto("Azul es el GANADOR!")
        
    else:
        texto = pilas.actores.Texto("Hubo EMPATE!")
                                                                                                                
    
        
def salir_ventana(): # Salir
    pilas.terminar()
    
def boton_regreso(): # Función para regresar al menu anterior 
    atras.eliminar()
    auto_1.eliminar()
    auto_2.eliminar()
    texto.eliminar()
    pilas.fondos.Volley()
    pilas.actores.Menu(
        [
            ("Nivel 1", jugar_nivel_uno),
            ("Nivel 2", jugar_nivel_dos),
            ("Salir", salir_ventana),
        ])     
    
# Menu principal
pilas.actores.Menu(
    [
        ("Nivel 1", jugar_nivel_uno),
        ("Nivel 2", jugar_nivel_dos),
        ("Salir", salir_ventana),
    ])

pilas.ejecutar()
