
# Conhecimento C++

Repositório dedicado ao estudo prático da linguagem C++, organizado em exercícios fundamentais, demonstrações de Programação Orientada a Objetos e miniaplicações desenvolvidas em console.

## Visão Geral

O projeto utiliza programas independentes para demonstrar conceitos utilizados no aprendizado de C++. Cada arquivo contém um exemplo executável ou uma pequena demonstração de uma característica da linguagem, permitindo estudar cada conceito separadamente.

O principal objetivo é consolidar conhecimentos sobre sintaxe, entrada e saída de dados, estruturas de dados, gerenciamento de memória, classes, encapsulamento, herança, polimorfismo e abstração.

## Objetivo do Projeto

- Praticar os fundamentos da linguagem C++.
- Demonstrar o funcionamento de vetores, matrizes e alocação dinâmica.
- Aplicar os principais pilares da Programação Orientada a Objetos.
- Organizar exemplos separados por nível de conhecimento.
- Desenvolver uma aplicação de linha de comando com operações de CRUD.
- Compor uma referência prática para consulta e revisão.

## Stack Tecnológica

| Tecnologia | Finalidade no projeto |
|---|---|
| C++ | Implementação dos exercícios e da aplicação principal |
| Biblioteca padrão `iostream` | Entrada e saída por terminal |
| Biblioteca padrão `string` | Manipulação de nomes e textos |
| Biblioteca padrão `vector` | Armazenamento dinâmico de tarefas |
| Biblioteca padrão `limits` | Controle e limpeza do buffer de entrada |
| Microsoft C++ Compiler | Geração dos arquivos `.exe` presentes no repositório |
| Git | Controle de versões |
| GitHub | Hospedagem e distribuição do código |
| GitHub `.gitattributes` | Normalização automática de arquivos de texto |

## Estrutura do Projeto

```text
Conhecimento-C-plus-plus/
├── .gitattributes
├── README.md
├── Aprendizado/
│   ├── Introducao/
│   │   ├── alocando_vetor.cpp
│   │   ├── alocar_matriz.cpp
│   │   ├── buffer.cpp
│   │   ├── escrevendo_na_tela.cpp
│   │   ├── imprimindo_valores.cpp
│   │   ├── lendo_valores_imprimindo.cpp
│   │   └── output/
│   │       └── Arquivos executáveis .exe
│   └── POO/
│       ├── cookie.cpp
│       ├── encapsulamento.cpp
│       ├── encapsulamento_this.cpp
│       ├── heranca.cpp
│       ├── classe_abstrata.cpp
│       ├── polimorfismo.cpp
│       ├── sobrecarga.cpp
│       ├── metodo_*.cpp
│       ├── ex001.cpp a ex009.cpp
│       ├── ex005_classe.h
│       ├── ex005_main.cpp
│       └── output/
│           └── Arquivos executáveis .exe
├── Estudo/
│   └── basico/
│       ├── inicio.c++
│       ├── matrizes.c++
│       ├── tabuada.c++
│       ├── vetores.c++
│       └── output/
│           └── Arquivos executáveis .exe
└── Mini-Projetos/
    ├── todo_list.cpp
    └── output/
        └── todo_list.exe
```

### Arquivos na raiz

- **`.gitattributes`**: configura a detecção automática de tipos textuais e normaliza os finais de linha.
- **`README.md`**: documentação principal do repositório.

### `Aprendizado/Introducao`

Contém exercícios relacionados aos primeiros conceitos da linguagem C++ e à manipulação direta de dados.

- `escrevendo_na_tela.cpp`: demonstra a impressão de texto no console.
- `imprimindo_valores.cpp`: apresenta a impressão de valores e tipos básicos.
- `lendo_valores_imprimindo.cpp`: combina leitura de dados e apresentação no terminal.
- `buffer.cpp`: demonstra o uso de `cin.getline` e a sincronização do buffer.
- `alocando_vetor.cpp`: demonstra acesso e manipulação dinâmica de vetores.
- `alocar_matriz.cpp`: solicita as dimensões ao usuário e cria uma matriz bidimensional com `new`.
- `output/`: reúne executáveis Windows gerados a partir dos exercícios desta pasta.

### `Aprendizado/POO`

Concentra os exemplos de Programação Orientada a Objetos.

- `objetos.cpp`: demonstra a criação de objetos.
- `metodo_sem_retorno.cpp` e `metodo_com_retorno.cpp`: diferenciam métodos que não retornam valor dos métodos que produzem um resultado.
- `metodo_construtor.cpp` e `metodo_construtor_parametro.cpp`: demonstram inicialização de objetos por meio de construtores.
- `encapsulamento.cpp` e `encapsulamento_this.cpp`: mostram o uso de atributos privados e métodos getters/setters.
- `heranca.cpp`: demonstra herança entre classes.
- `ex006.cpp`: implementa hierarquia de classes entre `Animal`, `Mamifero` e `Cachorro`.
- `polimorfismo.cpp`: demonstra classes derivadas com implementações específicas de `saudar`.
- `sobrecarga.cpp`: demonstra sobrecarga de métodos com quantidades diferentes de parâmetros.
- `classe_abstrata.cpp`: utiliza método virtual para estabelecer um contrato básico na classe `Funcionario`.
- `ex005_classe.h` e `ex005_main.cpp`: exemplificam a separação entre declaração de uma classe e seu uso em um arquivo principal.
- `ex001.cpp` a `ex009.cpp`: exercícios independentes que praticam conceitos específicos de POO.
- `output/`: contém executáveis relacionados aos exercícios desta área.

### `Estudo/basico`

Reúne exercícios básicos organizados em arquivos independentes.

- `inicio.c++`: coleta nome e idade e exibe os dados informados.
- `vetores.c++`: cria um `std::vector`, adiciona elementos, percorre o vetor e remove o último item.
- `matrizes.c++`: declara uma matriz estática bidimensional e percorre seus índices.
- `tabuada.c++`: solicita um número, calcula a tabuada de 1 a 10 e apresenta a soma dos resultados.
- `output/`: contém os executáveis Windows correspondentes aos exemplos.

A extensão `.c++` é válida para arquivos-fonte C++, embora seja menos comum que `.cpp`.

### `Mini-Projetos`

Contém a principal implementação prática do repositório.

- `todo_list.cpp`: programa interativo para gerenciamento de tarefas em memória.
- `output/todo_list.exe`: executável Windows produzido a partir do programa.

## Principais Implementações

### Lista de tarefas em console

**Objetivo**

Permitir que o usuário cadastre, visualize, atualize e exclua tarefas durante a execução do programa.

**Arquivos envolvidos**

- `Mini-Projetos/todo_list.cpp`
- `Mini-Projetos/output/todo_list.exe`

**Funcionamento técnico**

O projeto utiliza a classe `Todo`, cujo atributo privado `tarefas` é um `std::vector<std::string>`. Esse vetor funciona como armazenamento temporário na memória durante a execução.

O programa apresenta um menu por meio de `do...while` e executa uma operação conforme a opção digitada:

1. Solicita o nome da tarefa.
2. Valida se a string não está vazia.
3. Inclui o texto no vetor com `push_back`.
4. Exibe cada item com seu índice.
5. Permite atualizar ou remover uma tarefa.
6. Finaliza o programa pela opção 5.

**Operações disponíveis**

| Operação | Implementação |
|---|---|
| Cadastro | `cadastrarProduto` utiliza `push_back` |
| Listagem | `listarProdutos` percorre o vetor |
| Atualização | `atualizarProd` modifica uma posição existente |
| Exclusão | `deletarProd` utiliza `erase` |
| Navegação | `main` controla o menu e o fluxo do programa |

**Tratamento de entrada**

O código utiliza `cin.clear()` e `cin.ignore` para recuperar o fluxo após entradas inválidas. Isso evita que caracteres incorretos sejam interpretados repetidamente como novas opções do menu.

### Controle de acesso por encapsulamento

**Objetivo**

Demonstrar o isolamento de atributos de uma classe e o acesso controlado por métodos públicos.

**Arquivos envolvidos**

- `Aprendizado/POO/encapsulamento.cpp`
- `Aprendizado/POO/encapsulamento_this.cpp`
- `Aprendizado/POO/ex005_classe.h`

**Funcionamento técnico**

Os atributos são declarados como `private`, impedindo o acesso direto externo. Métodos getters leem os valores e setters permitem alterações controladas.

Em `encapsulamento_this.cpp`, a palavra-chave `this` diferencia o atributo da classe do parâmetro recebido pelo método.

O exemplo `ex005_classe.h` separa a declaração da classe `Celular` em um cabeçalho e a utiliza em `ex005_main.cpp`, demonstrando organização em múltiplos arquivos e reutilização por meio de `#include`.

### Herança e especialização

**Objetivo**

Demonstrar reutilização de comportamentos por meio de hierarquias de classes.

**Arquivos envolvidos**

- `Aprendizado/POO/heranca.cpp`
- `Aprendizado/POO/ex006.cpp`
- `Aprendizado/POO/ex007.cpp`
- `Aprendizado/POO/ex008.cpp`

**Funcionamento técnico**

Em `ex006.cpp`, `Mamifero` herda de `Animal`, enquanto `Cachorro` herda de `Mamifero`. Métodos protegidos permitem que classes derivadas reutilizem comportamentos definidos nas classes superiores.

A hierarquia demonstra:

- Especialização de propriedades.
- Reutilização de getters e setters.
- Inicialização encadeada por construtores.
- Uso de atributos privados em cada nível da hierarquia.
- Uso de métodos `protected` para comunicação entre classes relacionadas.

### Polimorfismo por sobrescrição

**Objetivo**

Permitir que objetos especializados implementem comportamentos diferentes para uma mesma operação.

**Arquivos envolvidos**

- `Aprendizado/POO/polimorfismo.cpp`
- `Aprendizado/POO/classe_abstrata.cpp`

**Funcionamento técnico**

Em `polimorfismo.cpp`, `Portugues`, `Ingles` e `Espanhol` implementam a operação `saudar` de formas distintas.

Em `classe_abstrata.cpp`, `Funcionario` declara `nomeCargo` como função virtual vazia e as classes derivadas `Seguranca` e `Medica` fornecem implementações próprias.

Esse exemplo cria uma estrutura comum na classe base e permite especialização nas classes derivadas.

### Sobrecarga de métodos

**Objetivo**

Permitir diferentes formas de invocação de uma operação com o mesmo nome.

**Arquivo envolvido**

- `Aprendizado/POO/sobrecarga.cpp`

**Funcionamento técnico**

A classe `Calculadora` possui dois métodos chamados `somar`. Um recebe dois parâmetros e outro recebe três.

O compilador escolhe a implementação correta com base na quantidade de argumentos fornecida.

### Vetores dinâmicos e matrizes

**Objetivo**

Demonstrar o armazenamento sequencial e a representação de dados bidimensionais.

**Arquivos envolvidos**

- `Estudo/basico/vetores.c++`
- `Estudo/basico/matrizes.c++`
- `Aprendizado/Introducao/alocando_vetor.cpp`
- `Aprendizado/Introducao/alocar_matriz.cpp`

**Funcionamento técnico**

Os exemplos com `std::vector` demonstram:

- Inserção com `push_back`.
- Remoção com `pop_back`.
- Acesso por índice.
- Percurso com `for` baseado em intervalo.

Os exemplos com matrizes demonstram tanto o uso de matrizes estáticas quanto a criação dinâmica de linhas e colunas por meio de ponteiros e `new`.

## Conhecimentos Técnicos Aplicados

### Linguagem C++

**Onde aparece**

Todos os arquivos-fonte do repositório.

**Aplicação**

Tipos primitivos, entrada e saída, strings, vetores, arrays, ponteiros, funções, classes e estruturas de controle.

**Benefício**

Permite compreender a sintaxe e os recursos fundamentais da linguagem em exemplos pequenos e independentes.

### Programação Orientada a Objetos

**Onde aparece**

Pasta `Aprendizado/POO`.

**Aplicação**

Criação de objetos, atributos, métodos, construtores, herança, encapsulamento e polimorfismo.

**Benefício**

Organiza o comportamento em entidades coerentes e demonstra reutilização entre diferentes classes.

### Encapsulamento

**Onde aparece**

`encapsulamento.cpp`, `encapsulamento_this.cpp`, `ex005_classe.h` e `ex006.cpp`.

**Aplicação**

Uso de membros privados e métodos getters/setters.

**Benefício**

Protege o estado interno e evita alterações diretas não controladas.

### Construtores

**Onde aparece**

Arquivos de POO que implementam classes como `Cachorro`, `Mamifero`, `Carro` e `Celular`.

**Aplicação**

Inicialização automática de atributos e execução de mensagens durante a criação do objeto.

**Benefício**

Garante que objetos possam iniciar em um estado definido.

### `this`

**Onde aparece**

`encapsulamento_this.cpp`, `heranca.cpp` e `ex006.cpp`.

**Aplicação**

Uso do ponteiro `this` para resolver conflitos entre atributos e parâmetros com o mesmo nome.

**Benefício**

Aumenta clareza e permite que o método altere diretamente o atributo correspondente.

### Herança

**Onde aparece**

`heranca.cpp`, `ex006.cpp` e outros exercícios numerados.

**Aplicação**

Classes derivadas estendem classes base públicas ou protegem comportamentos por meio de membros `protected`.

**Benefício**

Promove reutilização de código e representação hierárquica de especializações.

### Polimorfismo e métodos virtuais

**Onde aparece**

`polimorfismo.cpp` e `classe_abstrata.cpp`.

**Aplicação**

Classes derivadas implementam métodos com comportamentos próprios.

**Benefício**

Permite usar abstrações comuns para tipos especializados.

### Sobrecarga de métodos

**Onde aparece**

`sobrecarga.cpp`.

**Aplicação**

A classe `Calculadora` oferece versões de `somar` com assinaturas diferentes.

**Benefício**

Permite reutilizar um mesmo nome de operação para entradas relacionadas.

### Separação entre declaração e implementação

**Onde aparece**

`ex005_classe.h` e `ex005_main.cpp`.

**Aplicação**

A classe é declarada no arquivo de cabeçalho e utilizada no programa principal por meio de `#include`.

**Benefício**

Organiza a interface da classe e permite seu uso em diferentes arquivos.

### Vetores da biblioteca padrão

**Onde aparece**

`Estudo/basico/vetores.c++` e `Mini-Projetos/todo_list.cpp`.

**Aplicação**

Uso de `std::vector` para armazenamento dinâmico e operações de inserção, remoção e atualização.

**Benefício**

Reduz a necessidade de gerenciar manualmente tamanhos fixos.

### Matrizes

**Onde aparece**

`Estudo/basico/matrizes.c++` e `Aprendizado/Introducao/alocar_matriz.cpp`.

**Aplicação**

Representação bidimensional por arrays estáticos e alocação dinâmica.

**Benefício**

Permite representar dados organizados em linhas e colunas.

### Entrada e saída no terminal

**Onde aparece**

Praticamente todos os exercícios.

**Aplicação**

Uso de `std::cin`, `std::cout`, `getline` e manipuladores como `endl`.

**Benefício**

Possibilita interação direta e visualização imediata dos resultados.

### Validação básica de entrada

**Onde aparece**

`Mini-Projetos/todo_list.cpp` e exercícios com leitura de dados.

**Aplicação**

Uso de verificações para nomes vazios, índices inválidos e opções não numéricas.

**Benefício**

Diminui inconsistências causadas por entradas inválidas.

### Gerenciamento explícito de memória

**Onde aparece**

`Aprendizado/Introducao/alocar_matriz.cpp`.

**Aplicação**

Uso de `new` para criar linhas de uma matriz dinâmica.

**Benefício**

Demonstra o funcionamento da alocação em tempo de execução.

## Arquitetura e Organização

O repositório adota uma organização baseada em evolução didática:

- `Estudo/basico` apresenta conceitos iniciais.
- `Aprendizado/Introducao` introduz entrada e saída, vetores e memória dinâmica.
- `Aprendizado/POO` concentra conceitos de orientação a objetos.
- `Mini-Projetos` apresenta uma aplicação pequena que combina classe, vetor, fluxo de menu e validação.

Cada arquivo-fonte representa um exercício independente, exceto os arquivos `ex005_classe.h` e `ex005_main.cpp`, que demonstram integração por meio de inclusão de cabeçalho.

## Como Executar o Projeto

### Pré-requisitos

É necessário ter um compilador C++ compatível instalado, como:

- g++ em Linux ou macOS.
- MinGW-w64 no Windows.
- Microsoft Visual C++ Build Tools no Windows.

### Compilar e executar a lista de tarefas

Dentro da raiz do repositório:

```bash
g++ Mini-Projetos/todo_list.cpp -o todo_list
./todo_list
```

No Windows com o executável fornecido:

```bat
Mini-Projetos\output\todo_list.exe
```

### Compilar outros exemplos

Exemplo com `g++`:

```bash
g++ Aprendizado/POO/encapsulamento.cpp -o encapsulamento
./encapsulamento
```

Exemplo de execução de uma matriz:

```bash
g++ Aprendizado/Introducao/alocar_matriz.cpp -o alocar_matriz
./alocar_matriz
```

Para arquivos com extensão `.c++`:

```bash
g++ Estudo/basico/tabuada.c++ -o tabuada
./tabuada
```

Para o exercício dividido em cabeçalho e fonte:

```bash
g++ Aprendizado/POO/ex005_main.cpp -o ex005
./ex005
```

## Testes e Validações

A validação dos exemplos pode ser realizada por meio de:

- Execução direta dos programas.
- Verificação visual das saídas no terminal.
- Validação manual de entradas inválidas.
- Observação dos resultados produzidos pelas operações da lista de tarefas.

Exemplo de compilação com diagnósticos:

```bash
g++ -std=c++17 -Wall -Wextra -pedantic Mini-Projetos/todo_list.cpp -o todo_list
```

Exemplo para executar o programa compilado:

```bash
./todo_list
```

## Considerações Finais

Este repositório demonstra uma progressão prática no aprendizado de C++, desde entrada e saída até conceitos estruturados de POO. A principal aplicação prática é a lista de tarefas em console, que combina uma classe, encapsulamento, vetor da biblioteca padrão e controle de fluxo por menu.

O projeto evidencia conhecimentos fundamentais necessários para desenvolvimento em C++:

- Manipulação de dados.
- Controle de fluxo.
- Organização por classes.
- Criação e reutilização de objetos.
- Uso de herança e métodos especializados.
- Sobrescrição e sobrecarga de comportamentos.
- Alocação dinâmica.
- Validação de entradas no terminal.

## Diagnóstico da análise

- **Diretórios relevantes analisados:** 10, incluindo os quatro diretórios `output` com artefatos gerados.
- **Diretórios principais de implementação:** `Aprendizado/Introducao`, `Aprendizado/POO`, `Estudo/basico` e `Mini-Projetos`.
- **Principais tecnologias identificadas:** C++, `iostream`, `string`, `vector`, `limits`, Git e GitHub.
- **Principais conhecimentos evidenciados:** fundamentos da linguagem, vetores, matrizes, alocação dinâmica, classes, encapsulamento, construtores, `this`, herança, polimorfismo, métodos virtuais, sobrecarga e validação básica de entradas.
