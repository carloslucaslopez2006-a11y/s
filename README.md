const prompt = require("prompt-sync")(); 

//Numero en una estructura flecha sin parametro 

const mensajeFlecha = () => {
   let a = 5;
 return (a);
} 
console.log(mensajeFlecha())

//estructura de funcion flecha

const Flecha = () => {
 return;
} 
console.log(Flecha())

//Funcion filter

const Nombres = ["Ana", "Maria", "Josue"]
const filtrarnombres = Nombres.filter(num => num.length % 2 != 0)
console.log(filtrarnombres)

//Funcion map

//2 numeros y mostar el mayor 
const numeromayor = (num1, num2) => {
    if (num1 > num2) {
        return num1;
    } else if (num2 > num1) {
        return num2;
    } else {
        return("Los numeros son iguales");
    }
}
console.log(numeromayor(10,20));

//Funcion flecha que reciba una palabra y una letra que devuelva si esa letra existe dentro de esa palabra 

const verificarletra = (palabra, letra) => {
    let bandera = false; 
    for (let i = 0; i < palabra.length; i++) {
        if (palabra[i] == letra) {
            bandera = true; 
        }
    }
    return bandera; 
}
console.log(verificarletra("Hola", "a")); 

//Defina un arreglo de numeros, identifica o filtre los numeros divibles para 3 y esos numeros duplicalos x2 
let valores = [1,2,3,4,5];
console.log(valores.filter(n=>n%3 == 0).map(n=>n*2));

//Definir un arreglo de 3 palabras y funcion que reciba un arreglo y me devuelva el total de letras
let palabras = ["Hola", "Mundo", "JavaScript"]
const contarletras = (arreglo) => {
    let contador = 0;
    for (let i = 0; i < arreglo.length; i++) {
         for (let j = 0; j < arreglo[i].length; j++) {
            contador++;
         }
    }
    return contador; 
}
console.log(contarletras(palabras));

//Defina una funcion que reciba dos palabras y devuelva si las palabras son o no de la misma longitud 
const verificarlongitud = (palabra1, palabra2) => {
    if(palabra1.length == palabra2.length) {
        return "Las palabras tienen la misma de la longitud"
    } else {
        return "Las palabras no tienen la misma longitud "
    }
}
console.log(verificarlongitud("Angel", "Carlos"))
