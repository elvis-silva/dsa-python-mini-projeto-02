# 🏦 Sistema Bancário Digital DSA

Sistema bancário full-stack desenvolvido em Python com Programação Orientada a Objetos, criado como parte do Mini-Projeto 2 da Data Science Academy.

## 📋 Descrição

Aplicação de terminal que simula operações bancárias completas, incluindo gerenciamento de clientes, contas correntes e poupança, com funcionalidades de depósito, saque e extrato. O projeto demonstra conceitos avançados de POO como encapsulamento, herança e polimorfismo.

## ✨ Funcionalidades

- **Gerenciamento de Clientes**
  - Cadastro de novos clientes com nome e CPF
  - Vinculação de múltiplas contas por cliente

- **Gerenciamento de Contas**
  - Criação de contas corrente e poupança
  - Numeração automática de contas
  - Busca de contas por número

- **Operações Bancárias**
  - Depósitos com validação de valores
  - Saques com verificação de saldo
  - Extrato detalhado de transações
  - Consulta de saldo em tempo real

- **Tratamento de Erros**
  - Exceções personalizadas para saldo insuficiente
  - Validação de contas inexistentes
  - Proteção contra entradas inválidas

## 🗂️ Estrutura do Projeto

```
sistema-bancario-dsa/
│
├── dsa_mini_projeto2.py          # Módulo principal da aplicação
├── README.md
│
├── dsaoperacoes/
│   ├── __init__.py
│   ├── banco.py                  # Classe Banco
│   ├── cliente.py                # Classe Cliente
│   └── conta.py                  # Classes Conta, ContaCorrente, ContaPoupanca
│
└── dsautilitarios/
    ├── __init__.py
    └── exceptions.py             # Exceções personalizadas
```

## 🚀 Como Executar

### Pré-requisitos

- Python 3.7 ou superior

### Instalação

1. Clone o repositório:
```bash
git clone https://github.com/elvis-silva/dsa-python-mini-projeto-02.git
cd dsa-python-mini-projeto-02
```

2. Execute a aplicação:
```bash
python dsa_mini_projeto2.py
```

## 📖 Guia de Uso

### 1. Adicionar Cliente

Primeiro, cadastre um cliente informando nome e CPF:

```
Escolha uma opção: 1
Digite o nome do cliente: João Silva
Digite o CPF do cliente: 123.456.789-00
```

### 2. Criar Conta

Crie uma conta vinculada ao cliente cadastrado:

```
Escolha uma opção: 2
Digite o CPF do cliente para vincular a conta: 123.456.789-00
Digite o tipo da conta (corrente/poupanca): corrente
```

### 3. Acessar Conta

Realize operações bancárias:

```
Escolha uma opção: 3
Digite o número da conta: 1

--- Operações para Conta Nº 1 ---
Cliente: João Silva | Saldo: R$0.00
1. Depositar
2. Sacar
3. Ver Extrato
4. Voltar ao Menu Principal
```

## 🔧 Conceitos de POO Implementados

### Encapsulamento
- Atributos privados protegidos com underscore (`_numero`, `_saldo`)
- Acesso controlado através de propriedades e métodos públicos

### Herança
- Classe base `Conta` com comportamentos comuns
- Classes derivadas `ContaCorrente` e `ContaPoupanca` especializadas

### Polimorfismo
- Método `sacar()` com implementações específicas por tipo de conta
- Interface uniforme para diferentes tipos de conta

### Abstração
- Separação de responsabilidades entre classes
- Ocultação de complexidade interna

## 🛡️ Tratamento de Exceções

O sistema implementa exceções personalizadas:

- **`SaldoInsuficienteError`**: Lançada quando há tentativa de saque sem saldo
- **`ContaInexistenteError`**: Lançada quando uma conta não é encontrada
- **`ValueError`**: Capturada para entradas inválidas do usuário

## 🎯 Exemplo de Fluxo Completo

```python
# 1. Adicionar cliente
Nome: Maria Santos
CPF: 987.654.321-00

# 2. Criar conta poupança
Tipo: poupanca
Conta criada: Nº 1

# 3. Realizar depósito
Valor: R$ 1000.00
Saldo: R$ 1000.00

# 4. Realizar saque
Valor: R$ 200.00
Saldo: R$ 800.00

# 5. Ver extrato
=== Extrato da Conta ===
Cliente: Maria Santos
Conta: 1 | Tipo: Poupança
Saldo atual: R$ 800.00
```

## 👨‍💻 Tecnologias Utilizadas

- **Python 3.x**: Linguagem de programação
- **POO**: Paradigma de programação orientada a objetos
- **Exception Handling**: Tratamento robusto de erros

## 📝 Licença

Este projeto foi desenvolvido para fins educacionais como parte do curso da Data Science Academy.

## 👤 Autor

Desenvolvido como parte do Mini-Projeto 2 do curso de Data Science Academy.

## 🤝 Contribuições

Contribuições são bem-vindas! Sinta-se à vontade para:

1. Fazer um fork do projeto
2. Criar uma branch para sua feature (`git checkout -b feature/nova-funcionalidade`)
3. Commit suas mudanças (`git commit -m 'Adiciona nova funcionalidade'`)
4. Push para a branch (`git push origin feature/nova-funcionalidade`)
5. Abrir um Pull Request

## 📧 Contato

Para dúvidas ou sugestões sobre o projeto, entre em contato através do GitHub.

---

⭐ Se este projeto foi útil para você, considere dar uma estrela no repositório!