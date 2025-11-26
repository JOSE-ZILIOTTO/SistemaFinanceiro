# Sistema Financeiro (Delphi VCL)

Aplicação desktop para **gestão financeira**, desenvolvida em **Delphi (VCL)** utilizando **FireDAC com SQLite**.  
O sistema concentra autenticação, cadastro de usuários, controle de caixa, contas a pagar/receber e relatórios, atendendo a um cenário de **monólito desktop simples de operar**, voltado para pequenos negócios ou uso pessoal.

---

## 📌 Visão Geral

O objetivo do Sistema Financeiro é oferecer uma solução compacta, mas organizada, para:

- Controle de acessos (login, administrador, bloqueio de usuário)
- Manutenção de usuários e permissões
- Operações de caixa (entradas, saídas, saldo)
- Contas a pagar e a receber
- Emissão de relatórios financeiros via **FortesReport CE**
- Configuração simples através de um arquivo `.cfg` no diretório da aplicação

---

## ✅ Funcionalidades

### 🔐 Autenticação e Sessão

- Tela de login com validação de credenciais.
- Registro do **último acesso** (data/hora) do usuário.
- Controle de sessão para acesso às telas do sistema após login.

### 👤 Criação do Administrador e Redefinição de Senha

- Na **primeira execução**, o sistema verifica a existência de usuários:
  - Se não houver, é solicitado o cadastro de um **usuário administrador**.
- Suporte a **senha temporária**:
  - Quando necessário, o sistema obriga a redefinição da senha temporária no próximo login.
  - Senha temporária padrão: `123456` (pode ser alterada no código/modelo de usuários).

### 👥 Gestão de Usuários

- Cadastro e edição de usuários.
- Verificação de logins duplicados.
- Redefinição de senha com **hash via BCrypt**.
- Bloqueio e desbloqueio de contas, controlando o **status do usuário**.
- Armazenamento seguro de senhas (não há gravação de senha em texto puro).

### 🗄️ Configuração e Conexão com o Banco

- Leitura e gravação de parâmetros em `monolitofinanceiro.cfg`, incluindo:
  - **Driver** (ex.: `sqlite`)
  - **Caminho do banco de dados**
  - **Modo de locking** do SQLite
- Inicialização da conexão **FireDAC** com SQLite a partir da configuração.
- Banco padrão: `db\Sistemafinanceiro.db` (caminho relativo ao executável).

### 💰 Módulos Financeiros

- **Caixa**:
  - Lançamentos de entrada e saída.
  - Visualização do fluxo de caixa.
- **Contas a Pagar**:
  - Cadastro de títulos a pagar.
  - Marcação de pagamentos.
- **Contas a Receber**:
  - Cadastro de títulos a receber.
  - Registro de recebimentos.
- **Consultas e extratos**:
  - Extrato de caixa.
  - Saldo consolidado.
- Acesso aos módulos por meio do **menu principal** da aplicação.

### 📄 Relatórios

- Geração de relatórios financeiros utilizando **FortesReport CE**:
  - Arquivos `.dfm` e `.pas` localizados em `src/view/Relatorios`.
  - Relatórios de caixa, contas e demais consultas, conforme templates configurados.

---

## 🧱 Arquitetura e Estrutura do Projeto

O projeto segue uma organização em camadas:

### 📂 Pastas Principais

- `src/Util`
  - Funções utilitárias gerais.
  - Geração de **GUIDs**.
  - Máscaras e formatação de **valores monetários**.
  - Helpers para pesquisa e manipulação de dados em **grids**.

- `src/model`
  - Camada de **modelo/dados**:
    - `Monolitofinanceiro.model.Conexao`: configuração e abertura da conexão FireDAC.
    - `Monolitofinanceiro.model.sistema`: leitura/escrita do `.cfg` e parâmetros do sistema.
    - `Monolitofinanceiro.model.usuario`: regras de negócio e acesso a dados de usuários.
    - Outras entidades de domínio: caixa, contas a pagar, contas a receber, etc.

- `src/view`
  - Formulários VCL:
    - Tela de login.
    - Menu principal.
    - Cadastro de usuários.
    - Telas de caixa e módulos financeiros.
    - Telas de splash, redefinição de senha e relatórios.

- `src/model/DAO`
  - Objetos de acesso a dados (**DAO**) com consultas SQL.
  - Responsáveis por executar comandos no banco (SELECT, INSERT, UPDATE, DELETE).

- `src/model/entidades`
  - Classes de entidade (ex.: `TUsuario`, `TCaixa`, `TContaPagar`, `TContaReceber`).
  - Representam as estruturas de dados manipuladas pela aplicação.

### 🧩 Exemplo de Estrutura Simplificada

```text
src/
  Util/
    Monolitofinanceiro.Utilitario.pas
  model/
    Monolitofinanceiro.model.Conexao.pas
    Monolitofinanceiro.model.sistema.pas
    Monolitofinanceiro.model.usuario.pas
    DAO/
      ...
    entidades/
      ...
  view/
    Monolitofinanceiro.view.login.pas
    Monolitofinanceiro.view.principal.pas
    ...
    Relatorios/
      ...
monolitofinanceiro.cfg
db/
  Sistemafinanceiro.db
