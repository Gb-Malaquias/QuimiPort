# ⚗️ QuimiPort

> Sistema para gerenciamento de cargas químicas em ambiente portuário.

O **QuimiPort** é uma proposta de sistema voltado para o gerenciamento e acompanhamento de cargas químicas, com foco no controle de informações, documentação, classificação de risco, inspeções e regras de segurança.

O projeto foi estruturado utilizando conceitos de **Domain-Driven Design (DDD)**, arquitetura em camadas e TypeScript, servindo como base técnica para a evolução futura da aplicação.

---

# 📚 Navegação

* [Contexto do Problema](#-contexto-do-problema)
* [Objetivo](#-objetivo)
* [Usuários do Sistema](#-usuários-do-sistema)
* [Linguagem Ubíqua](#-linguagem-ubíqua)
* [Domínio](#-domínio)
* [Modelagem com DDD](#-modelagem-com-domain-driven-design-ddd)
* [Casos de Uso](#-casos-de-uso)
* [Arquitetura](#️-arquitetura)
* [Diagramas](#-diagramas)
* [Qualidade de Software](#-qualidade-de-software)
* [Decisões Arquiteturais](#-decisões-arquiteturais)
* [Tecnologias e Conceitos](#-tecnologias-e-conceitos)
* [Evolução do Projeto](#-evolução-do-projeto)
* [Status do Projeto](#-status-do-projeto)

---

# 📌 Contexto do Problema

O gerenciamento de cargas químicas envolve informações relacionadas a produtos, documentação, classificação de risco, responsáveis técnicos, inspeções e movimentações.

Quando o registro dessas informações é realizado de forma manual ou descentralizada, podem ocorrer problemas como:

* dificuldade na consulta de informações;
* dispersão de dados;
* falhas no acompanhamento do status das cargas;
* dificuldade na validação das regras de segurança;
* problemas relacionados à documentação;
* risco de execução de operações incompatíveis com o estado da carga.

O **QuimiPort** foi proposto para centralizar essas informações e estabelecer regras para controlar o ciclo de vida de uma carga química.

---

# 🎯 Objetivo

O objetivo do QuimiPort é fornecer uma base para o gerenciamento de cargas químicas em ambiente portuário.

Entre as principais responsabilidades do sistema estão:

* cadastrar produtos químicos;
* registrar cargas químicas;
* associar produtos às cargas;
* controlar classificação de risco;
* registrar documentação obrigatória;
* definir responsáveis técnicos;
* acompanhar o status das cargas;
* realizar inspeções;
* bloquear ou liberar cargas;
* validar regras de segurança;
* registrar eventos importantes no histórico.

---

# 👥 Usuários do Sistema

Os principais perfis envolvidos no sistema são:

| Usuário                      | Responsabilidade                                                              |
| ---------------------------- | ----------------------------------------------------------------------------- |
| **Operador Portuário**       | Participa das operações relacionadas às cargas químicas.                      |
| **Responsável Técnico**      | Avalia tecnicamente cargas e autoriza operações conforme regras e permissões. |
| **Analista de Documentação** | Atua nos processos relacionados à documentação das cargas.                    |
| **Gestor Operacional**       | Acompanha e gerencia as operações relacionadas às cargas.                     |
| **Administrador do Sistema** | Gerencia usuários, permissões e configurações administrativas.                |

---

# 🌐 Domínio

O domínio do QuimiPort está relacionado ao gerenciamento do ciclo de vida de cargas químicas.

As principais informações controladas pelo sistema são:

* produtos químicos;
* cargas químicas;
* documentos;
* classificação de risco;
* quantidade;
* responsável técnico;
* status da carga;
* inspeções;
* áreas de armazenamento;
* histórico de eventos.

---

# 🗣️ Linguagem Ubíqua

A Linguagem Ubíqua do QuimiPort define os principais termos utilizados na comunicação entre o domínio do negócio, a documentação e a implementação do sistema.

| Termo                        | Definição no domínio                                                                                                                           |
| ---------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| **Produto Químico**          | Material químico que pode ser associado a uma carga e possui uma classificação de risco e estado ativo ou inativo.                             |
| **Carga Química**            | Unidade de material químico registrada no sistema e submetida às regras de documentação, inspeção, armazenamento, liberação e bloqueio.        |
| **Classe de Risco**          | Classificação que representa o nível ou tipo de risco associado a determinado produto químico.                                                 |
| **Quantidade**               | Valor que representa a quantidade de produto presente na carga, acompanhado de sua unidade de medida.                                          |
| **Responsável Técnico**      | Pessoa responsável por avaliar tecnicamente a carga e autorizar ou não sua liberação conforme as regras de segurança e seu nível de permissão. |
| **Documento da Carga**       | Documento associado à carga química utilizado para comprovar e validar as informações necessárias para sua operação.                           |
| **Inspeção**                 | Processo de verificação das condições e informações da carga para determinar se ela atende aos requisitos necessários para sua liberação.      |
| **Área de Armazenamento**    | Local destinado ao armazenamento de uma carga química, com capacidade e classificação de risco compatíveis com o produto armazenado.           |
| **Status da Carga**          | Estado atual da carga durante seu ciclo de vida, utilizado para determinar quais operações podem ser realizadas.                               |
| **Carga Liberada**           | Carga que atendeu aos requisitos necessários e foi autorizada para continuar sua operação.                                                     |
| **Carga Bloqueada**          | Carga que não pode continuar sua movimentação devido ao não atendimento de algum requisito ou condição de segurança.                           |
| **Carga Cancelada**          | Carga que foi retirada do processo operacional e não pode continuar seu ciclo de vida.                                                         |
| **Histórico**                | Registro das alterações e eventos importantes ocorridos durante o ciclo de vida da carga.                                                      |
| **Documentação Obrigatória** | Conjunto de documentos necessários para que uma carga possa ser considerada apta para liberação.                                               |
| **Produto Ativo**            | Produto químico que pode ser utilizado no registro de novas cargas.                                                                            |
| **Produto Inativo**          | Produto químico que não pode ser associado a novas cargas.                                                                                     |
| **Nível de Permissão**       | Nível de autorização necessário para que um responsável técnico possa realizar determinadas operações sobre uma carga.                         |
| **Movimentação da Carga**    | Operação de deslocamento ou continuidade do processo operacional de uma carga.                                                                 |
| **Liberação da Carga**       | Ação que autoriza a carga a continuar sua operação após o atendimento dos requisitos necessários.                                              |
| **Bloqueio da Carga**        | Ação que impede a continuidade da movimentação ou operação de uma carga.                                                                       |

# 🧩 Modelagem com Domain-Driven Design (DDD)

A modelagem do projeto utiliza conceitos de **Domain-Driven Design** para manter as regras de negócio próximas aos elementos que representam o domínio.

Os principais conceitos utilizados são:

* Entidades;
* Objetos de Valor;
* Agregados;
* Aggregate Root;
* Regras de negócio;
* Casos de uso;
* Linguagem Ubíqua.

---

## 🏷️ Entidades

### 🧪 Produto Químico

Representa um produto químico e suas características.

**Principais informações:**

* identificador;
* nome;
* classificação de risco;
* status de atividade.

**Regras principais:**

* não pode existir sem nome;
* deve possuir classificação de risco;
* quando inativo, não pode ser utilizado em novas cargas.

---

### 📦 Carga Química

Representa uma carga química e concentra as principais regras relacionadas ao seu ciclo de vida.

**Principais informações:**

* identificador;
* produto associado;
* quantidade;
* status.

**Regras principais:**

* deve possuir um produto químico associado;
* o produto não pode estar inativo;
* a quantidade deve ser maior que zero;
* deve possuir responsável técnico;
* não pode ser liberada sem documentação obrigatória válida.

---

### 👷 Responsável Técnico

Representa o responsável pela avaliação técnica de uma carga.

**Regras principais:**

* deve estar cadastrado no sistema;
* deve possuir nível de permissão adequado;
* somente pode autorizar operações compatíveis com seu nível de permissão;
* a liberação depende das condições e regras relacionadas à inspeção da carga.

---

### 📄 Documento da Carga

Representa e controla a documentação associada a uma carga química.

**Principais informações:**

* identificador;
* número;
* data de emissão;
* data de validade;
* status.

**Regras principais:**

* deve estar associado a uma carga;
* documentos obrigatórios devem possuir as informações necessárias;
* documentos vencidos não podem ser considerados válidos para liberação.

---

### 🔍 Inspeção

Representa uma inspeção realizada sobre uma carga química.

**Principais informações:**

* identificador;
* data;
* resultado;
* observações.

**Regras principais:**

* somente pode ocorrer para uma carga existente;
* deve possuir resultado;
* não pode ser realizada em uma carga cancelada.

---

### 🏭 Área de Armazenamento

Representa o local destinado ao armazenamento das cargas químicas.

**Principais informações:**

* identificador;
* nome;
* capacidade;
* classificação de risco suportada.

**Regras principais:**

* deve possuir capacidade máxima definida;
* não pode ultrapassar sua capacidade;
* deve ser compatível com a classificação de risco do produto químico.

---

# 🔹 Objetos de Valor

## ClasseRisco

Representa a classificação de risco associada a um produto químico.

Exemplo conceitual:

```text
ClasseRisco(numero, descricao)
```

---

## Quantidade

Representa a quantidade de material presente em uma carga.

```text
Quantidade(valor, unidade)
```

Exemplo:

```text
Quantidade(100, "g")
```

**Regra:**

* o valor deve ser maior que zero.

---

# 🔗 Agregado Principal

## Carga Química

A **CargaQuimica** foi definida como o principal agregado do sistema.

Ela concentra as principais regras relacionadas ao ciclo de vida de uma carga, incluindo:

* documentação;
* inspeção;
* status;
* bloqueio;
* liberação;
* histórico.

### Entidades relacionadas

* Documento da Carga;
* Inspeção;
* Histórico.

### Objeto de Valor

* Quantidade.

### Referências

* Produto Químico;
* Responsável Técnico;
* Área de Armazenamento.

### Regras protegidas pelo agregado

* uma carga deve possuir um produto químico associado;
* o produto associado não pode estar inativo;
* a quantidade deve ser maior que zero;
* deve existir responsável técnico adequado;
* a documentação obrigatória deve estar válida;
* a carga deve passar por inspeção antes de ser liberada;
* cargas bloqueadas não podem ser movimentadas;
* cargas não podem ser liberadas caso requisitos obrigatórios não sejam atendidos;
* alterações importantes devem ser registradas no histórico.

---

# ⚙️ Casos de Uso

Os principais casos de uso planejados são:

## Produtos

* Cadastrar Produto Químico;
* Inativar Produto Químico.

## Cargas

* Registrar Carga Química;
* Definir Responsável Técnico;
* Atualizar Status da Carga;
* Cancelar Carga Química.

## Documentação

* Registrar Documentação;
* Validar Documentação da Carga.

## Inspeção

* Solicitar Inspeção.

## Operações

* Liberar Carga Química;
* Bloquear Carga Química.

## Consultas

* Consultar Cargas por Status;
* Consultar Histórico da Carga.

O diagrama de casos de uso também representa relações de `<<include>>` e `<<extend>>` entre processos dependentes e exceções de negócio.

Entre as dependências principais:

* a liberação da carga exige validação da documentação;
* a liberação depende da inspeção;
* a liberação exige responsável técnico;
* alterações importantes no ciclo de vida devem gerar registros no histórico;
* um produto inativo impede seu uso no registro de novas cargas.

---

# 🏗️ Arquitetura

O projeto utiliza uma **Arquitetura em Camadas**, separando responsabilidades e reduzindo o acoplamento entre as partes da aplicação.

```text

src/
├── domain/                 # Núcleo da aplicação (Sem dependências externas)
│   ├── entities/           # Carga, ProdutoQuimico, Documento
│   ├── value-objects/      # Quantidade, ClasseRisco, StatusCarga
│   ├── repositories/       # Interfaces (contratos) dos repositórios
│   └── exceptions/         # Erros de domínio (ex: CargaBloqueadaException)
├── application/            # Casos de Uso (Orquestração)
│   ├── use-cases/          # RegistrarCarga, LiberarCarga, ValidarDocumentacao
│   └── dtos/               # Objetos de transferência de dados (Entrada/Saída)
├── infrastructure/         # Implementações Técnicas (Evoluirá nas próximas fases)
│   ├── database/           # Implementação dos repositórios (Prisma, TypeORM)
│   ├── security/           # Autenticação e Autorização (RBAC)
│   └── adapters/           # Integrações externas
└── presentation/           # Portas de Entrada
    ├── controllers/        # Controladores HTTP (REST/GraphQL)
    └── middlewares/        # Validação de rotas e tratamento de erros globais 

```

---

## 🧠 Domain

Representa o núcleo da aplicação.

Responsável por:

* entidades;
* objetos de valor;
* agregados;
* regras de negócio;
* contratos de repositórios;
* exceções de domínio.

Essa camada não deve depender diretamente de tecnologias externas.

---

## ⚙️ Application

Responsável pela execução e orquestração dos casos de uso.

Exemplos:

* Registrar Carga;
* Liberar Carga;
* Validar Documentação.

Também concentra DTOs utilizados para comunicação entre operações.

---

## 🔧 Infrastructure

Responsável pelos detalhes técnicos da aplicação.

Possíveis responsabilidades:

* persistência de dados;
* implementação de repositórios;
* autenticação;
* autorização;
* integrações externas.

---

## 🌐 Presentation

Representa as portas de entrada da aplicação.

Possíveis componentes:

* controllers;
* endpoints HTTP;
* validação de requisições;
* middlewares;
* tratamento global de erros.

---

# 📊 Diagramas

## Diagrama de Domínio

Representa os principais elementos do domínio e suas relações.

Na modelagem, o **Documento da Carga** está agrupado ao agregado da **Carga Química**, enquanto os demais elementos são organizados considerando fronteiras de agregados independentes.

![Diagrama de Domínio](docs/diagrams/Diagrama_de_dominio.png)

---

## Diagrama de Casos de Uso

Representa os atores envolvidos e suas interações com as funcionalidades do sistema.

Também demonstra relacionamentos de:

* `<<include>>` — processos obrigatórios;
* `<<extend>>` — exceções ou extensões do fluxo.

![Diagrama de Casos de Uso](docs/diagrams/Diagrama_de_Caso_de_Uso.png)

---

## Fluxo de Status da Carga Química

Representa o ciclo de vida da carga e suas transições de estado.

O fluxo deve garantir que alterações de status respeitem as regras de negócio, impedindo transições inválidas.

![Fluxo de Status da Carga](docs/diagrams/Fluxo_de_Status_de_Carga.png)

---

# 🧪 Qualidade de Software

O planejamento de qualidade prioriza as regras de negócio que podem comprometer a segurança da operação caso sejam executadas incorretamente.

As principais regras que devem possuir cobertura de testes incluem:

* não registrar carga sem produto;
* não utilizar produto inativo;
* exigir classificação de risco;
* validar quantidade maior que zero;
* exigir responsável técnico;
* validar permissões;
* impedir liberação sem documentação válida;
* impedir uso de documentos vencidos;
* exigir inspeção favorável;
* impedir movimentação de cargas bloqueadas;
* impedir liberação de cargas canceladas;
* impedir inspeções em cargas canceladas;
* impedir excesso de capacidade em áreas de armazenamento;
* validar compatibilidade entre área e classificação de risco;
* registrar alterações importantes no histórico.

---

## Tipos de Testes

### Testes Unitários

Validação isolada de:

* entidades;
* objetos de valor;
* regras de negócio;
* casos de uso.

### Testes de Integração

Validação da comunicação entre:

* camadas;
* casos de uso;
* infraestrutura;
* persistência;
* futuras APIs.

### Testes de Fluxo

Validação do ciclo completo de uma carga.

### Testes de Validação

Garantia de que entradas inválidas sejam rejeitadas.

### Testes de Autorização

Validação das permissões necessárias para operações específicas.

---

# 💻 Tecnologias e Conceitos

O projeto utiliza **TypeScript** como linguagem principal.

Os principais conceitos considerados são:

* Tipagem forte;
* Interfaces;
* Classes;
* Enums;
* Funções puras;
* Módulos ES6+;
* Async/Await;
* Generics;
* Tratamento estruturado de erros;
* Domain-Driven Design;
* Arquitetura em Camadas.

---

## Enums

Enums poderão representar conjuntos limitados de valores, como o status da carga.

Exemplo conceitual:

```ts
enum StatusCarga {
  REGISTRADA = "REGISTRADA",
  EM_INSPECAO = "EM_INSPECAO",
  LIBERADA = "LIBERADA",
  BLOQUEADA = "BLOQUEADA",
  CANCELADA = "CANCELADA"
}
```

As transições entre estados devem ser controladas pelas regras do domínio.

---

# 🏛️ Decisões Arquiteturais

## Separação de Responsabilidades

A separação entre domínio, aplicação, infraestrutura e apresentação permite que detalhes técnicos sejam alterados sem modificar diretamente as regras centrais do sistema.

---

## Regras de Negócio no Domínio

As regras principais relacionadas às cargas químicas permanecem no domínio, especialmente no agregado `CargaQuimica`.

Os casos de uso orquestram operações, enquanto o domínio garante que essas operações respeitem as regras estabelecidas.

---

## Utilização de TypeScript

O TypeScript foi escolhido principalmente por:

* tipagem estática;
* maior segurança na manipulação de dados;
* organização de entidades e interfaces;
* facilidade na definição de contratos;
* melhor manutenção durante a evolução do projeto.

---

## Evolução para Backend

A arquitetura permite evoluir para uma API sem transferir regras de negócio para controllers ou infraestrutura.

A camada de apresentação poderá fornecer endpoints, enquanto:

* Application executa os casos de uso;
* Domain aplica as regras;
* Infrastructure fornece persistência e integrações.

---

## Evolução para Frontend

Um frontend poderá consumir os casos de uso expostos por uma API.

A separação entre interface e domínio permite evoluir a experiência do usuário sem alterar diretamente as regras centrais da aplicação.

---

## Evolução para Mobile

A aplicação poderá futuramente possuir uma versão mobile utilizando os mesmos serviços expostos pelo backend.

A lógica central continuará concentrada no backend e no domínio, evitando duplicação de regras entre diferentes plataformas.

---

## Possível Evolução para Microsserviços

A arquitetura inicial não utiliza microsserviços, pois o nível atual de complexidade não exige essa abordagem.

Caso o sistema cresça, responsabilidades poderão ser analisadas e separadas gradualmente conforme necessidades reais do domínio.

---

## Redução de Acoplamento

O projeto busca evitar acoplamento excessivo através de:

* interfaces e contratos;
* separação em camadas;
* dependência do domínio em abstrações;
* módulos com responsabilidades específicas;
* regras de negócio independentes de infraestrutura.

---

# 🚀 Evolução do Projeto

Entre as possíveis evoluções planejadas estão:

* implementação de backend;
* criação de API;
* persistência em banco de dados;
* desenvolvimento de frontend;
* versão mobile;
* dashboard operacional;
* integração com APIs externas;
* geração automática de documentos;
* identificação de cargas através de QR Code;
* evolução da infraestrutura conforme o crescimento do sistema.

---

# 📌 Status do Projeto

🚧 **Em desenvolvimento**

Nesta fase, o projeto está focado na construção da base técnica da aplicação.

A implementação de frontend, backend e persistência será realizada durante as próximas etapas de evolução do QuimiPort.

---

## 📖 Documentação

A documentação técnica do projeto está organizada para apresentar:

* entendimento do domínio;
* linguagem e conceitos do negócio;
* entidades;
* objetos de valor;
* agregados;
* regras de negócio;
* casos de uso;
* arquitetura;
* diagramas;
* planejamento de qualidade;
* decisões arquiteturais;
* possibilidades de evolução.

---

<p align="center">
  Desenvolvido como parte do Tech Challenge — QuimiPort ⚗️⚓
</p>
