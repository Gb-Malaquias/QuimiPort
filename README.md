# QuimiPort

Sistema de gerenciamento de cargas químicas desenvolvido com foco no **registro, acompanhamento, segurança e controle do ciclo de vida de cargas químicas**.

O projeto utiliza conceitos de **Domain Driven Design (DDD)** e uma arquitetura em camadas, buscando manter as regras de negócio organizadas, testáveis e independentes de detalhes de infraestrutura.

---

## 📌 Sobre o Projeto

O registro das cargas químicas pode ser realizado de forma manual ou descentralizada, o que pode resultar em problemas de segurança para os envolvidos na operação, dificuldade na validação das regras de segurança, falhas no gerenciamento das cargas e perda de informações durante o acompanhamento do status, da documentação e do histórico de cada carga.

O **QuimiPort** tem como objetivo centralizar essas informações e fornecer mecanismos para controlar as principais etapas relacionadas às cargas químicas, desde seu registro até processos de documentação, inspeção, liberação, bloqueio e cancelamento.

---

## 🎯 Objetivo

O sistema busca:

* Centralizar o registro de produtos e cargas químicas;
* Controlar documentos relacionados às cargas;
* Controlar a classificação de risco dos produtos;
* Associar responsáveis técnicos às cargas;
* Registrar e acompanhar inspeções;
* Controlar o status das cargas;
* Aplicar regras de segurança e negócio;
* Impedir operações que violem as regras estabelecidas;
* Registrar alterações importantes no histórico das cargas.

---

## 👥 Usuários

O sistema considera os seguintes usuários:

* **Operador portuário**
* **Responsável técnico**
* **Gestor operacional**
* **Administrador do sistema**
* **Analista de documentação**

Cada perfil possui responsabilidades específicas dentro da operação e deverá possuir permissões compatíveis com as operações que pode realizar.

---

## 🧪 Domínio

O domínio do QuimiPort é baseado no gerenciamento de **cargas químicas**, considerando informações relacionadas ao produto, quantidade, documentação, inspeção, armazenamento, responsáveis e status da carga.

### Principais entidades

#### Produto Químico

Representa um produto químico e suas características.

Principais atributos:

* `id`
* `nome`
* `classeRisco`
* `ativo`

Um produto químico inativo não pode ser utilizado em novas cargas.

#### Carga Química

Representa uma carga química e controla seu ciclo de vida.

Principais atributos:

* `id`
* `produto`
* `quantidade`
* `status`

A carga deve possuir um produto válido, quantidade maior que zero, responsável técnico e documentação obrigatória antes de ser liberada.

#### Responsável Técnico

Responsável por avaliar tecnicamente a carga e autorizar ou não sua liberação conforme o resultado da inspeção e as regras de segurança.

#### Documento da Carga

Representa e controla a documentação obrigatória associada a uma carga.

Principais atributos:

* `id`
* `numero`
* `dataEmissao`
* `dataValidade`
* `status`

Documentos vencidos não podem ser considerados válidos para a liberação da carga.

#### Inspeção

Representa uma inspeção realizada sobre uma carga.

Principais atributos:

* `id`
* `data`
* `resultado`
* `observacoes`

Uma inspeção deve possuir um resultado e não pode ser realizada em uma carga cancelada.

#### Área de Armazenamento

Representa o local destinado ao armazenamento das cargas químicas.

Principais atributos:

* `id`
* `nome`
* `capacidade`
* `classificacaoRiscoArmazenamento`

A área não pode ultrapassar sua capacidade máxima e deve ser compatível com a classificação de risco do produto químico.

---

## 🔹 Objetos de Valor

O domínio utiliza objetos de valor para representar conceitos que possuem significado próprio e regras específicas.

### ClasseRisco

Representa a classificação de risco associada a um produto químico.

Possui:

* classificação;
* descrição.

### Quantidade

Representa a quantidade de material presente em uma carga.

Possui:

* `valor`
* `unidade`

A quantidade deve possuir valor maior que zero.

Exemplo conceitual:

```text
Quantidade(100, "g")
```

---

## 🔗 Agregado Principal

O principal agregado do sistema é **CargaQuimica**, que atua como Aggregate Root.

A escolha ocorre porque a carga concentra as principais regras relacionadas ao seu ciclo de vida.

O agregado está relacionado a:

* Documento da Carga;
* Inspeção;
* Histórico;
* Quantidade.

E mantém referências para:

* Produto Químico;
* Responsável Técnico;
* Área de Armazenamento.

### Regras protegidas pelo agregado

* Uma carga deve possuir um produto químico associado;
* O produto associado não pode estar inativo;
* A quantidade da carga deve ser maior que zero;
* Deve existir um responsável técnico adequado;
* A documentação obrigatória deve estar preenchida e válida;
* A carga deve passar por uma inspeção antes de ser liberada;
* Uma carga bloqueada não pode entrar em movimentação;
* Uma carga não pode ser liberada caso algum requisito obrigatório não tenha sido atendido;
* Alterações importantes no status da carga devem ser registradas no histórico.

---

## ⚙️ Casos de Uso

Os principais casos de uso planejados para o sistema são:

### Produtos

* Cadastrar produto químico;
* Inativar produto químico.

### Cargas

* Registrar carga química;
* Definir responsável técnico;
* Atualizar status da carga;
* Cancelar carga química.

### Documentação

* Enviar documentação da carga;
* Validar documentação da carga.

### Inspeção

* Solicitar inspeção.

### Operações

* Liberar carga química;
* Bloquear carga química.

### Consultas

* Consultar cargas por status;
* Consultar histórico da carga.

---

## 🔒 Principais Regras de Negócio

O QuimiPort deverá garantir que:

* Uma carga não seja registrada sem produto químico;
* Produtos químicos inativos não sejam utilizados em novas cargas;
* A quantidade da carga seja maior que zero;
* A carga possua classificação de risco;
* A carga possua responsável técnico;
* O responsável técnico possua permissão adequada;
* Uma carga não seja liberada sem documentação obrigatória válida;
* Documentos vencidos não sejam considerados válidos;
* Uma carga somente seja liberada após inspeção com resultado favorável;
* Cargas bloqueadas não entrem em movimentação;
* Cargas canceladas não sejam liberadas;
* Cargas canceladas não passem por novas inspeções;
* Áreas de armazenamento não ultrapassem sua capacidade;
* A área seja compatível com a classificação de risco da carga;
* Alterações importantes no status sejam registradas no histórico.

---

## 📁 Arquitetura

O projeto utiliza uma **Arquitetura em Camadas**, dividida em quatro partes principais:

```text
src/
├── domain/
│   ├── entities/
│   ├── value-objects/
│   ├── repositories/
│   └── exceptions/
│
├── application/
│   ├── use-cases/
│   └── dtos/
│
├── infrastructure/
│   ├── database/
│   ├── security/
│   └── adapters/
│
└── presentation/
    ├── controllers/
    └── middlewares/
```

### Domain

Núcleo da aplicação, contendo as entidades, objetos de valor, contratos de repositórios e exceções de domínio.

A camada não deve possuir dependências de infraestrutura.

### Application

Responsável pela orquestração dos casos de uso e pela comunicação através de DTOs.

### Infrastructure

Responsável pelas implementações técnicas, como persistência, autenticação, autorização e integrações externas.

### Presentation

Responsável pelas portas de entrada da aplicação, como controllers e middlewares.

---

## 💻 Tecnologias e Conceitos

O projeto será desenvolvido utilizando **TypeScript** como linguagem principal.

Entre os principais recursos e conceitos considerados estão:

* TypeScript;
* Tipagem estática;
* Interfaces;
* Classes;
* Enums;
* Funções puras;
* Módulos ES6+;
* `async/await`;
* Generics;
* Tratamento estruturado de erros;
* Domain Driven Design;
* Arquitetura em camadas.

---

## 🧪 Qualidade de Software

O planejamento de qualidade prioriza as regras que podem comprometer a segurança da operação caso sejam executadas incorretamente.

Os principais tipos de testes considerados são:

* **Testes unitários**
* **Testes de integração**
* **Testes de fluxo**
* **Testes de validação**
* **Testes de autorização**

Os testes unitários terão como foco principalmente o domínio e os casos de uso, permitindo validar as regras de negócio sem depender de banco de dados ou serviços externos.

Entre os cenários considerados estão:

* Produtos ativos e inativos;
* Documentação válida, incompleta e vencida;
* Inspeções favoráveis e desfavoráveis;
* Diferentes níveis de permissão;
* Cargas liberadas, bloqueadas e canceladas;
* Quantidades válidas e inválidas;
* Áreas de armazenamento com capacidade disponível ou excedida.

---

## 🛡️ Segurança e Confiabilidade

Devido à natureza do domínio, o sistema deve priorizar a prevenção de operações inválidas ou não autorizadas.

Entre os principais riscos considerados estão:

* Acesso não autorizado às informações;
* Liberação de cargas sem documentação;
* Movimentação de cargas bloqueadas;
* Utilização de produtos químicos inativos;
* Cadastro de informações incorretas;
* Permissões inadequadas;
* Operações incompatíveis com a classificação de risco.

As regras de negócio serão mantidas próximas ao domínio para evitar que diferentes partes da aplicação possam alterar o estado de uma carga de maneira inválida.

---

## 🚀 Evolução do Projeto

A arquitetura foi planejada para permitir a evolução do QuimiPort sem exigir alterações significativas nas regras centrais do domínio.

Entre as possibilidades de evolução estão:

* Backend baseado em API;
* Frontend para interação com os usuários;
* Aplicação mobile;
* Integrações com APIs externas;
* Persistência em banco de dados;
* Geração automática de documentos;
* Dashboard operacional;
* Identificação de cargas por QR Code.

Também existe a possibilidade de uma futura divisão em microsserviços caso o crescimento do sistema justifique essa decisão.

A utilização de microsserviços, entretanto, não faz parte da arquitetura inicial, pois a complexidade atual do projeto não exige essa abordagem.

---

## 📚 Domain Driven Design

O QuimiPort utiliza conceitos de **Domain Driven Design (DDD)** para manter o foco nas regras e conceitos do domínio.

Os principais conceitos utilizados são:

* Entidades;
* Objetos de Valor;
* Agregados;
* Aggregate Root;
* Casos de Uso;
* Regras de Negócio;
* Linguagem Ubíqua.

A **Carga Química** foi definida como o principal Aggregate Root, concentrando as regras relacionadas ao ciclo de vida da carga.

---

## 📌 Status do Projeto

Projeto acadêmico em desenvolvimento, atualmente estruturado a partir da definição do domínio, modelagem DDD, casos de uso, regras de negócio, arquitetura, planejamento de qualidade e decisões arquiteturais.

As implementações de backend, frontend, mobile e demais evoluções serão realizadas nas próximas fases do projeto.
