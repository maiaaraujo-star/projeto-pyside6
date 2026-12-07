# Controle de Estoque — Matriz e Filiais

Aplicação desktop em Python e PySide6 para apoiar o controle de produtos e de
estoque de uma rede com matriz e filiais. Nesta branch está disponível a
manutenção de produtos e o modelo de itens de estoque; as demais telas e regras
de unidades, transferências e consultas ainda dependem da integração do grupo.

## Integrantes

Preencher com os nomes completos de todos os integrantes do grupo antes da
entrega.

## Requisitos

- Python 3.10 ou superior.
- Windows 10/11, macOS ou distribuição Linux com ambiente gráfico compatível
  com Qt 6.
- Git e acesso à internet para clonar o repositório e instalar as dependências.

## Instalação

No terminal, clone o repositório e entre na pasta:

```powershell
git clone https://github.com/maiaaraujo-star/projeto-pyside6.git
cd projeto-pyside6
```

Crie e ative um ambiente virtual:

**Windows (PowerShell):**

```powershell
py -3 -m venv .venv
.\.venv\Scripts\Activate.ps1
```

Se a política do PowerShell impedir a ativação, use diretamente o executável
do ambiente nos comandos abaixo: `.venv\Scripts\python.exe`.

**macOS/Linux:**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

Instale PySide6 para executar a interface:

```bash
python -m pip install --upgrade pip
python -m pip install "PySide6>=6.6,<7"
```

Para executar os testes, instale também as dependências de desenvolvimento:

```bash
python -m pip install "pytest>=8,<9"
```

## Execução

Com o ambiente virtual ativado, na raiz do projeto execute:

```bash
python -m interface.aba_produtos
```

Será aberta a janela do Controle de Estoque com a aba **Produtos**. O catálogo
é mantido em memória durante a execução; os dados cadastrados são perdidos ao
fechar a aplicação.

Para executar os testes:

```bash
python -m pytest
```

## Funcionalidades implementadas

- **F2 — Gestão de produtos:** incluir, selecionar, editar e excluir produtos
  com código, nome, descrição e valor. O código é único e não pode ser alterado
  após o cadastro. A exclusão pede confirmação.
- **Modelo de estoque:** `ItemEstoque` controla entrada e remoção de
  quantidades inteiras positivas. Uma remoção acima do saldo lança `ValueError`
  sem modificar a quantidade.
- **Validações:** nome e código não podem ficar vazios; o valor deve ser
  numérico, finito e não negativo.

As funcionalidades **F1 e F3–F6** ainda não estão integradas nesta branch.
Consulte [casos de uso](docs/casos_de_uso.md) para os fluxos definidos para o
projeto e seu estado de implementação.

## Estrutura do projeto

```text
.
├── docs/
│   ├── img/
│   ├── casos_de_uso.md
│   └── diagrama_de_classes.md
├── interface/
│   └── aba_produtos.py
├── modelo/
│   └── produtos.py
├── tests/
│   └── test_produtos.py
└── README.md
```

## Documentação

- [Casos de uso](docs/casos_de_uso.md)
- [Diagrama de classes](docs/diagrama_de_classes.md)

## Capturas de tela

![Aba de gestão de produtos](docs/img/aba_produtos.png)

## Decisões de modelagem

- `Produto` é identificado por código imutável. A igualdade e o hash usam
  somente esse código, permitindo comparar produtos pelo identificador.
- `valor` é armazenado como `Decimal` para representar valores monetários sem
  os erros de precisão binária comuns em ponto flutuante.
- `ItemEstoque` mantém uma referência ao produto e protege seu saldo por meio
  de métodos de entrada e saída validados. Uma remoção acima do saldo gera
  `ValueError` e preserva a quantidade.
- A documentação distingue classes implementadas das classes do restante do
  domínio que ainda precisam ser integradas. O diagrama não deve ser tratado
  como evidência de que F1 e F3–F6 já foram codificadas.

## Referências

- [Documentação oficial do Python](https://docs.python.org/3/)
- [Documentação oficial do PySide6](https://doc.qt.io/qtforpython-6/)
- [Sintaxe Mermaid](https://mermaid.js.org/intro/)
- Especificação do projeto acadêmico — Tema 4: Estoque matriz e filiais.

## Limitações conhecidas

- A interface desta branch contém somente a aba Produtos.
- Unidades, entradas pela interface, transferências, consolidação de estoque e
  histórico ainda não estão implementados aqui.
- Os produtos não são persistidos; fechar o programa limpa os dados.
- A lista de integrantes e a captura de tela devem ser conferidas/atualizadas
  pelo grupo antes da entrega final.
