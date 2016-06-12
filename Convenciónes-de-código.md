1.- Para este proyecto se utilizará el Google Java Style, para una mejor lectura de código y un 
    entendimiento más rápido. 

2.- **Se les pide a todos los grupos que a partir de ahora, sigan la convención mencionada en el punto _1_**

3.- Toda la información acerca de esta convención la pueden encontrar en:
    https://google.github.io/styleguide/javaguide.html    

4.- Aquí les muestro algunas partes que son importantes y **si o sí deben aplicarlas**.

* **Identación:** +2 espacios al término de un bloque, además fijense en el ejemplo como se abren y cierran las llaves.
```java
return new MyClass() {
  @Override public void method() {
    if (condition()) {
      try {
        something();
      } catch (ProblemException e) {
        recover();
      }
    }
  }
};
```

* **Comentarios:** Pueden elegir cualquiera de estos, (no dejen comentarios que están por gusto en su código).
```java
/*
 * This is          // And so           /* Or you can
 * okay.            // is this.          * even do this. */
 */
```
* **Nombre de los métodos:** Los métodos comunmente son verbos y deben comenzar con una letra minúscula y cada palabra subsiguiente con una letra mayúscula.
```java
sendMessage 
```
* **Saltos de línea:** No dejen demasiados espacios entre una línea y otra, evitar el siguiente ejemplo.
```java
public class HolaMundo{


  public void sendMessage(){


      Systen.out.println("HolaMundo");
  }
}
```
* **Declaración de Variables:** Utilizar una variable por declaración, evitar el siguiente ejemplo.  
```java
int a,b,c;
```