# 💰 Payroll System

![.NET](https://img.shields.io/badge/.NET-10.0-512BD4?style=flat&logo=dotnet)
![C#](https://img.shields.io/badge/C%23-OOP-239120?style=flat&logo=csharp)
![Status](https://img.shields.io/badge/status-concluído-brightgreen)

Sistema de gestão de folha de pagamento desenvolvido em **C#**, aplicando conceitos de **Programação Orientada a Objetos**. O projeto permite cadastrar funcionários, buscá-los por CPF e calcular a folha de pagamento de acordo com a categoria de cada um.

## 📑 Sumário

- [Sobre o Projeto](#-sobre-o-projeto)
- [Funcionalidades](#-funcionalidades)
- [Categorias de Funcionário](#-categorias-de-funcionário)
- [Conceitos Aplicados](#-conceitos-aplicados)
- [Estrutura do Projeto](#-estrutura-do-projeto)
- [Como Executar](#-como-executar)
- [Exemplo de Uso](#-exemplo-de-uso)
- [Autor](#-autor)

## 📖 Sobre o Projeto

Este projeto simula um sistema de folha de pagamento capaz de:

- Registrar funcionários de diferentes categorias
- Buscar funcionários pelo CPF
- Calcular salário bruto, impostos e salário líquido conforme regras específicas de cada categoria

## ✨ Funcionalidades

- Cadastro de funcionários
- Busca de funcionário por CPF
- Processamento da folha de pagamento
- Cálculo de salário bruto
- Cálculo de imposto
- Cálculo de salário líquido
- Gerenciamento da lista de funcionários

## 🧑‍💼 Categorias de Funcionário

### CLT

- Salário base
- Vale-alimentação
- Vale-transporte
- Imposto de 10%

### PJ

- Valor por hora
- Horas trabalhadas
- Imposto de 5%

### Gerente (Manager)

- Salário base
- Bônus de gestão
- Imposto de 15%

## 🧠 Conceitos Aplicados

- Programação Orientada a Objetos (POO)
- Encapsulamento
- Herança
- Polimorfismo
- Interfaces
- Injeção de dependência
- Exceções customizadas
- Camada de serviço (Service Layer)
- Coleções (`List<T>`)
- Regras de negócio

## 🗂 Estrutura do Projeto

```text
Entities
│
├── Employee
├── EmployeeCLT
├── EmployeePJ
├── Manager
└── EmployeesManagement

Services
│
├── ISalaryService
├── CLTSalaryService
├── PJSalaryService
├── ManagerSalaryService
└── PayRollService

Exceptions

Enums
```

## ▶️ Como Executar

Pré-requisitos: [.NET SDK 10.0](https://dotnet.microsoft.com/download) instalado.

```bash
# clone o repositório
git clone https://github.com/<seu-usuario>/payroll-system-csharp.git
cd payroll-system-csharp

# execute o projeto
dotnet run
```

## 💻 Exemplo de Uso

**Funcionário:**

```text
Nome: John Smith
CPF: 12345678901
Departamento: INFORMATION_TECHNOLOGY
Categoria: CLT
```

**Resultado da folha:**

```text
Salário Bruto: 6100.00
Imposto: 610.00
Salário Líquido: 5490.00
```

## 👤 Autor

**Guilherme Da Silva Ribeiro**

Analista de Sistemas Júnior
