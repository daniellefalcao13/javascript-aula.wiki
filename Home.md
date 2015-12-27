# Javascript

## 1 Comments and Statements

Existe 2 formas de comentar o código:  
```
/*
Texto comentado em bloco
*/

ou 

//texto comentado em linha

```

## 2 Variables

```
var nome = "Paulo";
document.write(nome);

```

```
<p id="demo">
</p>
<script>
carName = "Volvo";
document.getElementById("demo").innerHTML= carName;
</script>

```



## 3 Different Types of Variables

```
null
true
21
"texto"
```



## 4 Using Variables with Strings
```
var nomevariavel = "Fusca";
document.write ("Meu carro favorito é" +nomevariavel);

```


```
var length = 16;                               // Number
var lastName = "Johnson";                      // String
var cars = ["Saab", "Volvo", "BMW"];           // Array
var x = {firstName:"John", lastName:"Doe"};    // Object
var person;                  // The value is undefined, the typeof is undefined
var car = "";                // The value is "", the typeof is string

```


```
var txt = "ABCDEFGHIJKLMNOPQRSTUVWXYZ";
var sln = txt.length;

```

```
var x = 'It\'s alright';
var y = "We are the so-called \"Vikings\" from the north."
```

## 5 Functions

```
function myMovie(){
     echo "Meu filme favorito é Cidade de Deus";
}
myMovie();

```

Podemos tambem chamar esta função dentro do onclick:
```
function myMovie(){
     echo "Meu filme favorito é Cidade de Deus";
}
<input type="text" value="tel" onclick="myMovie()"/>
```

```
<p id="demo"></p>

<script>
function myFunction(a, b) {
    return a * b;
}
document.getElementById("demo").innerHTML = myFunction(4, 3);
</script>
```


## 6 Using Parameters with Functions
```
function myMovie(name){
    document.write("meu filme" +name);
}

myMovie("Cidade de Deus");
myMovie("Carlota Joaquina");

```

```
<p id="demo"></p>

<script>
function toCelsius(f) {
    return (5/9) * (f-32);
}
document.getElementById("demo").innerHTML = toCelsius(32);
</script>
```

## 7 Functions with Multiple Parameters
```
function myNome(nome, sobrenome){
     echo("My nome é" +nome ". Sobrenome:" +sobrenome );
}

myNome("carlos","alberto");
myNome("julia","falcao");

```
## 7 Functions 

```
function myFunc(theObject) {
  theObject.make = "Toyota";
}

var mycar = {make: "Honda", model: "Accord", year: 1998};
var x, y;

x = mycar.make; // x gets the value "Honda"

myFunc(mycar);
y = mycar.make; // y gets the value "Toyota"
                // (the make property was changed by the function)

```

## 7 Function expressions

```
var square = function(number) { return number * number };
var x = square(4) // x gets the value 16
```



## 7 Function parameters

```
function multiply(a, b) {
  b = typeof b !== 'undefined' ?  b : 1;

  return a*b;
}

multiply(5); // 5

```

## Objetos
```
function Pessoa(nome, idade, sexo) {
  this.nome = nome;
  this.idade = idade;
  this.sexo = sexo;
}
var rand = new Pessoa("Rand McKinnon", 33, "M");
var ken = new Pessoa("Ken Jones", 39, "M");
```

## Using this for object references

```
function validate(obj, lowval, hival) {
  if ((obj.value < lowval) || (obj.value > hival))
    alert("Invalid Value!");
}
<input type="text" name="age" size="3"
  onChange="validate(this, 18, 99)">

```


## Object.keys()
```
var arr = ['a', 'b', 'c'];
console.log(Object.keys(arr)); // console: ['0', '1', '2']

// array like object
var obj = { 0: 'a', 1: 'b', 2: 'c' };
console.log(Object.keys(obj)); // console: ['0', '1', '2']
```

## for...in

```
var obj = {a:1, b:2, c:3};
    
for (var prop in obj) {
  console.log("obj." + prop + " = " + obj[prop]);
}

// Output:
// "obj.a = 1"
// "obj.b = 2"
// "obj.c = 3"
```
```
```
```

## 8 The return Statement

```
function myNome(nome, sobrenome){
     return "My nome é" +nome ". Sobrenome:" +sobrenome;
}

myNome("carlos","alberto");

document.write(myNome("carlos","alberto")); //debug

```


```
function somaNum(a,b){
var c = a+b;
return c;
}

somaNum(2,3);

document.write(somaNum(2,3)); //debug

```


## 9 Calling a Function From Another Function
```
function nome(){
    document.write("Meu nome");
}

function sobrenome(){
    document.write("Meu sobrenome");
}

function nomeSobrenome(){
    nome();
    sobrenome();
}

nomeSobrenome();
```


```
function nome(){
    document.write("Meu nome");
    sobrenome();
}
function sobrenome(){
    document.write("Meu sobrenome");
    nome();
}

nome();
 

```


## 10 Global & Local Variables


```
function mynome(){
var nome = "danielle";
document.write(nome);
}

mynome();
document.write(nome);
//resultado = somente o valor danielle
```

Agora exibe a variavel global:

```
var nome = "danielle";

function mynome(){
   document.write(nome);
}

mynome();
document.write(nome);
//resultado = somente o valor danielle danielle

```



## 11 Math Operators

```
var somatorio = 4 + 19 +23;
function soma(){
   document.write(somatorio);
}
soma();


```


```
var somatorio = 4 * 19;
function multi(){
   document.write(somatorio);
}
multi();
```


```
var chopp = 7;
chopp = chopp + 1;
document.write(chopp);

```

```
var chopp = 7;
chopp++;
document.write(chopp);

```


```
var chopp = 7;
chopp--;
document.write(chopp);

```


## 12 Assignment Operators

```
var chopp = 7;
chopp+= 30;
chopp-= 3;
chopp*= 1;
chopp/= 2;
document.write(chopp);

```

## 13 if Statement

```
var x = 10;

if(x>1){
    document.write("o x é maior");

}
```


## 14 if/else Statement
```
var x = 10;

if(x>1){
    document.write("o x é maior");

}else{
    document.write("o x é menor");
}
```


## 15 Nesting and Fridays!
```
var x = "dani";
var y = "ve";

if(x == "dani"){
    if(x == "mateus"){
       document.write("dani mateus");
   }else{
       document.write("o x é dani");
   }

}
```



## 16 Complex Conditions
```
var x = "dani";
var y = "ve";

if((x== "dani")  && (y== "ve") ){
    
       document.write("dani mateus");

}


if((x== "dani")  || (y== "ve") ){
    
       document.write("dani mateus");

}

```


## 17 switch

```

var nome = "danielle";
switch(nome){
    case "danielle":
         document.write("dani");
         break;

    case "ju":
         document.write("Ju");
         break;
 
    default: 
         document.write("defalt");
}

```

## 18 for Loop
```

for(x=0;x<100;x++){
  document.write("defalt");
}

```

## 19 while Loop
```
var x = 1;
while(x<100){
       document.write(x + "default");
       x++;
}

```

## 20 do while
```

var x = 30;

do{
    document.write(x + "default");
    x++;
}while(x<100);
```



## 21 Event Handlers

```
<form>
<input type="text" onClick="alert('Mostra o alerta');" />
</form>
```


## 22 onMouseOver & onLoad  & onUnload

```
<form>
<input type="text" onMouseOver="alert('Mostra o alerta');" />
</form>
```

```
<body onload="alert('Mostra o alerta');">
dsadçlasçdl~sal~l
</body>
```



```
<body onUnload="alert('Mostra o alerta');">
sakdlaldasldsa
</body>
```



## 23 Objects

```

var teste = "jhjdhfkhkjdshjkshfkjhk";
document.write(teste.length);

```


## 24 Creating Our Own Objects

```
<head>
function person(name,age){
    this.name = name;
    this.age  = age;
}

var danielle = new person("danielle", "23");
var mario = new person("mario", "23");

</head>

<body>
   document.write(danielle.name);
</body>

```


## 25 Object Initializers
```
<head>
 
danielle = {name:"danielle",age:31};
mario = {name:"mario",age:31};
</head>

<body>
   document.write(danielle.name);
</body>
```
```
<body>

<p>Creating and using an object method.</p>

<p>An object method is a function definition, stored as a property value.</p>

<p id="demo"></p>

<script>
var person = {
    firstName: "John",
    lastName : "Doe",
    id       : 5566,
    fullName : function(c) {
       return this.firstName + " " + this.lastName;
    }
};

document.getElementById("demo").innerHTML = person.fullName();
</script>
</body>
```

## 26 Adding Methods to Our Objects

```
<head>
function person(name,age){
    this.name = name;
    this.age  = age;
    this.ageperson = personagetotal;
}
function personagetotal(){
    var idade = 65 - this.age;
    return idade;
}
var danielle = new person("danielle", "23");
var mario = new person("mario", "43");

</head>

<body>
   document.write(danielle.personagetotal());
</body>
```



## 26 Numbers 
```

function JSClock() {
  var time = new Date();
  var hour = time.getHours();
  var minute = time.getMinutes();
  var second = time.getSeconds();
  var temp = "" + ((hour > 12) ? hour - 12 : hour);
  if (hour == 0)
    temp = "12";
  temp += ((minute < 10) ? ":0" : ":") + minute;
  temp += ((second < 10) ? ":0" : ":") + second;
  temp += (hour >= 12) ? " P.M." : " A.M.";
  return temp;
}

