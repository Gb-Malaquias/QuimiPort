## QuimiPort
Sistema de Gerenciamento de Cargas Químicas

Sistema desenvolvido para auxiliar no **registro, acompanhamento e gerenciamento de cargas químicas**, centralizando informações e aplicando regras de negócio relacionadas à documentação, inspeção, segurança e liberação das **cargas químicas**.

## 🪧 Sobre o Projeto

O registro de cargas químicas atualmente é realizado de forma manual e descentralizada, o que geralmente resulta em problemas de segurança, dificuldade na validação das regras e perda ou dispersão de informações durante o acompanhamento das cargas. Portanto, a iniciativa principal do QuimiPort é resolver esses problemas.

## 🎯 Objetivos

O sistema tem como objetivo centralizar essas informações e controlar o ciclo de vida das cargas químicas, desde seu registro até processos como documentação, inspeção, liberação, bloqueio e cancelamento.
Buscando resultados favoráveis para os usuários do sistema.

Alguns exemplos de facilidades que o sistema busca apresentar:
* Centralizar o registro de produtos e cargas químicas;
* Controlar a documentação obrigatória;
* Associar responsáveis técnicos às cargas;
* Registrar e acompanhar inspeções;
* Controlar o status das cargas;
* Aplicar regras de segurança e validação;
* Impedir operações que não atendam às regras de negócio;
* Manter o histórico das alterações importantes das cargas.

## 👥 Usuários do Sistema

O sistema possui os seguintes usuários envolvidos:

* **Operador portuário** — responsável pelo registro e operações relacionadas às cargas;
* **Responsável técnico** — responsável pela avaliação técnica e autorização ou bloqueio das cargas;
* **Gestor operacional** — responsável pelo acompanhamento e gerenciamento das operações;
* **Administrador do sistema** — responsável pelo gerenciamento dos produtos e configurações administrativas;
* **Analista de documentação** — responsável pelo envio e validação da documentação das cargas.

## 📁 Principais Entidades

### Produto Químico

Representa um produto químico e suas características.

Principais informações:

* Identificação;
* Nome;
* Classificação de risco;
* Estado ativo/inativo.

Um produto inativo não pode ser associado a novas cargas.

### Carga Química

Representa uma carga química e controla seu ciclo de vida.

Principais informações:

* Identificação;
* Produto associado;
* Quantidade;
* Status.

A carga deve possuir um produto válido, quantidade maior que zero, responsável técnico e documentação obrigatória antes de ser liberada.

### Responsável Técnico

Responsável por avaliar tecnicamente a carga e autorizar ou não sua liberação conforme as regras de segurança.

### Documento da Carga

Representa a documentação obrigatória associada a uma carga.

Possui informações como:

* Identificação;
* Número;
* Data de emissão;
* Data de validade;
* Status.

Documentos vencidos não podem ser considerados válidos para a liberação da carga.

### Inspeção

Representa a inspeção realizada sobre uma carga.

Possui:

* Identificação;
* Data;
* Resultado;
* Observações.

Uma inspeção deve possuir resultado e não pode ser realizada em uma carga cancelada.

### Área de Armazenamento

Representa o local destinado ao armazenamento das cargas químicas.

Possui:

* Identificação;
* Nome;
* Capacidade;
* Classificação de risco permitida.

A área não pode exceder sua capacidade e deve ser compatível com a classificação de risco do produto armazenado.

## 🔖 Objetos de Valor

### ClasseRisco

Representa a classificação de risco associada a um produto químico.

Possui:

* Classificação numérica;
* Descrição.

### Quantidade

Representa a quantidade de material presente em uma carga.

Possui:

* Valor;
* Unidade de medida.

A quantidade deve possuir valor maior que zero.

## 🔗 Agregado Principal

O principal agregado do sistema é a **Carga Química (`CargaQuimica`)**, que atua como Aggregate Root.

O agregado concentra as principais regras relacionadas ao ciclo de vida da carga, incluindo:

* Produto associado;
* Quantidade;
* Documentação;
* Responsável técnico;
* Inspeção;
* Status;
* Liberação;
* Bloqueio;
* Histórico.

### Regras principais do agregado

* Uma carga deve possuir um produto químico associado;
* O produto associado não pode estar inativo;
* A quantidade deve ser maior que zero;
* Deve existir um responsável técnico adequado;
* A documentação obrigatória deve estar preenchida e válida;
* A carga deve passar por inspeção antes de ser liberada;
* Uma carga bloqueada não pode ser movimentada;
* Uma carga não pode ser liberada caso algum requisito obrigatório não tenha sido atendido;
* Alterações importantes no status devem ser registradas no histórico.

## ⚙️ Principais Casos de Uso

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

## 🔒 Regras de Segurança e Negócio

O sistema deve impedir operações que violem as regras estabelecidas para as cargas químicas, incluindo:

* Utilização de produtos químicos inativos em novas cargas;
* Registro de cargas sem produto químico;
* Registro de quantidade menor ou igual a zero;
* Liberação sem documentação obrigatória válida;
* Liberação sem inspeção;
* Liberação por responsável sem permissão adequada;
* Movimentação de cargas bloqueadas;
* Realização de inspeção em cargas canceladas.

## 🧩 Domain Driven Design

O projeto utiliza conceitos de **Domain Driven Design (DDD)** para representar o domínio do problema e organizar suas regras de negócio.

Os principais conceitos utilizados são:

* **Entidades**;
* **Objetos de Valor (Value Objects)**;
* **Agregado**;
* **Aggregate Root**;
* **Regras de negócio**;
* **Casos de uso**.

O principal Aggregate Root é a **Carga Química**, responsável por manter a consistência das regras relacionadas ao ciclo de vida de uma carga.

## 📚 Status do Projeto

Projeto em desenvolvimento acadêmico, com foco na modelagem do domínio e definição das principais regras de negócio para o gerenciamento de cargas químicas.
