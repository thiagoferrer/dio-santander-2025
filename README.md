# 🔧 Debugging e Tratamento de Exceções em Java

### Bootcamp: Santander 2025 - Back-End com Java

Este projeto foi desenvolvido durante o Bootcamp **Santander 2025 - Back-End com Java** da DIO, com o objetivo de exercitar conceitos de **tratamento de exceções**, **debugging** e **boas práticas de programação orientada a objetos** em Java.

---

## 📁 Estrutura do Projeto

```
src/
└── br.com.dio
    ├── dao
    │   └── UserDao.java
    ├── exception
    │   ├── CustomException.java
    │   ├── EmptyStorageException.java
    │   ├── UserNotFoundException.java
    │   └── ValidatorException.java
    ├── model
    │   ├── MenuOption.java
    │   └── UserModel.java
    ├── validator
    │   └── UserValidator.java
    └── Main.java
```

---

## 🧠 Conceitos Aplicados

### ✅ DAO Pattern

A classe `UserDao` simula um repositório em memória para operações de CRUD (Create, Read, Update, Delete).

### ✅ Modelagem de Entidades

A classe `UserModel` representa um usuário com atributos como `id`, `nome`, `email` e `data de nascimento`.

### ✅ Enumeração

`MenuOption` define de forma clara as opções do menu que o sistema disponibiliza ao usuário.

### ✅ Validação

A classe `UserValidator` contém regras para validação de nome e email, lançando uma `ValidatorException` em caso de erro.

### ✅ Tratamento de Exceções Personalizadas

O projeto implementa exceções específicas para melhorar a legibilidade e tratamento de erros:

* `CustomException`: Erros genéricos durante operações.
* `EmptyStorageException`: Armazenamento vazio.
* `UserNotFoundException`: Usuário não encontrado.
* `ValidatorException`: Dados inválidos no modelo de entrada.

---

## 🖥️ Funcionalidades

* Cadastrar novo usuário
* Atualizar informações do usuário
* Excluir usuário pelo ID
* Buscar usuário pelo ID
* Listar todos os usuários
* Sair do sistema

---

## 🧪 Exemplo de Uso

```
Bem vindo ao cadastro de usuários, selecione a operação desejada
1 - Cadastrar
2 - Atualizar
3 - Excluir
4 - Buscar por identificador
5 - Listar
6 - Sair
```

---

## 📌 Aprendizados

* Debugging com `try/catch/finally`
* Criação e uso de exceções customizadas
* Boas práticas com DAO e validação de modelo
* Operações básicas de CRUD em memória
* Leitura e formatação de datas com `DateTimeFormatter`

---

## 👨‍💻 Autor

**Thiago Ferrer**
Estudante de Análise e Desenvolvimento de Sistemas, apaixonado por tecnologia e em transição de carreira para a área de TI.

---