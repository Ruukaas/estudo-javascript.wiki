Existem 7 tipos de dados primitivos no Javascript

## string 
- Cadeia de caracteres utilizado para representar texto
- Pode ser declarado entre aspas simples ou aspas duplas, ou utilizando o objeto global String
- O objeto global String tem várias funções para auxiliar na manipulação de textos, como saber o índice de determinada letra, UNICODE de uma letra, posição de índice, tamanho, substituição entre outros

## numbers
- Não diferenciam inteiros de float
- Podem ser declarados atribuindo o número a uma variável ou utilizando o objeto global Number, que pode converter uma string para número também
- Você pode realizar varias operações diretamente do número(esteja armazenado em uma variável ou não) como transformar em uma String, ou limitar o número de casas decimais

## Null
- Não tem nenhum valor e não aponta para nenhum endereço de memória
- Se você der um typeof em uma variável do tipo null ela vai ser do tipo object

## Undefined
- Quando uma variável existe mas não foi atribuido nenhum valor

## Boolean
- Verdadeiro ou falso
- Todos os números inteiros são verdadeiros, exceto 0
- Você pode "transformar" um outro tipo em boolean utilizando de "!!" antes da variável
- Uma string com um espaço dentro ou com conteúdo é verdadeiro
- Um array vazio é verdadeiro
- Um objeto literal é verdadeiro
- O 0 é falso
- Uma string vazia é falso
- o null, NaN e undefined são falsos

## Symbols
- Identificadores únicos
- invoca ele como se tivesse invocando uma função

## Objetos
- Coleção dinâmica de pares chave/valor. Essas chaves/valores podem ser variáveis, funções, arrays ou outro objeto
- Pode ser criado chamando um "new Object" em uma variável, declarando a vaiável com duas chaves(notação literal), criando uma função construtora, com uma função factory, com um Object.create ou com um JSON.parse


