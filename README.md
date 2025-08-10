
# Modelo de Banco de Dados para Gestão de Oficina Mecânica

### 1. Introdução

Este documento descreve o modelo de banco de dados (Diagrama de Entidade-Relacionamento) para um sistema de controle e gerenciamento de ordens de serviço (OS) em uma oficina mecânica. O objetivo é criar uma estrutura de dados robusta e normalizada que reflita as operações diárias da oficina, desde o atendimento ao cliente até o cálculo final da OS.

### 2. Objetivos da Modelagem

A estrutura do banco de dados foi projetada para atender aos seguintes requisitos de negócio:

* **Gerenciamento de Ordens de Serviço (OS):** Ser a entidade central para registrar e rastrear todas as operações.
* **Controle de Clientes e Veículos:** Associar cada OS a um veículo, que por sua vez pertence a um cliente.
* **Atribuição de Mão de Obra:** Designar cada OS a uma equipe mecânica, que é a unidade de trabalho principal.
* **Registro de Serviços e Peças:** Permitir que uma única OS possa ser composta por múltiplos serviços e utilizar diversos tipos e quantidades de peças.
* **Cálculo de Custos:** Facilitar o cálculo do valor final da OS, combinando os custos de peças e mão de obra de referência.

### 3. Análise Detalhada das Tabelas

O modelo é composto por 8 entidades e 3 tabelas associativas para resolver as relações de muitos para muitos.

#### Entidades Principais

* **`Cliente`**
    * **Propósito:** Armazenar informações sobre os clientes da oficina.
    * **Atributos:** `id_cliente` (PK), `nome`, `endereco`.

* **`Veiculo`**
    * **Propósito:** Armazenar informações sobre os veículos atendidos.
    * **Atributos:** `id_veiculo` (PK), `tipo_de_veiculo`.
    * **Relacionamento:** **1:N** com `Cliente`. A chave estrangeira `cliente_id_cliente` aponta para o cliente proprietário do veículo.

* **`Equipe_mecanica`**
    * **Propósito:** Armazenar as equipes de mecânicos que realizam os serviços.
    * **Atributos:** `id_equipe` (PK), `nome_da_equipe`, `funcao`.

* **`Mao_de_obra`**
    * **Propósito:** Tabela de referência para os tipos de mão de obra e seus respectivos valores de serviço.
    * **Atributos:** `id_mao_de_obra` (PK), `valor_de_cada_servico`.

* **`Tipo_de_peca`**
    * **Propósito:** Tabela de referência para os tipos de peças disponíveis e seus valores.
    * **Atributos:** `id_peca` (PK), `descricao_da_peca`, `valor_de_cada_peca`.

* **`Tipo_de_servico`**
    * **Propósito:** Tabela de referência para os tipos de serviços oferecidos pela oficina.
    * **Atributos:** `id_servico` (PK), `descricao`.

* **`Mecanico`**
    * **Propósito:** Armazenar informações sobre cada mecânico.
    * **Atributos:** `id_mecanico` (PK), `nome`, `especialidade`.
    * **Relacionamentos:**
        * **1:N** com `Equipe_mecanica`. A chave estrangeira `equipe_mecanica_id_equipe_mecanica` indica a qual equipe o mecânico pertence.
        * **1:N** com `Mao_de_obra`. A chave estrangeira `mao_de_obra_id_mao_de_obra` indica qual o tipo de mão de obra associada ao mecânico.

* **`Ordem_de_servico`**
    * **Propósito:** A entidade central que registra todos os detalhes de um serviço.
    * **Atributos:** `id_ordem_de_servico` (PK), `data_de_emissao`, `data_de_entrega`, `valor`, `status`, `autorizacao`, etc.
    * **Relacionamentos:**
        * **1:N** com `Veiculo` (via FK `veiculo_id_veiculo`).
        * **1:N** com `Equipe_mecanica` (via FK `equipe_mecanica_id_equipe_mecanica`).

#### Tabelas Associativas (Relações N:M)

* **`Tipo_de_servico_ordem_de_servico`**
    * **Propósito:** Conecta `Ordem de serviço` e `Tipo de serviço`. Permite que uma OS tenha vários serviços e que um serviço seja usado em várias OS.
    * **Chaves:** `ordem_de_servico_id_ordem_de_servico` e `tipo_de_servico_id_servico` (ambas são chaves estrangeiras e, juntas, formam a chave primária composta).

* **`Tipo_de_peca_ordem_de_servico`**
    * **Propósito:** Conecta `Ordem de serviço` e `Tipo de peça`. Permite que uma OS utilize várias peças e que uma peça seja usada em várias OS.
    * **Atributos:** Inclui o campo `quantidade`, essencial para o cálculo do custo total da OS.

* **`Mao_de_obra_ordem_de_servico`**
    * **Propósito:** Conecta `Ordem de serviço` e `Mao de obra`. Permite que uma OS envolva diferentes tipos de mão de obra (por exemplo, funilaria e pintura).
