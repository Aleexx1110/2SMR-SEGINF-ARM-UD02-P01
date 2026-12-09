# UD02 - Criptografía
## Prueba práctica evaluable

- **Nombre y apellidos:** Alex Ruiz Mesa
- **Grupo:** 2SMR
- **Fecha:** 09/12/2026
- **Sistema usado:** Kali

## Tarea 1 · César
- **Clave:** 17
- **Mensaje en claro:** LA CRIPTOGRAFIA PROTEGE LA CONFIDENCIALIDAD DE LA INFORMACION
- **Cómo la he encontrado:**  En cyberChez he añadido la operación ROT13 y la he arrastrado a la receta. Aunque se llama ROT13, tiene un campo Amount que es la clave k del César. He ido cambiando números en el apartado AMOUNT hasta que me ha cuadradado el 17 y lo he logrado descifrar.
![tarea1](tarea1.png)

## Tarea 2 · Vigenère
- **Mensaje en claro:** EL CIFRADO SIMETRICO USA UNA SOLA CLAVE
- **Operación usada:** Vigenère Decode
- **¿Por qué es más difícil de romper que César?:** Porque cesar tiene un mismo patrón para todas las letras porque la clave no cambia, en cambio, para vigenere la clave suele ser de varias letras por lo cual hay una "clave" para cada letra.

![tarea2](tarea2.png)

## Tarea 3 · Cifrado simétrico
```
gpg -c --cipher-algo AES256 confidencialidad_AlexRuizMesa.txt
ls -l confidencial_AlexRuizMesa.txt
file confidencial_AlexRuizMesa.txt.gpg
cat confidencial_AlexRuizMesa.txt.gpg
rm confidencial_AlexRuizMesa.txt
```
- **¿Qué algoritmo indica el archivo cifrado?:** AES-256
- **Problema al enviarlo a otra persona:** Al enviarlo a otra persona puede que una persona intercepte el mensaje y la contraseña, a raiz de eso nos descifre el mensaje. Por eso hay que enviarlo separado, el mensaje y por otro lado la contraseña.

![tarea3](./tarea3.png)

## Tarea 4 · Integridad
| Archivo | SHA-256 | ¿Coincide? |
|---|---|---|
| presupuesto_1.txt | 0ece324a971ef54e8a856a72e729784a31d995575c75089f0cf020d3496f9b02|Si |
| presupuesto_2.txt |48468c381fd8331d93c38a05e7fcf8e37bb634ba917cd68af0f61465ea38824d |No |
| presupuesto_3.txt |b0e420fa0f1b13a8039838143b1905c55e768f8f2138a4ca4d01af1b8d588a95 |No |

- **Presupuesto auténtico:** Presupuesto1
- **Qué se ha modificado en los otros:** En el presupiuesto2 el importe total y en el presupuesto3 la forma de transferencia.
- **Propiedad del hash y por qué otro canal:** El efecto avalancha, ya que si se cambia solo un caracter del hash ya es distinto mensaje.

![tarea4](tarea4.png)

## Tarea 5 · Mensaje cifrado y firmado
```
(comandos usados)
```
- **Huella de la clave del profesor/a:**  ¿Coincide con la de la pizarra? Sí
- **Clave usada para cifrar:** 01F8762E74514DE161D7070DC74AB3FF540CF02D
- **Clave usada para firmar:** 
- **Clave con la que el profesor/a descifra:**
- **Clave con la que el profesor/a verifica la firma:**

![tarea5](tarea5.png)
