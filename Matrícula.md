# Matrícula

O módulo de matrícula é responsável por agregar as funcionalidades de <br>
gestão de alunos, seu cadastro, edição e vinculação com uma turma da escola.

A página de matrícula se divide em 4 abas, elas estão definidas abaixo: 

* Dados básicos (informações como nome, data de nascimento e sexo)
* Filiação (informações do responsáveis e das filiações do aluno)
* Endereço e Documentos (informações de endereço e dados sociais do aluno)
* Matricula (informações do vinculo entre aluno e um turma)

Cada aba possui campos próprios e um EndPoint vinculado a ele, eles serão 
descritos a seguir.


## Dados básicos

Informações como nome, data de nascimento e sexo


### Tabela de campos

| Nome do campo      | Descriçao                                                  | Tipo    | Dados pre definidos | Regras                                                                             | Exemplo de valor   |
|--------------------|------------------------------------------------------------|---------|---------------------|------------------------------------------------------------------------------------|--------------------|
| Nome               | Nome do aluno                                              | Texto   | -                   | * Obrigatório;<br>* Min. 10 caracteres;<br>* Somente letras;<br><br>               | Pedro Santos Silva |
| Data de nascimento | Data de nascimento do aluno                                | Data    | -                   | * Obrigatório;<br>* data válida DD/MM/AAAA;<br>* Mascara de dados ##/##/####;      | 01/08/2020         |
| Cor/Raça           | Cor ou raça do aluno                                       | Seletor | Itens CorRaça       | * Obrigatório;<br>* Inteiro positivo;<br>* Existe na lista de itens CorRaça;       | 1                  |
| Sexo               | Sexo do aluno                                              | Seletor | Itens Sexo          | * Obrigatório;<br>* Inteiro positivo;<br>* Existe na lista de itens Sexo;          | 1                  |
| Nacionalidade      | Nacionalidade do aluno como no <br>documento de identidade | Seletor | Itens Nacionalidade | * Obrigatório;<br>* Inteiro positivo;<br>* Existe na lista de itens Nacionalidade; | 1                  |
| Filiaçao           | Tipo de filiaçao do aluno                                  | Seletor | Itens Filiação      | * Obrigatório;<br>* Inteiro positivo;<br>* Existe na lista de itens Filiação;      | 1                  |
| Restrição alimentar| Restrições alimentares dos alunos                          | Texto | -      |  Opcional     | Diabetes                  |



## Enumeradores

Lista com valores possíveis para seletores

### Itens de CorRaça

| **Texto**     | **Valor** |
|---------------|-----------|
| Não declarada | 1         |
| Branca        | 2         |
| Preta         | 3         |
| Parda         | 4         |
| Amarela       | 5         |
| Indígena      | 6         |

### Itens Sexo

| **Texto** | **Valor** |
|-----------|-----------|
| Masculino | 1         |
| Feminino  | 2         |

### Itens Nacionalidade

| **Texto**                                       | **Valor** |
|-------------------------------------------------|-----------|
| Brasileira                                      | 1         |
| Brasileira: Nascido no exterior ou Naturalizado | 2         |
| Estrangeira                                     | 3         |

### Itens Filiação

| **Texto**              | **Valor** |
|------------------------|-----------|
| Não declarado/Ignorado | 1         |
| Pai e/ou Mãe           | 2         |


