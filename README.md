# 🐘 Aulas de PHP — 2º Semestre de ADS (2026)

Resumo prático, anotações e códigos testados em aula durante a disciplina de **Desenvolvimento Web e Programação Orientada a Objetos com PHP** no curso de Análise e Desenvolvimento de Sistemas (UNINOVE).

> 🔗 **Material complementar:** [Convenções de Nomenclatura (Camel, Pascal, Kebab e Snake Case) — Alura](https://www.alura.com.br/artigos/convencoes-nomenclatura-camel-pascal-kebab-snake-case?)

---

## 📑 Índice
1. [Fundamentos da Linguagem PHP](#1-fundamentos-da-linguagem-php)
2. [Vetores (Arrays) — Aula 16/10/2026](#2-vetores-arrays--aula-16102026)
3. [Herança na Orientação a Objetos — Aula 14/10/2026](#3-herança-na-orientação-a-objetos--aula-14102026)
4. [Interfaces em PHP — Aula 21/10/2026](#4-interfaces-em-php--aula-21102026)
5. [PHP na Web com HTML e Namespaces — Aula 30/10/2026](#5-php-na-web-com-html-e-namespaces--aula-30102026)
6. [Arquitetura MVC — Aula 06/11/2026](#6-arquitetura-mvc--aula-06112026)
7. [Diagrama de Sequência — Aula 11/11/2026](#7-diagrama-de-sequência--aula-11112026)
8. [Conectando PHP ao Banco de Dados (PDO + MVC) — Aula 13/11/2026](#8-conectando-php-ao-banco-de-dados-pdo--mvc--aula-13112026)
9. [Design Patterns (Padrões de Projeto)](#9-design-patterns-padrões-de-projeto)

---

## 1. Fundamentos da Linguagem PHP

### Estrutura Condicional: `switch / case`
```php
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
}
?>
```

### Estruturas de Repetição: `for`, `while` e `do-while`

**Laço `for`:**
```php
<?php
for ($i = 0; $i <= 10; $i++) {
    echo "Valor da Variável i = " . $i . PHP_EOL;
}
?>
```

**Laço `while`:**
```php
<?php
$i = 0;
while ($i <= 10) {
    echo "Valor da variável i = " . $i . PHP_EOL;
    $i++;
}
?>
```

**Laço `do-while`:**
> Executa primeiro o bloco `do` e somente depois verifica a condição no `while`.

```php
<?php
$i = 0;
do {
    echo "Valor da variável i = " . $i . PHP_EOL;
    $i++;
} while ($i <= 10);

echo "Valor final da variável i = " . $i;
?>
```

### Operadores Aritméticos e de Atribuição
```php
<?php
$valor = 10;
$valor = $valor + 1;
$valor++;    // Incremento de 1 em 1
$valor += 1; // Atribuição composta (funciona também com -=, *=, /=)

$valor = $valor + 2;
$valor += 2;
$valor -= 2;
$valor *= 2;
$valor /= 2;
?>
```

### Introdução a Classes e Objetos

**Arquivo `Carro.php`:**
```php
<?php
class Carro {
    // Propriedades ou Atributos
    public $marca;
    public $modelo;
    public $cor;
    public $km;
    public $capacidadeTanque;
    public $kmPorLitro;

    // Método
    public function calcularKm() {
        return $this->capacidadeTanque * $this->kmPorLitro;
    }
}
?>
```

**Instanciando a classe (`index.php`):**
```php
<?php
include 'Carro.php';

$novoCarro = new Carro();
$novoCarro->marca = "VW";
$novoCarro->modelo = "Fox";
$novoCarro->cor = "Azul";
$novoCarro->km = 15560;
$novoCarro->capacidadeTanque = 50;
$novoCarro->kmPorLitro = 12;

echo "Marca: " . $novoCarro->marca . PHP_EOL;
echo "Modelo: " . $novoCarro->modelo . PHP_EOL;
echo "Cor: " . $novoCarro->cor . PHP_EOL;
echo "Km: " . $novoCarro->km . PHP_EOL . PHP_EOL;
echo "Função calcularKm(): " . $novoCarro->calcularKm();
?>
```

### Arrays Indexados, `foreach` e Arrays Associativos

**Array Indexado e `foreach`:**
```php
<?php
$temperaturas = [15, 20, 18, 22, 30, 27, 24];
$temperaturas[4] = 40;

for ($i = 0; $i < count($temperaturas); $i++) {
    echo "Dia " . ($i + 1) . " : " . $temperaturas[$i] . PHP_EOL;
}

echo "\n";

foreach ($temperaturas as $temperatura) {
    echo "Dia: " . $temperatura . PHP_EOL;
}
?>
```

**Array Associativo (Chave => Valor):**
```php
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
echo "Terça: "   . $temperaturas["terça"]   . PHP_EOL;
echo "Quarta: "  . $temperaturas["quarta"]  . PHP_EOL;
echo "Quinta: "  . $temperaturas["quinta"]  . PHP_EOL;
echo "Sexta: "   . $temperaturas["sexta"]   . PHP_EOL;
echo "Sabado: "  . $temperaturas["sabado"]  . PHP_EOL;
?>
```

### Atributos e Métodos Estáticos (`static`)
> Os atributos e métodos estáticos executam e armazenam informações referentes à **classe**, podendo ser compartilhadas entre todos os objetos instanciados.

**`Carro.php`:**
```php
<?php
class Carro {
    private $marca;
    private $modelo;
    private $cor;
    private static $qtCarros; // Atributo estático

    public function __construct($marca, $modelo, $cor) {
        $this->marca = $marca;
        $this->modelo = $modelo;
        $this->cor = $cor;
        self::$qtCarros++;
    }

    public function getMarca() { return $this->marca; }
    public function getModelo() { return $this->modelo; }
    public function getCor() { return $this->cor; }

    // Método Estático
    public static function getQtCarros() {
        return self::$qtCarros;
    }

    public function mostrarDados() {
        echo "Marca: " . $this->getMarca() . PHP_EOL;
        echo "Modelo: " . $this->getModelo() . PHP_EOL;
        echo "Cor: " . $this->getCor() . PHP_EOL;
    }
}
?>
```

**`index.php`:**
```php
<?php
include "Carro.php";

$novoCarro = new Carro("VW", "Fox", "Azul");
$novoCarro->mostrarDados();
echo "\n";

$novoCarro2 = new Carro("Chevrolet", "Onix", "Preto");
$novoCarro2->mostrarDados();
echo "\n";

$novoCarro3 = new Carro("Fiat", "Palio", "Prata");
$novoCarro3->mostrarDados();
echo "\n";

// Chamando o Método Estático diretamente pela classe
echo "Quantidade de Carros: " . Carro::getQtCarros();
?>
```

---

## 2. Vetores (Arrays) — Aula 16/10/2026

### Vetor Numérico Simples
```php
<?php
$clima = []; // Definido como vetor
$clima[0] = 25;
$clima[1] = 30;
$clima[2] = 28;
$clima[3] = 23;
$clima[4] = 10;
$clima[5] = 15;
$clima[6] = 26;

echo "Vetor: " . PHP_EOL;
echo "posição 0: " . $clima[0] . PHP_EOL;
echo "posição 1: " . $clima[1] . PHP_EOL;
echo "posição 2: " . $clima[2] . PHP_EOL;
echo "posição 3: " . $clima[3] . PHP_EOL;
echo "posição 4: " . $clima[4] . PHP_EOL;
echo "posição 5: " . $clima[5] . PHP_EOL;
echo "posição 6: " . $clima[6] . PHP_EOL;
?>
```

### `for` vs. `foreach` em Vetores
> **Quando usar cada um?**  
> * **`for`:** Escrita um pouco mais longa, mas permite controlar e acessar cada índice/posição individualmente.  
> * **`foreach`:** Escrita mais limpa e simples; percorre e exibe todos os itens do vetor sequencialmente.

```php
<?php
$Produto = ["Arroz", "Feijão", "Macarrão", "Feijão de Corda", "Batata", "Salada", "Picanha"];

echo "Vetor com FOR: " . PHP_EOL;
for ($i = 0; $i < 7; $i++) {
    echo "Posição $i: " . $Produto[$i] . PHP_EOL;
}

echo "\nVetor com FOREACH: " . PHP_EOL;
foreach ($Produto as $p) {
    echo "Produto: " . $p . PHP_EOL;
}
?>
```

### Vetor Multidimensional Associativo
```php
<?php
// Vetor associativo dentro de outro vetor
$Produto = [
    ["Nome" => "Arroz",    "Quantidade" => 30],
    ["Nome" => "Feijão",   "Quantidade" => 15],
    ["Nome" => "Macarrão", "Quantidade" => 10]
];

foreach ($Produto as $p) {
    echo "Nome do Produto: " . $p["Nome"] . PHP_EOL;
    echo "Quantidade do Produto: " . $p["Quantidade"] . PHP_EOL . PHP_EOL;
}
?>
```

### Vetores de Objetos

**`Produto.php`:**
```php
<?php
class Produto {
    private $nome;
    private $quantidade;

    public function __construct($nome, $quantidade) {
        $this->nome = $nome;
        $this->quantidade = $quantidade;
    }

    public function getNome() { return $this->nome; }
    public function getQuantidade() { return $this->quantidade; }
}
?>
```

**`HelloWorld.php`:**
```php
<?php
include "Produto.php";

$produtos = [
    new Produto("Arroz", 10),
    new Produto("Feijão", 20),
    new Produto("Macarrão", 1),
    new Produto("Batata", 30),
];

foreach ($produtos as $p) {
    echo "Nome do Produto: " . $p->getNome() . PHP_EOL;
    echo "Quantidade: " . $p->getQuantidade() . PHP_EOL . PHP_EOL;
}
?>
```

---

## 3. Herança na Orientação a Objetos — Aula 14/10/2026

A palavra-chave `extends` permite que uma classe filha herde atributos e métodos de uma classe pai (ex.: `class Vendedor extends Funcionario`).  
Estrutura do projeto: `Funcionario.php`, `Vendedor.php`, `VendedorNivel1.php`, `VendedorNivel2.php`, `VendedorNivel3.php`, `Gerente.php` e `HelloWorld.php`.

**`Funcionario.php` (Classe Pai):**
```php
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
?>
```

**`Vendedor.php`:**
```php
<?php
class Vendedor extends Funcionario {
    public function calcularComissao() {
        return 100000 * 0.006;
    }
}
?>
```

**Subclasses Especializadas (`VendedorNivel1.php`, `VendedorNivel2.php`, `VendedorNivel3.php` e `Gerente.php`):**
```php
<?php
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
?>
```

**`HelloWorld.php` (Execução):**
```php
<?php
include "Funcionario.php";
include "Vendedor.php";
include "VendedorNivel1.php";
include "VendedorNivel2.php";
include "VendedorNivel3.php";
include "Gerente.php";

$func = new Funcionario();
$func->setMatricula(1010);
$func->setNome("Pedro");
$func->setSalarioBruto(3000);

echo "*********** " . get_class($func) . " **************" . PHP_EOL;
echo "Matricula: " . $func->getMatricula() . PHP_EOL;
echo "Nome: " . $func->getNome() . PHP_EOL;
echo "Salário: " . $func->getSalarioBruto() . PHP_EOL;
echo "Bonificação (5%): " . $func->calcularBonificacao() . PHP_EOL;
echo "Salário + Bonificação: " . ($func->getSalarioBruto() + $func->calcularBonificacao()) . PHP_EOL . PHP_EOL;

$vendedor1 = new VendedorNivel1();
$vendedor1->setMatricula(2020);
$vendedor1->setNome("Francisca");
$vendedor1->setSalarioBruto(3000);

echo "*********** " . get_class($vendedor1) . " **************" . PHP_EOL;
echo "Matricula: " . $vendedor1->getMatricula() . PHP_EOL;
echo "Nome: " . $vendedor1->getNome() . PHP_EOL;
echo "Salário: " . $vendedor1->getSalarioBruto() . PHP_EOL;
echo "Bonificação (5%): " . $vendedor1->calcularBonificacao() . PHP_EOL;
echo "Comissão: " . $vendedor1->calcularComissao() . PHP_EOL;
echo "Salário + Bonificação + Comissão: " . ($vendedor1->getSalarioBruto() + $vendedor1->calcularBonificacao() + $vendedor1->calcularComissao()) . PHP_EOL . PHP_EOL;

$gerente = new Gerente();
$gerente->setMatricula(2023);
$gerente->setNome("Sandra");
$gerente->setSalarioBruto(6500);

echo "*********** " . get_class($gerente) . " **************" . PHP_EOL;
echo "Matricula: " . $gerente->getMatricula() . PHP_EOL;
echo "Nome: " . $gerente->getNome() . PHP_EOL;
echo "Salário: " . $gerente->getSalarioBruto() . PHP_EOL;
echo "Bonificação (5% + 500): " . $gerente->calcularBonificacao() . PHP_EOL;
echo "Comissão: " . $gerente->calcularComissao() . PHP_EOL;
echo "Salário + Bonificação + Comissão: " . ($gerente->getSalarioBruto() + $gerente->calcularBonificacao() + $gerente->calcularComissao()) . PHP_EOL;
?>
```

---

## 4. Interfaces em PHP — Aula 21/10/2026

> **Conceito:** Uma `interface` define um contrato com **métodos abstratos** (apenas a assinatura do método, sem chaves `{}` ou implementação). As classes que a utilizam usam `implements` e são obrigadas a implementar o método.

**`Notificacao.php`:**
```php
<?php
interface Notificacao {
    public function enviarNotificacao($mensagem);
}
?>
```

**`Gerente.php` e `VendedorNivel1.php` implementando a interface:**
```php
<?php
include "Notificacao.php";

class VendedorNivel1 extends Vendedor implements Notificacao {
    public function calcularComissao() {
        return 100000 * 0.01;
    }

    public function enviarNotificacao($mensagem) {
        echo "Enviando email: " . $mensagem . PHP_EOL;
    }
}

class Gerente extends Vendedor implements Notificacao {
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
```

---

## 5. PHP na Web com HTML e Namespaces — Aula 30/10/2026

> **Ambiente Local (VS Code + XAMPP):**  
> 1. Ligue o módulo **Apache** no painel do XAMPP.  
> 2. Salve os arquivos na pasta `htdocs` e acesse no navegador via `http://localhost/nome_do_arquivo.php`.  
> 3. Todo arquivo que mistura HTML e PHP precisa ter extensão `.php`.  
> 4. No navegador, `PHP_EOL` não quebra linha visualmente — utilize a tag HTML `"<br>"`.

### Misturando PHP com HTML (`index.php`)
```php
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>PHP na Web</title>
</head>
<body>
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
</body>
</html>
```

### Modularização com `include` (`header.php`, `footer.php` e `index.php`)

**`header.php`:**
```html
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
</head>
<body>
```

**`footer.php`:**
```html
</body>
</html>
```

**`index.php`:**
```php
<?php include "header.php"; ?>
<?php echo "<h1>Uninove - Universidade Nove De Julho</h1>"; ?>
<?php include "footer.php"; ?>
```

### Namespaces (Evitando conflito de classes com mesmo nome)

**`fornecedor1/Produto.php`:**
```php
<?php
namespace fornecedor_principal;

class Produto {
    public function mostrarDetalhes() {
        echo "Detalhes do Produto do Fornecedor 1";
    }
}
?>
```

**`fornecedor2/Produto.php`:**
```php
<?php
namespace fornecedor_secundario;

class Produto {
    public function mostrarDetalhes() {
        echo "Detalhes do Produto do Fornecedor 2";
    }
}
?>
```

**`index.php` (Usando `use` ou caminho completo do namespace):**
```php
<?php 
require_once "header.php";
require_once "fornecedor1/Produto.php";
require_once "fornecedor2/Produto.php";

use fornecedor_principal\Produto;

$produto1 = new Produto();
$produto1->mostrarDetalhes();

echo "<br>";

$produto2 = new \fornecedor_secundario\Produto();
$produto2->mostrarDetalhes();

require_once "footer.php";
?>
```

---

## 6. Arquitetura MVC — Aula 06/11/2026

A arquitetura **MVC** divide a aplicação em três camadas de responsabilidade para facilitar a manutenção:
* **Model (Modelo):** Regras de negócio e comunicação com o Banco de Dados.
* **View (Visão):** Interface visual apresentada ao usuário (Front-end / HTML).
* **Controller (Controlador):** Intermedia as requisições entre a View e o Model (Back-end).

### Estrutura de Pastas
```text
projeto/
├── index.php
├── controller/
│   └── ProdutoController.php
├── model/
│   └── Produto.php
└── view/
    └── listadeprodutos.php
```

**`index.php`:**
```php
<?php 
require_once "controller/ProdutoController.php";

$controller = new ProdutoController();$controller->listarProdutos();
?>
```

**`model/Produto.php`:**
```php
<?php
namespace model;

class Produto {
    private $codigo;
    private $produto;
    private $precoUnitario;

    public function __construct($codigo, $produto,$precoUnitario) {
        $this->codigo =$codigo;
        $this->produto =$produto;
        $this->precoUnitario =$precoUnitario;
    }

    public function getCodigo() { return $this->codigo; }
    public function getProduto() { return $this->produto; }
    public function getPrecoUnitario() { return $this->precoUnitario; }
}
?>
```

**`controller/ProdutoController.php`:**
```php
<?php
require_once "model/Produto.php";
use \model\Produto;

class ProdutoController {
    public function listarProdutos() {
        $produtos = [
            new Produto(1, "Produto A", 10.00),
            new Produto(2, "Produto B", 15.50),
            new Produto(3, "Produto C", 20.00),
            new Produto(4, "Produto D", 40.00)
        ];

        include "view/listadeprodutos.php";
    }
}
?>
```

**`view/listadeprodutos.php`:**
```php
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Lista de Produtos</title>
</head>
<body>
    <h1>Lista de Produtos</h1>

    <table border="1" style="width: 50%;">
        <thead>
            <tr style="background-color: black; color: white;">
                <th>Código</th>
                <th>Produto</th>
                <th>Preço Unitário</th>
            </tr>
        </thead>
        <tbody>
            <?php foreach ($produtos as$produto): ?>
            <tr>
                <td><?php echo $produto->getCodigo(); ?></td>
                <td><?php echo $produto->getProduto(); ?></td>
                <td><?php echo $produto->getPrecoUnitario(); ?></td>
            </tr>
            <?php endforeach; ?>
        </tbody>
    </table>
</body>
</html>
```

---

## 7. Diagrama de Sequência — Aula 11/11/2026

> **Nota para o GitHub:** Certifique-se de que o arquivo `DiagramaDeSequencia.png` esteja na mesma pasta raiz deste `README.md`.

![Diagrama de Sequência](DiagramaDeSequencia.png)

### Fluxo MVC representado em Mermaid (Visualização automática no GitHub):
```mermaid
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
```

---

## 8. Conectando PHP ao Banco de Dados (PDO + MVC) — Aula 13/11/2026

### 1. Script SQL (`Produtodb`)
```sql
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

SELECT * FROM Produtotb;
```

### 2. Camada Model (`model/Produto.php`)
* **`PDO` (*PHP Data Objects*):** Classe nativa do PHP responsável pela conexão segura com bancos de dados.
* **`Statement`:** Objeto que armazena a instrução SQL executada e permite extrair os registros com `fetchAll(PDO::FETCH_ASSOC)`.

```php
<?php
namespace model;

use \PDO;

class Produto {
    private $codigo;
    private $produto;
    private $precoUnitario;

    public function __construct($codigo, $produto,$precoUnitario) {
        $this->codigo =$codigo;
        $this->produto =$produto;
        $this->precoUnitario =$precoUnitario;
    }

    public function getCodigo() { return $this->codigo; }
    public function getProduto() { return $this->produto; }
    public function getPrecoUnitario() { return $this->precoUnitario; }

    public function buscarTodosProdutos() {
        // Conexão com o Banco de Dados MySQL
        $pdo = new PDO('mysql:host=localhost;dbname=produtodb', 'root', 'uninove');

        // Executa a consulta e retorna um array associativo para o Controller
        $statement =$pdo->query('SELECT * FROM Produtotb');
        return $statement->fetchAll(PDO::FETCH_ASSOC);
    }
}
?>
```

### 3. Camada Controller (`controller/ProdutoController.php`) e Entrada (`index.php`)

**`controller/ProdutoController.php`:**
```php
<?php
require_once "model/Produto.php";

use \model\Produto;

class ProdutoController {
    public function listarProdutos() {
        $produto = new Produto(null, null, null);
        $produtos =$produto->buscarTodosProdutos();

        include "view/listadeprodutos.php";
    }
}
?>
```

**`index.php`:**
```php
<?php 
require_once "controller/ProdutoController.php";

$controller = new ProdutoController();$controller->listarProdutos();
?>
```

### 4. Camada View (`view/listadeprodutos.php`)
```php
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
            <?php foreach ($produtos as$produto): ?>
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
```

---

## 9. Design Patterns (Padrões de Projeto)

> 📚 **Estudo Recomendado:** Padrões de Projeto (*Gang of Four* — GoF) aplicados à Orientação a Objetos.  
> 🔗 [Design Patterns: Introdução aos Padrões de Projeto — Alura](https://www.alura.com.br/artigos/design-patterns-introducao-padroes-projeto?srsltid=AU7gw4VD1Ery-D8wzwKZXlQWfwJ2qdacfoT_Dl4-J0jzgbf32MIhl0J9)
