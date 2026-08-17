# Cómo trabajo

Este es probablemente el documento más útil del repositorio, porque el stack se aprende y el criterio
no.

Todo lo que hay aquí son normas que existen porque **algo salió mal antes**. Ninguna es teoría.

---

## 1. Verificado quiere decir que lo he pulsado

Un test en verde no verifica lo que los tests no pueden ver: el aislamiento real en producción, la
caché del navegador, una sesión que caduca, un correo que no sale. Hasta que no se ha comprobado por
el camino real, se dice **«arreglado, pendiente de verificar»**, no «arreglado».

Y se comprueba **por el mismo canal donde apareció el fallo**: si salió pulsando en el navegador, se
comprueba pulsando.

**Corolario que me ha salvado varias veces:** si el síntoma cambia pero no desaparece, no está
arreglado — hay otra capa debajo.

## 2. Si no lo he comprobado, digo que no lo sé

Ni rutas, ni nombres de campo, ni comandos, ni cifras. Se leen del código o se ejecutan. Cuando algo
no se puede comprobar, la respuesta es «no lo he podido comprobar», nunca un hueco relleno con una
suposición que parece un hecho.

## 3. Un hallazgo enorme suele ser un error mío

Cuando una comprobación dice que el 75 % de algo está mal, la primera hipótesis es que **la
comprobación está mal**, no el sistema. Me ha pasado: di por bueno un diagnóstico leyendo una pantalla
y, al medirlo antes de tocar nada, no había nada que arreglar. La medición se hace **antes** de
proponer el trabajo, no después.

## 4. Las cifras salen de su fuente o no se escriben

Cada número —un precio por metro cuadrado, un plazo legal, un porcentaje— sale de la fuente
determinista que le corresponde. Si no hay dato, se dice «sin dato verificado». Nunca una horquilla
estimada que parezca precisa.

## 5. Probar todas las opciones, no una

Todos los valores de cada desplegable, todos los estados posibles del resultado, el caso vacío y el
inválido. Que el camino feliz funcione no dice nada de los demás: un error grave al agendar una visita
convivía con diecisiete tests en verde.

Con un detalle que aprendí por poco: **limpiar la pantalla entre casos**. Encadenando pruebas sin
recargar, el resultado anterior seguía en pantalla y estuve a punto de reportar un fallo grave que no
existía.

## 6. Buscar antes de construir

Antes de escribir algo nuevo, buscar si ya existe. He duplicado una comprobación que llevaba días
escrita, y es peor de lo que parece: **dos controles duplicados están los dos en verde**, nadie
sospecha, y el día que se amplía uno el otro se queda corto y sigue diciendo que todo va bien. La
deuda no se manifiesta como error, sino como falsa tranquilidad.

## 7. Al quitar algo, mirar qué queda debajo

Retirar un mecanismo no deja la ausencia que uno imagina: deja lo que hubiera debajo. Tres fallos
distintos del mismo día tenían esa forma.

## 8. Arreglar el patrón, no el caso

Poner el control en un sitio y no en su gemelo es la forma más común de creer que algo está resuelto.
Y antes de duplicar un control, la pregunta correcta es si son **dos cosas o una escrita dos veces**:
si es lo segundo, el control va en el motor y la segunda puerta desaparece sola.

---

## Sobre construir con IA

Uso IA como herramienta de desarrollo, y creo que es la parte más interesante de este perfil.

Lo que he aprendido es que **el cuello de botella no es generar código: es verificarlo**. Un sistema
de IA produce con mucha facilidad algo que parece correcto, compila, pasa los tests que él mismo
sugiere y está mal. Todas las normas de arriba existen por eso.

Dicho de otra forma: la IA quita el trabajo de escribir, y deja intacto —o aumenta— el de **decidir
qué hay que construir, en qué orden, y cómo comprobar que funciona de verdad**. Eso sigue siendo
ingeniería, y es lo que este repositorio documenta.
