# 🐘 Guia Completo de PHP — Básico, Orientação a Objetos, Web e MVC

Repositório unificado contendo anotações teóricas, guias de referência e códigos práticos desenvolvidos na faculdade (**2º Semestre de ADS — UNINOVE — 2026**) e em estudos complementares.

> 🔗 **Material complementar:** [Convenções de Nomenclatura (Camel, Pascal, Kebab e Snake Case) — Alura](https://www.alura.com.br/artigos/convencoes-nomenclatura-camel-pascal-kebab-snake-case?)

---

## 📑 Sumário

### Parte I: PHP Básico e Estruturas da Linguagem
- [1. Fundamentos, Sintaxe Básica, Entrada/Saída e Debug](#1-fundamentos-sintaxe-básica-entradasaída-e-debug)
- [2. Operadores (Aritméticos, Atribuição, Lógicos e Comparação)](#2-operadores-aritméticos-atribuição-lógicos-e-comparação)
- [3. Variáveis, Strings, Datas e Manipulação de Textos](#3-variáveis-strings-datas-e-manipulação-de-textos)
- [4. Estruturas Condicionais (`if / else` e `switch`)](#4-estruturas-condicionais-if--else-e-switch)
- [5. Estruturas de Repetição (Loops) e Incremento](#5-estruturas-de-repetição-loops-e-incremento)
- [6. Funções no PHP](#6-funções-no-php)
- [7. Vetores (Arrays Indexados, Associativos, Multidimensionais e de Objetos)](#7-vetores-arrays-indexados-associativos-multidimensionais-e-de-objetos)

### Parte II: Programação Orientada a Objetos (POO)
- [8. Classes, Objetos, Atributos e Métodos](#8-classes-objetos-atributos-e-métodos)
- [9. Métodos com Argumentos](#9-métodos-com-argumentos)
- [10. Encapsulamento (Getters e Setters)](#10-encapsulamento-getters-e-setters)
- [11. Método Construtor (`__construct`)](#11-método-construtor-__construct)
- [12. Herança (`extends`)](#12-herança-extends)
- [13. Modificadores de Acesso (`public`, `protected`, `private`)](#13-modificadores-de-acesso-public-protected-private)
- [14. Abstração (`abstract`)](#14-abstração-abstract)
- [15. Constantes (`const`), `self::` e `parent::`](#15-constantes-const-self-e-parent)
- [16. Métodos e Atributos Estáticos (`static`)](#16-métodos-e-atributos-estáticos-static)
- [17. Polimorfismo](#17-polimorfismo)
- [18. Interfaces (`interface` e `implements`)](#18-interfaces-interface-e-implements)
- [19. Namespaces (`namespace` e `use`)](#19-namespaces-namespace-e-use)
- [20. Referência e Clonagem de Objetos (`clone` e `__clone`)](#20-referência-e-clonagem-de-objetos-clone-e-__clone)
- [21. Tratamento de Exceções (`try`, `catch`, `throw`)](#21-tratamento-de-exceções-try-catch-throw)

### Parte III: Desenvolvimento Web, Arquitetura MVC e Banco de Dados
- [22. PHP na Web com HTML, Modularização e Superglobais](#22-php-na-web-com-html-modularização-e-superglobais)
- [23. Arquitetura MVC e Diagrama de Sequência](#23-arquitetura-mvc-e-diagrama-de-sequência)
- [24. Conectando PHP ao Banco de Dados (PDO + MVC)](#24-conectando-php-ao-banco-de-dados-pdo--mvc)
- [25. Rotas MVC, Formulários e Métodos GET vs. POST](#25-rotas-mvc-formulários-e-métodos-get-vs-post)
- [26. Boas Práticas Modernas e Design Patterns](#26-boas-práticas-modernas-e-design-patterns)

---

## 1. Fundamentos, Sintaxe Básica, Entrada/Saída e Debug

- **`<?php ?>`:** Delimitadores onde todo código PHP é escrito.
- **`$`:** Prefixo obrigatório antes de declarar ou usar qualquer variável.
- **`echo` / `print`:** Exibem informações no console ou tela.
- **`\n` e `PHP_EOL`:** Quebra de linha no terminal (`PHP_EOL` é recomendado por se adaptar ao sistema operacional: `\n` no Linux/Mac e `\r\n` no Windows).
- **`//` e `/* ... */`:** Comentários de uma linha e de múltiplas linhas.
- **Tipagem Dinâmica e Cast:** O PHP não exige declaração prévia de tipo, mas permite conversão explícita (*Cast*), como `(int)` e `(float)`.
- **Escopo:** Região do código onde uma variável existe e pode ser acessada.

### Entrada de Dados no Terminal (CLI)
- **`fgets(STDIN)`:** Lê uma linha digitada pelo usuário no terminal como `string` (inclui o `\n` do Enter; usa-se `trim()` para limpar espaços/quebras).
- **`readline("")`:** Lê uma linha do terminal de forma mais direta, exibindo o texto da pergunta na própria função.

    <?php
    // 1. Usando fgets(STDIN) com trim()
    echo "Digite seu nome: ";
    $nome = trim(fgets(STDIN));

    // 2. Usando readline() com Cast para inteiro
    $idade = (int) readline("Digite sua idade: ");

    echo "Olá, $nome! Você tem $idade anos." . PHP_EOL;
    ?>

### Funções de Inspeção e Debug
- **`var_dump($var)`:** Exibe o tipo de dado, tamanho e valor completo da variável, array ou objeto.
- **`print_r($var)`:** Exibe o conteúdo de arrays e objetos de forma mais legível para humanos.
- **`isset($var)`:** Verifica se a variável existe e **não** é `null`.
- **`empty($var)`:** Verifica se a variável está vazia (`""`, `0`, `null`, `false` ou `[]`).
- **`die()` / `exit()`:** Interrompe imediatamente a execução do script.

    <?php
    $dados = ["curso" => "ADS", "semestre" => 2];

    var_dump($dados); // Mostra tipos (string, int) e tamanhos
    print_r($dados);  // Mostra apenas chaves e valores

    if (isset($dados["curso"]) && !empty($dados["curso"])) {
        echo "Curso válido: " . $dados["curso"] . PHP_EOL;
    }
    ?>

---

## 2. Operadores (Aritméticos, Atribuição, Lógicos e Comparação)

### Lógicos e de Comparação

| Operador | Significado |
| :--- | :--- |
| `&&` | E (AND) |
| `\|\|` | OU (OR) |
| `!` | Negação (NOT) |
| `>` / `<` | Maior / Menor |
| `>=` / `<=` | Maior ou igual / Menor ou igual |
| `==` | Igual (compara apenas valor) |
| `===` | Idêntico (compara valor **e** tipo) |
| `!=` ou `<>` | Diferente |

### Aritméticos e Atribuição Composta

    <?php
    $valor = 10;
    $valor = $valor + 1;
    $valor++;    // Incremento de 1 em 1
    $valor += 1; // Atribuição composta

    $valor += 2; // Soma 2
    $valor -= 2; // Subtrai 2
    $valor *= 2; // Multiplica por 2
    $valor /= 2; // Divide por 2
    ?>

---

## 3. Variáveis, Strings, Datas e Manipulação de Textos

- **Aspas simples `'...'`:** Texto puro (string literal).
- **Aspas duplas `"..."`:** Interpreta variáveis diretamente dentro do texto.
- **Ponto (`.`):** Operador de concatenação de strings.
- **`number_format($valor, 2, ',', '.')`:** Formata casas decimais e separadores numéricos.
- **`DateTime`:** Classe nativa do PHP para trabalhar com datas e horas.

    <?php
    $valor = 10;
    echo "Valor: " . $valor . PHP_EOL;
    echo 'Aspas simples: texto puro ($valor não é interpretado)' . PHP_EOL;
    echo "Aspas duplas: interpreta variáveis como $valor" . PHP_EOL;
    echo number_format(10141500, 2, ',', '.') . PHP_EOL;
    ?>

### Principais Funções de Manipulação de Strings

| Função | O que faz | Exemplo | Resultado |
| :--- | :--- | :--- | :--- |
| `strlen($str)` | Conta o número de bytes/caracteres | `strlen("PHP")` | `3` |
| `trim($str)` | Remove espaços no início e no fim | `trim("  oi  ")` | `"oi"` |
| `strtoupper($str)` | Converte para MAIÚSCULAS | `strtoupper("ads")` | `"ADS"` |
| `strtolower($str)` | Converte para minúsculas | `strtolower("PHP")` | `"php"` |
| `str_replace($a, $b, $str)` | Substitui trechos de texto | `str_replace("a", "@", "casa")` | `"c@s@"` |
| `explode($sep, $str)` | Quebra uma string em um Array | `explode(",", "a,b,c")` | `["a", "b", "c"]` |
| `implode($sep, $arr)` | Junta um Array em uma string | `implode("-", ["a", "b"])` | `"a-b"` |

---

## 4. Estruturas Condicionais (`if / else` e `switch`)

### `if / else`

    <?php
    $media = 7.5;

    if ($media >= 7) {
        echo "Aprovado: " . $media . PHP_EOL;
    } else {
        echo "Aluno em recuperação" . PHP_EOL;
    }
    ?>

### `switch / case` (Ideal para opções fixas)

    <?php
    echo "Escolha a opção desejada: ";
    $opcao = fgets(STDIN);

    switch ($opcao) {
        case 1:
            echo "Você escolheu a opção de CADASTRAR" . PHP_EOL;
            break;
        case 2:
            echo "Você escolheu a opção de MOSTRAR" . PHP_EOL;
            break;
        case 3:
            echo "Você escolheu a opção de EXCLUIR" . PHP_EOL;
            break;
        case 4:
            echo "Você escolheu a opção de SAIR" . PHP_EOL;
            break;
        default:
            echo "OPÇÃO INVÁLIDA!!!" . PHP_EOL;
            break;
    }
    ?>

---

## 5. Estruturas de Repetição (Loops) e Incremento

- **`++$v` / `--$v`:** Pré-incremento / Pré-decremento (altera antes de usar o valor).
- **`$v++` / `$v--`:** Pós-incremento / Pós-decremento (usa o valor e altera depois).

    <?php
    // Loop FOR
    for ($i = 0; $i <= 10; $i++) {
        echo "Valor da variável i = " . $i . PHP_EOL;
    }

    // Loop WHILE
    $valor = 25;
    $minimoValor = 10;
    while ($valor >= $minimoValor) {
        echo "Valor = " . --$valor . " | Mínimo valor = " . $minimoValor . PHP_EOL;
    }

    // Loop DO-WHILE (executa ao menos 1 vez antes de testar a condição)
    $i = 0;
    do {
        echo "Valor da variável i = " . $i . PHP_EOL;
        $i++;
    } while ($i <= 10);
    ?>

---

## 6. Funções no PHP

    <?php
    function saudacao($nome) {
        return "Olá, " . $nome . PHP_EOL;
    }

    echo saudacao("Artur");
    ?>

---

## 7. Vetores (Arrays Indexados, Associativos, Multidimensionais e de Objetos)

- Usamos arrays para guardar múltiplas informações em uma única variável.
- **`for` vs. `foreach`:**
  - **`for`:** Permite controlar e acessar índices/posições específicas.
  - **`foreach`:** Percorre todos os elementos do array automaticamente, um por um, com escrita mais limpa.

### Principais Funções de Arrays

| Função | O que faz | Exemplo |
| :--- | :--- | :--- |
| `count($arr)` | Retorna a quantidade de itens do array | `count([10, 20, 30])` $\rightarrow$ `3` |
| `array_push($arr, $val)` | Adiciona um item no final do array | `array_push($lista, "Uva")` |
| `array_pop($arr)` | Remove e retorna o último item | `array_pop($lista)` |
| `in_array($val, $arr)` | Verifica se um valor existe no array | `in_array("Arroz", $produtos)` |
| `array_key_exists($k, $arr)` | Verifica se uma chave existe no array | `array_key_exists("nome", $user)` |
| `sort($arr)` / `rsort($arr)` | Ordena valores (crescente / decrescente) | `sort($numeros)` |

### 1. Array Indexado (`for` e `foreach`)

    <?php
    $temperaturas = [15, 20, 18, 22, 30, 27, 24];
    $temperaturas[4] = 40;

    // Percorrendo com FOR
    for ($i = 0; $i < count($temperaturas); $i++) {
        echo "Dia " . ($i + 1) . ": " . $temperaturas[$i] . PHP_EOL;
    }

    // Percorrendo com FOREACH
    foreach ($temperaturas as $temperatura) {
        echo "Temperatura: " . $temperatura . PHP_EOL;
    }
    ?>

### 2. Array Associativo (`Chave => Valor`)

    <?php
    $temperaturas = [
        "domingo" => 20,
        "segunda" => 35,
        "terça"   => 30,
        "quarta"  => 26,
        "quinta"  => 20,
        "sexta"   => 28,
        "sabado"  => 32
    ];

    echo "Domingo: " . $temperaturas["domingo"] . PHP_EOL;
    echo "Segunda: " . $temperaturas["segunda"] . PHP_EOL;
    ?>

### 3. Array Multidimensional Associativo

    <?php
    $produtos = [
        ["Nome" => "Arroz",    "Quantidade" => 30],
        ["Nome" => "Feijão",   "Quantidade" => 15],
        ["Nome" => "Macarrão", "Quantidade" => 10]
    ];

    foreach ($produtos as $p) {
        echo "Nome do Produto: " . $p["Nome"] . PHP_EOL;
        echo "Quantidade: " . $p["Quantidade"] . PHP_EOL . PHP_EOL;
    }
    ?>

### 4. Vetores de Objetos

    <?php
    class ProdutoItem {
        private $nome;
        private $quantidade;

        public function __construct($nome, $quantidade) {
            $this->nome = $nome;
            $this->quantidade = $quantidade;
        }

        public function getNome() { return $this->nome; }
        public function getQuantidade() { return $this->quantidade; }
    }

    $produtos = [
        new ProdutoItem("Arroz", 10),
        new ProdutoItem("Feijão", 20),
        new ProdutoItem("Macarrão", 1),
        new ProdutoItem("Batata", 30),
    ];

    foreach ($produtos as $p) {
        echo "Nome do Produto: " . $p->getNome() . PHP_EOL;
        echo "Quantidade: " . $p->getQuantidade() . PHP_EOL . PHP_EOL;
    }
    ?>

---

## 8. Classes, Objetos, Atributos e Métodos

- **Classe (`class`):** O molde que define a estrutura e comportamento do objeto.
- **Objeto:** Instância da classe criada com `new` que armazena dados na memória.
- **Atributos (Propriedades):** Características da classe (declarados primeiro por boa prática).
- **Métodos:** Ações da classe.
- **`$this->`:** Acessa atributos e métodos da própria classe internamente. Fora da classe, usa-se `$objeto->`.
- **`include` / `require`:** Importam arquivos externos (ex.: `include "Carro.php";`).

### Arquivo `Carro.php`

    <?php
    class Carro {
        // Propriedades ou Atributos
        public $marca;
        public $modelo;
        public $cor;
        public $km;
        public $capacidadeTanque = 50;
        public $kmPorLitro = 12;

        // Método
        public function calcularKm() {
            return $this->capacidadeTanque * $this->kmPorLitro;
        }
    }
    ?>

### Arquivo `index.php`

    <?php
    include "Carro.php";

    $novoCarro = new Carro();
    $novoCarro->marca = "VW";
    $novoCarro->modelo = "Fox";
    $novoCarro->cor = "Azul";
    $novoCarro->km = 95560;

    echo "Marca: " . $novoCarro->marca . PHP_EOL;
    echo "Modelo: " . $novoCarro->modelo . PHP_EOL;
    echo "Cor: " . $novoCarro->cor . PHP_EOL;
    echo "Km: " . $novoCarro->km . PHP_EOL;
    echo "Autonomia (Rodagem): " . $novoCarro->calcularKm() . " km" . PHP_EOL;
    ?>

### Exemplo 2: Classe `Pessoa` (Condicionais dentro de Métodos)

    <?php
    class Pessoa {
        public $nome;
        public $idade;

        public function falar() {
            echo $this->nome . " de " . $this->idade . " anos acabou de falar." . PHP_EOL;
        }

        public function idadeVoto() {
            if ($this->idade >= 18) {
                return "Pode votar";
            } else {
                return "Não pode votar";
            }
        }
    }

    $artur = new Pessoa();
    $artur->nome = "Artur M Alves";
    $artur->idade = 25;
    $artur->falar();
    echo "Pode votar? " . $artur->idadeVoto() . PHP_EOL;
    ?>

---

## 9. Métodos com Argumentos

- Recebem parâmetros entre parênteses `($argumento)` que existem apenas dentro do escopo daquele método.

    <?php
    class ProdutoDesconto {
        public $preco = 100;
        public $valorComDesconto;

        // Valida desconto entre 0% e 4%
        public function calcularDesconto($percentualDescontoVendedor) {
            if ($percentualDescontoVendedor < 0) {
                $percentualDescontoVendedor = 0;
            } elseif ($percentualDescontoVendedor > 4) {
                $percentualDescontoVendedor = 4;
            }

            $desconto = $this->preco * ($percentualDescontoVendedor / 100);
            $this->valorComDesconto = $this->preco - $desconto;

            return $desconto;
        }
    }
    ?>

---

## 10. Encapsulamento (Getters e Setters)

- **Regra geral:** Os atributos da classe devem ser `private` para proteger os dados.
- **Setters (`set`):** Atribuem valores aos atributos privados (recebem parâmetros e podem validar dados, ex.: `filter_var()`).
- **Getters (`get`):** Retornam os valores dos atributos privados.

    <?php
    class Login {
        private $email;
        private $senha;

        public function getEmail() {
            return $this->email;
        }

        public function setEmail($e) {
            $this->email = $e;
        }

        public function getSenha() {
            return $this->senha;
        }

        public function setSenha($s) {
            $this->senha = $s;
        }
    }

    $logar = new Login();
    $logar->setEmail("teste@teste.com");
    $logar->setSenha("123456");

    echo $logar->getEmail() . PHP_EOL;
    echo $logar->getSenha() . PHP_EOL;
    ?>

---

## 11. Método Construtor (`__construct`)

- Executado automaticamente no momento em que a classe é instanciada com `new`.
- Permite inicializar atributos e chamar métodos internos logo na criação do objeto.

    <?php
    class LoginConstrutor {
        private $email;
        private $senha;
        private $nome;

        public function __construct($email, $senha, $nome) {
            $this->nome = $nome;
            $this->setEmail($email);
            $this->setSenha($senha);
        }

        public function getEmail() { return $this->email; }
        public function setEmail($e) { $this->email = $e; }

        public function getSenha() { return $this->senha; }
        public function setSenha($s) { $this->senha = $s; }

        public function getNome() { return $this->nome; }

        public function logar() {
            echo "Logado com sucesso!" . PHP_EOL;
        }
    }

    $logar = new LoginConstrutor("teste@teste.com", "123456", "Artur M");
    $logar->logar();
    echo $logar->getNome() . PHP_EOL;
    ?>

---

## 12. Herança (`extends`)

- Permite que classes filhas herdem atributos e métodos de uma **classe pai** genérica usando `extends`, reaproveitando código.

### Exemplo 1: `Veiculo`, `Carro` e `Moto`

    <?php
    class Veiculo {
        public $modelo;
        public $cor;
        public $ano;

        public function andar() {
            echo "Andou" . PHP_EOL;
        }

        public function parar() {
            echo "Parou" . PHP_EOL;
        }
    }

    class CarroVeiculo extends Veiculo {
        public function ligarLimpador() {
            echo "Limpando em 3, 2, 1" . PHP_EOL;
        }
    }

    class Moto extends Veiculo {
        public function darGrau() {
            echo "Dando grau em 3, 2, 1" . PHP_EOL;
        }
    }

    $carro = new CarroVeiculo();
    $carro->modelo = "Gol";
    $carro->cor = "Vermelho";
    $carro->ano = 2018;
    $carro->andar();
    $carro->ligarLimpador();
    ?>

### Exemplo 2: Hierarquia Corporativa (`Funcionario`, `Vendedor`, `VendedorNivel1/2/3` e `Gerente`)

    <?php
    class Funcionario {
        private $matricula;
        private $nome;
        private $salarioBruto;

        public function calcularBonificacao() {
            return $this->salarioBruto * 0.05;
        }

        public function getMatricula() { return $this->matricula; }
        public function getNome() { return $this->nome; }
        public function getSalarioBruto() { return $this->salarioBruto; }

        public function setMatricula($matricula) { $this->matricula = $matricula; }
        public function setNome($nome) { $this->nome = $nome; }
        public function setSalarioBruto($salarioBruto) { $this->salarioBruto = $salarioBruto; }
    }

    class Vendedor extends Funcionario {
        public function calcularComissao() {
            return 100000 * 0.006;
        }
    }

    class VendedorNivel1 extends Vendedor {
        public function calcularComissao() {
            return 100000 * 0.01;
        }
    }

    class VendedorNivel2 extends Vendedor {
        public function calcularComissao() {
            return 100000 * 0.006;
        }
    }

    class VendedorNivel3 extends Vendedor {
        public function calcularComissao() {
            return 100000 * 0.004;
        }
    }

    class Gerente extends Vendedor {
        public function calcularComissao() {
            return 300000 * 0.005;
        }

        public function calcularBonificacao() {
            return parent::calcularBonificacao() + 500;
        }
    }

    // Execução e teste das classes
    $func = new Funcionario();
    $func->setMatricula(1010);
    $func->setNome("Pedro");
    $func->setSalarioBruto(3000);

    echo "*********** " . get_class($func) . " **************" . PHP_EOL;
    echo "Nome: " . $func->getNome() . " | Bonificação (5%): " . $func->calcularBonificacao() . PHP_EOL;

    $vendedor1 = new VendedorNivel1();
    $vendedor1->setMatricula(2020);
    $vendedor1->setNome("Francisca");
    $vendedor1->setSalarioBruto(3000);

    echo "*********** " . get_class($vendedor1) . " **************" . PHP_EOL;
    echo "Nome: " . $vendedor1->getNome() . " | Comissão: " . $vendedor1->calcularComissao() . PHP_EOL;

    $gerente = new Gerente();
    $gerente->setMatricula(2023);
    $gerente->setNome("Sandra");
    $gerente->setSalarioBruto(6500);

    echo "*********** " . get_class($gerente) . " **************" . PHP_EOL;
    echo "Nome: " . $gerente->getNome() . " | Bonificação (5% + 500): " . $gerente->calcularBonificacao() . PHP_EOL;
    ?>

---

## 13. Modificadores de Acesso (`public`, `protected`, `private`)

- **`public`:** Acessível de qualquer lugar (dentro da classe, nas classes filhas e fora da classe via objeto).
- **`protected`:** Acessível dentro da própria classe e por todas as classes filhas (herança). Fora delas, apenas via *getters* e *setters*.
- **`private`:** Visível **somente** dentro da classe que o declarou (nem as classes filhas têm acesso direto).

    <?php
    class VeiculoAcesso {
        protected $modelo;

        private function andar() {
            echo "Andou" . PHP_EOL;
        }

        public function mostrarAcao() {
            $this->andar();
        }
    }

    class CarroAcesso extends VeiculoAcesso {
        public function setModelo($m) {
            $this->modelo = $m; // Permitido porque $modelo é protected
        }

        public function getModelo() {
            return $this->modelo;
        }
    }

    $carro = new CarroAcesso();
    $carro->setModelo("Hilux");
    echo $carro->getModelo() . PHP_EOL;
    $carro->mostrarAcao();
    ?>

---

## 14. Abstração (`abstract`)

- Uma **classe abstrata** (`abstract class`) serve apenas como modelo base e **não pode ser instanciada diretamente** com `new`.
- **Métodos abstratos** (`abstract protected function ...`) obrigam todas as classes filhas a implementarem aqueles métodos.

    <?php
    abstract class Banco {
        protected $saldo;
        protected $limiteSaque;
        protected $juros;

        abstract protected function sacar($s);
        abstract protected function depositar($d);
    }

    class Itau extends Banco {
        public function sacar($s) {
            $this->saldo -= $s;
            echo "Sacou: " . $s . PHP_EOL;
        }

        public function depositar($d) {
            $this->saldo += $d;
            echo "Depositou: " . $d . PHP_EOL;
        }
    }

    class Bradesco extends Banco {
        public function sacar($s) {
            $this->saldo -= $s;
        }

        public function depositar($d) {
            $this->saldo += $d;
        }
    }
    ?>

---

## 15. Constantes (`const`), `self::` e `parent::`

- **`const`:** Define valores fixos dentro da classe.
- **`self::`:** Acessa constantes ou membros estáticos da **própria classe**.
- **`parent::`:** Acessa constantes ou métodos da **classe pai** (mesmo quando sobrescritos na classe filha).

    <?php
    class PessoaConst {
        const nome = "Artur";

        public function exibirNome() {
            echo self::nome . PHP_EOL; // Imprime "Artur"
        }
    }

    class ArturConst extends PessoaConst {
        const nome = "Alves";

        public function exibirNome() {
            echo parent::nome . PHP_EOL; // Referencia a constante da classe pai ("Artur")
        }
    }

    $artur = new ArturConst();
    $artur->exibirNome();
    ?>

---

## 16. Métodos e Atributos Estáticos (`static`)

- Membros `static` pertencem à **classe** (não ao objeto individual) e são compartilhados entre todas as instâncias.
- Acessados diretamente pela classe usando o **Operador de Resolução de Escopo (`::`)**, sem necessidade de `new`.

### Exemplo 1: Login Estático

    <?php
    class LoginEstatico {
        public static $user;

        public static function verificaLogin() {
            echo "O usuário " . self::$user . " está logado!" . PHP_EOL;
        }
    }

    LoginEstatico::$user = "admin";
    LoginEstatico::verificaLogin();
    ?>

### Exemplo 2: Contador de Instâncias (`Carro::getQtCarros()`)

    <?php
    class CarroContador {
        private $marca;
        private $modelo;
        private $cor;
        private static $qtCarros; // Compartilhado entre todos os objetos

        public function __construct($marca, $modelo, $cor) {
            $this->marca = $marca;
            $this->modelo = $modelo;
            $this->cor = $cor;
            self::$qtCarros++;
        }

        public function getMarca() { return $this->marca; }
        public function getModelo() { return $this->modelo; }
        public function getCor() { return $this->cor; }

        public static function getQtCarros() {
            return self::$qtCarros;
        }

        public function mostrarDados() {
            echo "Marca: " . $this->getMarca() . " | Modelo: " . $this->getModelo() . " | Cor: " . $this->getCor() . PHP_EOL;
        }
    }

    $c1 = new CarroContador("VW", "Fox", "Azul");
    $c2 = new CarroContador("Chevrolet", "Onix", "Preto");
    $c3 = new CarroContador("Fiat", "Palio", "Prata");

    echo "Quantidade de Carros criados: " . CarroContador::getQtCarros() . PHP_EOL;
    ?>

---

## 17. Polimorfismo

- Ocorre quando uma classe filha reescreve/sobrescreve um método herdado da classe pai para alterar seu comportamento.

    <?php
    class Animal {
        public function andar() {
            echo "O animal andou" . PHP_EOL;
        }

        public function correr() {
            echo "O animal correu" . PHP_EOL;
        }
    }

    class Cavalo extends Animal {
        // Reescrevendo o método andar()
        public function andar() {
            $this->correr();
        }
    }

    $animal = new Cavalo();
    $animal->andar(); // Executa o método sobrescrito na classe Cavalo
    ?>

---

## 18. Interfaces (`interface` e `implements`)

- Define um **contrato** com assinaturas de métodos públicos (sem corpo `{}`).
- Classes que utilizam a interface usam **`implements`** e são obrigadas a implementar todos os métodos definidos nela com os mesmos parâmetros.

### Exemplo 1: Interface `Crud`

    <?php
    interface Crud {
        public function create($data);
        public function read();
        public function update();
        public function delete();
    }

    class Noticias implements Crud {
        public function create($data) { /* Lógica de criação */ }
        public function read() { /* Lógica de leitura */ }
        public function update() { /* Lógica de atualização */ }
        public function delete() { /* Lógica de exclusão */ }
    }
    ?>

### Exemplo 2: Interface `Notificacao` Aplicada à Hierarquia

    <?php
    interface Notificacao {
        public function enviarNotificacao($mensagem);
    }

    class GerenteNotificavel extends Vendedor implements Notificacao {
        public function calcularComissao() {
            return 300000 * 0.005;
        }

        public function calcularBonificacao() {
            return parent::calcularBonificacao() + 500;
        }

        public function enviarNotificacao($mensagem) {
            echo "Enviando email: " . $mensagem . PHP_EOL;
        }
    }
    ?>

---

## 19. Namespaces (`namespace` e `use`)

- Evitam conflitos de nomes quando duas classes possuem o mesmo nome em arquivos/pastas diferentes.
- Usa-se `namespace` no topo do arquivo e `use` (com ou sem apelido `as`) ou o caminho completo (`\namespace\Classe`) para instanciar.

### Arquivo `fornecedor1/Produto.php`

    <?php
    namespace fornecedor_principal;

    class Produto {
        public function mostrarDetalhes() {
            echo "Detalhes do Produto do Fornecedor 1";
        }
    }
    ?>

### Arquivo `fornecedor2/Produto.php`

    <?php
    namespace fornecedor_secundario;

    class Produto {
        public function mostrarDetalhes() {
            echo "Detalhes do Produto do Fornecedor 2";
        }
    }
    ?>

### Arquivo `index.php`

    <?php
    require_once "fornecedor1/Produto.php";
    require_once "fornecedor2/Produto.php";

    use fornecedor_principal\Produto;
    use fornecedor_secundario\Produto as ProdutoSecundario;

    // Forma 1: Usando o "use" direto
    $produto1 = new Produto();
    $produto1->mostrarDetalhes();

    echo "<br>";

    // Forma 2: Usando apelido (as) ou caminho completo (\fornecedor_secundario\Produto)
    $produto2 = new ProdutoSecundario();
    $produto2->mostrarDetalhes();
    ?>

---

## 20. Referência e Clonagem de Objetos (`clone` e `__clone`)

- **Referência (`$b = $a`):** Ambos apontam para o mesmo objeto na memória; alterar um altera o outro.
- **Clonagem (`$b = clone $a`):** Cria uma cópia independente na memória e dispara automaticamente o método mágico `__clone()`.

    <?php
    class PessoaClone {
        public $idade;

        public function __clone() {
            echo "Clonagem de objetos realizada!" . PHP_EOL;
        }
    }

    $pessoa = new PessoaClone();
    $pessoa->idade = 25;

    $pessoa2 = clone $pessoa;
    $pessoa2->idade = 35;

    echo $pessoa->idade . PHP_EOL;  // Imprime 25
    echo $pessoa2->idade . PHP_EOL; // Imprime 35
    ?>

---

## 21. Tratamento de Exceções (`try`, `catch`, `throw`)

- **`throw new Exception($msg, $cod)`:** Lança uma exceção quando ocorre um erro ou regra inválida.
- **`try { ... } catch (Exception $e) { ... }`:** Captura e trata a exceção, permitindo ler `getMessage()`, `getCode()`, `getLine()` e `getFile()`.

    <?php
    class Newsletter {
        public function cadastrarEmail($email) {
            if (!filter_var($email, FILTER_VALIDATE_EMAIL)) {
                throw new Exception("Este email é inválido!", 1);
            } else {
                echo "Email cadastrado com sucesso!" . PHP_EOL;
            }
        }
    }

    $newsletter = new Newsletter();

    try {
        $newsletter->cadastrarEmail("contato@");
    } catch (Exception $e) {
        echo "Mensagem: " . $e->getMessage() . PHP_EOL;
        echo "Código: " . $e->getCode() . PHP_EOL;
        echo "Linha: " . $e->getLine() . PHP_EOL;
        echo "Arquivo: " . $e->getFile() . PHP_EOL;
    }
    ?>

---

## 22. PHP na Web com HTML, Modularização e Superglobais

> **Ambiente Local (VS Code + XAMPP):**  
> 1. Ligue o módulo **Apache** no painel do XAMPP.  
> 2. Salve os arquivos na pasta `htdocs` e acesse via `http://localhost/nome_do_arquivo.php`.  
> 3. Todo arquivo que mistura HTML e PHP precisa ter extensão `.php`.  
> 4. No navegador, `PHP_EOL` não quebra linha visualmente — utilize a tag HTML `"<br>"`.

### Superglobais Web
- **`$_GET`:** Captura parâmetros enviados pela URL (ex.: `index.php?acao=listar` $\rightarrow$ `$_GET['acao']`).
- **`$_POST`:** Captura dados enviados de forma oculta por formulários HTML (`method="POST"`).
- **`$_SESSION`:** Armazena dados do usuário entre várias páginas (ex.: login/carrinho de compras, exige `session_start()` no topo).

### Modularização com `include` (`header.php`, `footer.php` e `index.php`)

**`header.php`:**

    <!DOCTYPE html>
    <html lang="pt-br">
    <head>
        <meta charset="UTF-8">
        <meta name="viewport" content="width=device-width, initial-scale=1.0">
        <title>PHP na Web</title>
    </head>
    <body>

**`footer.php`:**

    </body>
    </html>

**`index.php`:**

    <?php include "header.php"; ?>
    <h1>Uninove - Universidade Nove De Julho</h1>

    <?php 
        echo "<h2>Hoje estamos estudando PHP na Web</h2><br>";

        $idade = 18;
        if ($idade >= 18) {
            echo "Pode votar<br>";
        } else {
            echo "Não pode votar<br>";
        }

        for ($i = 0; $i <= 10; $i++) {
            echo "Valor da variável i: " . $i . "<br>";
        }
    ?>
    <?php include "footer.php"; ?>

---

## 23. Arquitetura MVC e Diagrama de Sequência

A arquitetura **MVC** divide a aplicação em três camadas de responsabilidade para facilitar a manutenção:
- **Model (Modelo):** Regras de negócio e comunicação com o Banco de Dados.
- **View (Visão):** Interface visual apresentada ao usuário (Front-end / HTML).
- **Controller (Controlador):** Intermedia as requisições entre a View e o Model (Back-end).

### Estrutura de Pastas

    projeto/
    ├── index.php
    ├── controller/
    │   └── ProdutoController.php
    ├── model/
    │   └── Produto.php
    └── view/
        ├── listadeprodutos.php
        └── cadastroproduto.php

### Fluxo MVC (Diagrama de Sequência)

> **Nota para o GitHub:** Certifique-se de que o arquivo `DiagramaDeSequencia.png` esteja na mesma pasta raiz deste `README.md`.

![Diagrama de Sequência](DiagramaDeSequencia.png)

    sequenceDiagram
        actor Usuario
        participant Index as index.php
        participant Controller as ProdutoController
        participant Model as Produto (Model)
        participant DB as Banco de Dados (MySQL)
        participant View as listadeprodutos.php (View)

        Usuario->>Index: Acessa a página
        Index->>Controller: listarProdutos()
        Controller->>Model: buscarTodosProdutos()
        Model->>DB: SELECT * FROM Produtotb
        DB-->>Model: Retorna registros
        Model-->>Controller: Array associativo ($produtos)
        Controller->>View: include view com $produtos
        View-->>Usuario: Renderiza tabela HTML

---

## 24. Conectando PHP ao Banco de Dados (PDO + MVC)

- **`PDO` (*PHP Data Objects*):** Classe nativa do PHP responsável pela conexão segura com bancos de dados.
- **`Statement`:** Objeto que armazena a instrução SQL executada e permite extrair os registros com `fetchAll(PDO::FETCH_ASSOC)`.

### 1. Script SQL (`Produtodb`)

    CREATE DATABASE Produtodb; 
    USE Produtodb;

    CREATE TABLE Produtotb (
        codigo INT PRIMARY KEY AUTO_INCREMENT,
        produto VARCHAR(30),
        preco_unitario FLOAT
    );

    INSERT INTO Produtotb (produto, preco_unitario) VALUES ('Arroz', 5);
    INSERT INTO Produtotb (produto, preco_unitario) VALUES ('Feijão', 7);
    INSERT INTO Produtotb (produto, preco_unitario) VALUES ('Óleo', 8);
    INSERT INTO Produtotb (produto, preco_unitario) VALUES ('Macarrão', 4);

### 2. Camada Model (`model/Produto.php`)

    <?php
    namespace model;

    use \PDO;

    class Produto {
        private $codigo;
        private $produto;
        private $precoUnitario;

        public function __construct($codigo, $produto, $precoUnitario) {
            $this->codigo = $codigo;
            $this->produto = $produto;
            $this->precoUnitario = $precoUnitario;
        }

        public function getCodigo() { return $this->codigo; }
        public function getProduto() { return $this->produto; }
        public function getPrecoUnitario() { return $this->precoUnitario; }

        public function buscarTodosProdutos() {
            // Conexão com o Banco de Dados MySQL
            $pdo = new PDO('mysql:host=localhost;dbname=produtodb', 'root', 'uninove');

            // Executa a consulta e retorna um array associativo para o Controller
            $statement = $pdo->query('SELECT * FROM Produtotb');
            return $statement->fetchAll(PDO::FETCH_ASSOC);
        }
    }
    ?>

### 3. Camada View (`view/listadeprodutos.php`)

    <!DOCTYPE html>
    <html lang="pt-br">
    <head>
        <meta charset="UTF-8">
        <meta name="viewport" content="width=device-width, initial-scale=1.0">
        <title>Lista de Produtos</title>
    </head>
    <body>
        <h1>Lista de Produtos</h1>

        <a href="index.php?acao=paginacadastrar"><button>Cadastrar Produto</button></a><br><br>

        <table border="1" style="width: 50%;">
            <thead>
                <tr style="background-color: black; color: white;">
                    <th>Código</th>
                    <th>Produto</th>
                    <th>Preço Unitário</th>
                    <th colspan="2">Ação</th> <!-- Mescla 2 colunas sob o título "Ação" -->
                </tr>
            </thead>
            <tbody>
                <?php foreach ($produtos as $produto): ?>
                <tr>
                    <td><?php echo $produto['codigo']; ?></td>
                    <td><?php echo $produto['produto']; ?></td>
                    <td><?php echo "R$ " . number_format($produto['preco_unitario'], 2, ',', '.'); ?></td>
                    <td><a href="#">ALTERAR</a></td>
                    <td><a href="#">EXCLUIR</a></td>
                </tr> 
                <?php endforeach; ?> 
            </tbody>
        </table>
    </body>
    </html>

---

## 25. Rotas MVC, Formulários e Métodos GET vs. POST

- **`GET` (Padrão do `<form>`):** Envia os dados pela barra de endereço (URL) no formato `chave=valor` (ex.: `index.php?acao=paginacadastrar`). Ideal para navegação e buscas, mas **expõe** os dados na URL.
- **`POST`:** Envia os dados no corpo da requisição HTTP, sem exibi-los na URL. Obrigatório em formulários de cadastro, login e senhas.
- **`<input type="hidden">`:** Campo oculto que envia um parâmetro de controle junto com o formulário (`name="acao" value="cadastrar"`).
- **`__DIR__`:** Constante mágica que retorna o caminho absoluto da pasta atual do arquivo (`/../` volta um nível de diretório).

### 1. Roteamento no `index.php`

    <?php 
    require_once "controller/ProdutoController.php";

    $controller = new ProdutoController();

    if (isset($_GET['acao']) && $_GET['acao'] === 'paginacadastrar') {
        $controller->mostrarPaginaCadastro();
    } else if (isset($_POST['acao']) && $_POST['acao'] === 'cadastrar') {
        $controller->cadastrar();
    } else {
        $controller->listarProdutos();
    }
    ?>

### 2. Camada Controller (`controller/ProdutoController.php`)

    <?php
    require_once "model/Produto.php";

    use \model\Produto;

    class ProdutoController {

        public function listarProdutos() {
            $produto = new Produto(null, null, null);
            $produtos = $produto->buscarTodosProdutos();

            include "view/listadeprodutos.php";
        }

        public function mostrarPaginaCadastro() {
            include __DIR__ . "/../view/cadastroproduto.php";
        }

        public function cadastrar() {
            $codigo = $_POST['txtcodigo'] ?? null;
            $nome = $_POST['txtproduto'] ?? '';
            $preco = $_POST['txtprecounitario'] ?? 0;

            // Lógica de inserção no Model e redirecionamento para a listagem
        }
    }
    ?>

### 3. Camada View (`view/cadastroproduto.php`)

**Versão inicial (usando `GET` por padrão — expõe os dados na URL):**

    <!DOCTYPE html>
    <html lang="pt-br">
    <head>
        <meta charset="UTF-8">
        <meta name="viewport" content="width=device-width, initial-scale=1.0">
        <title>Cadastro de Produto</title>
    </head>
    <body>
        <h1>Cadastro de Produto</h1>

        <form action="index.php">
            Código: <input type="text" name="txtcodigo"><br><br>
            Produto: <input type="text" name="txtproduto"><br><br>
            Preço Unitário: <input type="text" name="txtprecounitario"><br><br>
            <input type="hidden" name="acao" value="cadastrar">
            <input type="submit" value="Cadastrar Produto">
        </form>
    </body>
    </html>

**Versão segura com `method="post"` (oculta os dados da URL):**

    <!DOCTYPE html>
    <html lang="pt-br">
    <head>
        <meta charset="UTF-8">
        <meta name="viewport" content="width=device-width, initial-scale=1.0">
        <title>Cadastro de Produto</title>
    </head>
    <body>
        <h1>Cadastro de Produto</h1>

        <form action="index.php" method="post">
            Código: <input type="text" name="txtcodigo"><br><br>
            Produto: <input type="text" name="txtproduto"><br><br>
            Preço Unitário: <input type="text" name="txtprecounitario"><br><br>
            <input type="hidden" name="acao" value="cadastrar">
            <input type="submit" value="Cadastrar Produto">
        </form>
    </body>
    </html>

---

## 26. Boas Práticas Modernas e Design Patterns

### Boas Práticas no PHP
1. **Comparação Estrita (`===`):** Prefira `===` (compara valor **e** tipo) em vez de `==` (onde `"0" == false` resulta em verdadeiro).
2. **Prepared Statements no PDO:** Ao inserir ou buscar dados enviados pelo usuário no banco, use `prepare()` e `execute()` para evitar ataques de **SQL Injection**:

    <?php
    $stmt = $pdo->prepare("SELECT * FROM Produtotb WHERE codigo = :cod");
    $stmt->execute([':cod' => $id]);
    $produto = $stmt->fetch(PDO::FETCH_ASSOC);
    ?>

3. **Operador Null Coalescing (`??`):** Define um valor padrão caso uma variável ou chave de array não exista:

    <?php
    $acao = $_GET['acao'] ?? 'listar'; // Se não existir 'acao' na URL, assume 'listar'
    ?>

### Design Patterns (Padrões de Projeto)

> 📚 **Estudo Recomendado:** Padrões de Projeto (*Gang of Four* — GoF) aplicados à Orientação a Objetos.  
> 🔗 [Design Patterns: Introdução aos Padrões de Projeto — Alura](https://www.alura.com.br/artigos/design-patterns-introducao-padroes-projeto?srsltid=AU7gw4VD1Ery-D8wzwKZXlQWfwJ2qdacfoT_Dl4-J0jzgbf32MIhl0J9)

Soluções reutilizáveis e consagradas para problemas recorrentes na engenharia de software orientada a objetos:
- **MVC (*Model-View-Controller*):** Separa a aplicação em camadas de dados (Model), interface (View) e controle de fluxo (Controller).
- **Singleton:** Garante que uma classe tenha **apenas uma única instância** em toda a execução da aplicação (muito usado para conexões únicas com o banco de dados `PDO`, evitando abrir múltiplas conexões desnecessárias).
- **DAO (*Data Access Object*):** Isola toda a lógica de acesso a dados (queries SQL e PDO) em classes dedicadas exclusivamente à persistência, mantendo os Models limpos apenas com regras de negócio e atributos.
- **Factory (*Factory Method*):** Centraliza e encapsula a criação de objetos complexos sem expor a lógica de instanciação (`new`) diretamente para o restante do código.
