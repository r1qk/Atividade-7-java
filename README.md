# Atividade da aula 7 de Java
Nome: Riquelme Santos da Mata  
Turma: CCPH2

## Documentação da atividade realizada na aula 7
A atividade é uma continuação da atividade 6, onde precisamos aplicar o conceito de polimorfismo no projeto pessoal.

### Repositório model
A classe Pet recebeu o método "emitirSom", retornando a mensagem "Nenhum nome foi digitado". Esse método também foi aplicado para as classes Gato e Cachorro, recebendo o marcador Override para sobrescrever o método "emitirSom", aplicando uma exclusividade para cada uma das classes.
```
// Classe Pet
public String emitirSom() {
    return "Nenhum som definido para animal genérico";
}

// Classe Cachorro
@Override
public String emitirSom() {
    return "Au Au!";
}

// Classe Gato
@Override
public String emitirSom() {
    return "Miau!";
}
```
Também foi utilizado o método "getDescricao" para descrever cada um dos registros utilizados no arquivo main.  
```
// Classe Pet
public String getDescricao() {
    return "Animal: " + this.nome + " | Idade: " + this.idade;
}

// Classe Cachorro
@Override
public String getDescricao() {
    return super.getDescricao() + " | Indoor: " + isCaoGuia();
}

// Classe Gato
@Override
public String getDescricao() {
    return super.getDescricao() + " | Indoor: " + isIndoor();
}
```
### Arquivo main
No arquivo main, é onde o código funciona. Criamos um objeto para a classe **Dono** e usamos esse objeto como atributo para as classes **Cachorro** e **Gato**, que foram adicionados dentro de uma lista *registros*.
```
// Criando lista
List<Pet> registros = new ArrayList<>();
// Registro 1
Dono ana = new Dono("Ana Silva", 21);
registros.add(new Cachorro("Mike", 10, ana, false));

// Registro 2
Dono lucas = new Dono("Lucas Coffers", 22);
registros.add(new Gato("Lumi", 3, lucas, true));
```
### Exibindo os resultados
![print_saida](resultado.png)

### Diagrama - ASTAH
![print_diagrama](diagrama7.png) 
### Pergunta de reflexão
"No nosso loop for (Veiculo veiculo : frota), a variável veiculo é do tipo genérico Veiculo. Se esquecêssemos de criar o método calcularAutonomia() lá na classe mãe Veiculo, nós conseguiríamos chamá-lo dentro do loop, mesmo sabendo que ele existe dentro do Carro e da Moto? Por que o contrato precisa existir na base da hierarquia?"

Resposta: Não. O método foi criado na classe mãe (Veiculo) e sobrescrito nas classes filhsa. Se o método não existe na classe mãe, então ele não foi sobrescrito, além de que esse método não existiria na classe mãe.
