- Coleção dinâmica de pares chave/valor. Essas chaves/valores podem ser variáveis, funções, arrays ou até mesmo outro objeto
- Você pode criar um objeto chamando um new Object(object in js) em uma variável,declarando a variável com duas chaves(notação literal),criando sua propria função construtora,com uma função factory, com um Object.create e com um JSON.parse
- Você só tem o nível de visibilidade pública(quando coloca o this) e a visibilidade privada dentro de um bloco ou de uma função(independente de ser uma variável ou função dentro do objeto)
- Você pode criar e acessar propriedades do objeto com o nome do objeto.propiedade ou através de colchetes
- Uma convenção dos programadores de JS é colocar um underline”_” antes de colocar o nome da variável para indicar que ela vai ser privada
- Javascript não aceita sobrecarga de métodos
- Através do objeto Object você pode recuperar chaves do objeto, os valores, definir propriedades, prevenir alterações no objeto, permitir alterações apenas de propriedades existentes,entre outras coisas

### Get e Set
- Palavras reservadas no JS que você pode usar para definir as funções de get e set de um objeto. Você chama como se tivesse chamando o atributo normal, mas o JS vai chamar o método get com aquele nome(tanto para atribuições como para consulta do valor)

### Herança
- Herança baseada em protótipos
- O atributo prototype que está disponível em Object é diferente do "[[prototype]]" (conceito de protótipo) que um objeto aponta. Você acessa esse objeto pai dos objetos com o objeto.__proto__ (Ele representa o Object.prototype). Isso não acontece se você estiver criando com sua própria função construtora. O prototype só está disponível em funções
- No JS se uma função/objeto não conseguir encontrar uma variável no seu escopo, ela vai procurar no seu escopo externo .Com objetos, quando ele não encontra uma propriedade nele, ele vai procurar no seu super objeto que é o __proto__
- Você pode usar a palavra reservada super para referenciar o seu protótipo
- Você pode estabelecer a relação de herança substituindo o valor da propriedade __proto__ pelo objeto que você deseja que seja o super, e também por meio da função Object.setPrototypeOf
- Você pode passar como parâmetro para o Object.create a super classe que você deseja pro objeto que ele via retornar, e você pode passar como segundo parâmetro um objeto com os atributos que você deseja pro objeto retornado. Os atributos tem um objeto com as mesmas propriedade do objeto passado por parâmetro no Object.defineProperty
- As entries e as keys de um objeto não mostra as propriedades do super objeto, mas se você usar um in ele vai exibir
- Os objetos tem um método chamado hasOwnProperty que você passa por parâmetro uma string e ele vai retornar true ou false se o objeto tem aquela propriedade por ele mesmo sem ser herdada
- Quando você cria um objeto a partir de uma função construtora, o protótipo desse objeta aponta para o .prototype da função(NÃO Object.prototype), e o __proto__ da função aponta para Function.prototype por padrão. 
- O Function.prototype.__proto__ aponta para o Object.prototype
