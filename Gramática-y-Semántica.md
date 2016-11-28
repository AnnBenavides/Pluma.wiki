# `<op> ::=`

* bajar-pluma  _P.mod=abajo_
* levantar-pluma _P.mod=arriba_
* color-pluma `<c>` _P.col=`<c>`_
* direccion_pluma `<d>` _P.dir=`<d>`_
* avanzar `<num>` _Avanza `<num>` celdas en la dirección P.dir, si pasa el borde del tablero se aborta el programa, y si P.mod=abajo pinta el trayecto del color P.col_
* if `<expr>` then { `<op>` }
* if `<expr>` then { `<op>` } else { `<op>` }
* `<op>` ; `<op>`

# `<expr> ::=`

Lo siguientes son valores booleanos y se evaluan con valores del tablero y la pluma.

* tablero-col `<c>` _true: color de la casilla donde está P es `<c>`_
* borde _true: P está en un borde_
* pluma-dir `<d>` _true: P.dir=`<d>`_
* pluma-col `<c>` _true: P.col=`<c>`_
* pluma-arriba _true: P.mod=arriba_
* pluma-abajo _true: P.mod=abajo_
* `<expr>` and `<expr>`
* `<expr>` or `<expr>`
* not `<expr>`

# `<c> ::=`

* A _Azul_
* R _Rojo_
* V _Verde_
* B _Blanco_
* N _Negro_

# `<d> ::=`

* S _Sur_
* N _Norte_
* E _Este_
* O _Oeste_

# `<num> & <digit>`

* `<num>` : `<num>``<digit>` | `<digit>`
* `<digit>` : 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 
