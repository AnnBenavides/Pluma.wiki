# Tablero
El tablero se define como T:{1,...,50} x {1,...,50} -> K , con K={Azul,Rojo,Verde,Blanco,Negro} el color de la celda de manera que T[i,j]=k. Debe inicializarse en color Blanco.

# Pluma
La pluma se define como P(posx, posy, col, mod, dir), donde:
* P.posx= i & P.posy=j nos dice que la pluma se encuentra en la coordenada T[i,j] del tablero
* P.col=k con k e K, indica el color con el que pintará la pluma 
* P.mod e {arriba,abajo}, donde P.mod=abajo comienza pintar el tablero 
* P.dir e {N, S, E, O} es la dirección hacia donde avanzará la pluma

Al inicial el programa la Pluma parte con la configuración P(1,1,Blanco,arriba,E).