1.- Para este proyecto se utilizará el Google Java Style, para una mejor lectura de código y un 
    entendimiento más rápido. 

2.- **Se les pide a todos los grupos que a partir de ahora, sigan la convención mencionada en el punto _1_**

3.- Toda la información acerca de esta convención la pueden encontrar en:
    https://google.github.io/styleguide/javaguide.html    

4.- Aquí les muestro algunas partes que son importantes y **si o sí deben aplicarlas**.
**-Identación:** +2 espacios al término de un bloque, además fijense en el ejemplo como se abren y cierran las llaves.

_return new MyClass() {_
  _@Override public void method() {_
    _if (condition()) {_
      _try {_
        _something();_
      _} catch (ProblemException e) {_
        _recover();_
      _}_
    _}_
  _}_
_};_