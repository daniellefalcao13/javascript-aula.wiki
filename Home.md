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


## 6 Using Parameters with Functions
```
function myMovie(name){
    document.write("meu filme" +name);
}

myMovie("Cidade de Deus");
myMovie("Carlota Joaquina");

```


## 7 Functions with Multiple Parameters
```
function myNome(nome, sobrenome){
     echo("My nome é" +nome ". Sobrenome:" +sobrenome );
}

myNome("carlos","alberto");
myNome("julia","falcao");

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