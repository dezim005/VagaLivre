# 3. DOCUMENTO DE ESPECIFICAÇÃO DE REQUISITOS DE SOFTWARE


## 3.1 Objetivos deste documento
Descrever e especificar as necessidades dos moradores e síndicos de condomínios que devem ser atendidas pelo projeto Vaga Livre.

## 3.2 Escopo do produto

### 3.2.1 Nome do produto e seus componentes principais
O produto será denominado Vaga Livre. Ele terá diversos componentes (módulos) para atender às funcionalidades de gestão de vagas de estacionamento, incluindo:
* Módulo de Cadastro de Usuários (Moradores e Síndicos)
* Módulo de Cadastro e Gerenciamento de Vagas
* Módulo de Reserva de Vagas
* Módulo de Notificações e Comunicação

### 3.2.2 Missão do produto
Facilitar a gestão e transparência de reservas das vagas de estacionamento em condomínios, otimizando a organização, a comunicação entre moradores e síndicos, e a utilização do espaço disponível de forma eficiente.

### 3.2.3 Limites do produto
O Vaga Livre não se responsabiliza por:

* A segurança física dos veículos estacionados, que é de responsabilidade do condomínio.
* A resolução de conflitos diretos entre moradores.
* A gestão de vagas em áreas externas ao condomínio ou em outras propriedades.

### 3.2.4 Benefícios do produto

|  | Benefício | Valor para o Cliente |
|--------------------|------------------------------------|----------------------------------------|
|1	| Facilidade no cadastro de dados |	Essencial |
|2 | Facilidade na recuperação de informações | Recomendado | 
|3 | Segurança no cadastro de vagas de um condomínio | Essencial | 
|4	| Formalização do empréstimo/locação de vagas de estacionamento de um condomínio	| Essencial | 
|5	| Facilidade na busca de vagas de estacionamento disponíveis em um condomínio	| Essencial |  
|6	| Facilidade na escolha de condomínios de suas propriedades	| Recomendado | 
|7	| Facilidade em gerar renda extra com a locação de vagas de sua propriedade	| Desejável | 
|8	| Facilidade na comunicação entre os usuários envolvidos no processo de locação	| Desejável | 

## 3.3 Descrição geral do produto

### 3.3.1 Requisitos Funcionais

| Código | Requisito Funcional (Funcionalidade) | Descrição | Prioridade |
|--------------------|------------------------------------|----------------------------------------|--------|
| RF1 | O morador deve poder cadastrar suas vagas disponíveis para locação | O sistema deve permitir que o morador cadastre suas vagas, incluindo informações como número, tipo e localização. | Alta
| RF2 |	O morador deve poder visualizar e reservar vagas disponíveis para locação | O sistema deve permitir que o morador visualize as vagas disponíveis, filtre por critérios e reserve uma vaga. | Alta
| RF3	| O morador deve poder definir a disponibilidade de suas vagas para locação | O sistema deve permitir que o morador defina a disponibilidade da vaga em um calendário, com horários e recorrência. | Alta
| RF4	| O síndico deve poder cadastrar e gerenciar os moradores do condomínio | O sistema deve permitir que o síndico cadastre e gerencie informações dos moradores, incluindo dados do veículo e número da vaga. | Alta
| RF5	| O síndico deve poder visualizar o histórico de locações | O sistema deve permitir que o síndico visualize um histórico de locações, com filtros por morador e período. | Média
| RF6	| O síndico deve receber notificações de ocorrências registradas pelos moradores | O sistema deve permitir que os moradores registrem ocorrências e enviem notificações ao síndico. | Média
| RF7	| O síndico deve poder gerar relatórios de uso das vagas | O sistema deve gerar relatórios com dados de uso das vagas para o síndico. | Baixa
| RF8	| O sistema deve permitir o cadastro e login de moradores e síndicos | O sistema deve permitir que moradores e síndicos criem contas com informações pessoais e façam login de forma segura. | Alta
| RF9	| O sistema deve permitir o cadastro de condomínios | O sistema deve permitir que o síndico cadastre informações do condomínio, como nome, endereço e número de vagas. | Alta
| RF10	| O morador deve poder gerenciar sua conta | O sistema deve permitir que o morador edite suas informações pessoais, altere senha e visualize seu histórico de locações. | Alta
| RF11	| O morador deve poder visualizar as vagas disponíveis e ocupadas em tempo real | O sistema deve exibir um mapa ou lista das vagas, indicando quais estão disponíveis e quais estão ocupadas. | Média
| RF12	| O sistema deve atualizar a disponibilidade das vagas automaticamente | O sistema deve atualizar a disponibilidade das vagas em tempo real, com base nas reservas e ocupações registradas. | Alta


### 3.3.2 Requisitos Não Funcionais

| Código | Requisito Não Funcional (Restrição) | Descrição
|--------------------|------------------------------------|-----------------------------|
| RNF1 | Performance de Busca | O sistema deve responder uma solicitação de pesquisa de vaga em até 2 segundos |
| RNF2 |	Concorrência de Usuários | O sistema deve ser capaz de processar até 2.000 solicitações simultâneas de usuários sem apresentar perda significativa de desempenho |
| RNF3 |	Escalabilidade | O sistema deve ser escalável para suportar o crescimento de usuários e condomínios sem apresentar perda significativa de desempenho |
| RNF4 |	Segurança da Autenticação | O sistema deve implementar autenticação protegida por senhas de no mínimo 8 caractéres e com no mínimo um caractér especial |
| RNF5 |	Segurança de Acesso | O sistema deve garantir que cada usuário tenha acesso apenas aos dados e funcionalidades relevantes para seu papel |
| RNF6 |	Usabilidade das Mensagens | O sistema deve fornecer mensagens claras e úteis para o usuário, como confirmações de ações e erros, com instruções para correção |
| RNF7 |	Usabilidade da Interface | O sistema deve ter interface intuitiva e priorizar a versão mobile  |
| RNF8 |	Confiabilidade e Backup | O sistema deve realizar backups automáticos diários e garantir que dados possam ser recuperados em caso de falha. |
| RNF9 |	Facilidade de Manutenção | O sistema deve permitir a implementação de atualizações e correções de bugs sem interrupções significativas no serviço. |
| RNF10 |	Monitoramento e Logs | O sistema deve manter logs detalhados de erros e eventos importantes para análise de desempenho e segurança. |
| RNF11 |	Compatibilidade | O sistema deve ser compatível com diversos dispositivos (desktop, tablet e smartphones) e navegadores (Chrome, Firefox, Safari, Edge). |


### 3.3.3 Usuários 

| Ator | Descrição |
|--------------------|------------------------------------|
| Morador |	Responsável por cadastrar, gerenciar e alugar vagas, além de se comunicar com outros moradores. |
| Síndico |	Responsável por gerenciar os moradores, visualizar transações, receber notificações e gerar relatórios. |

## 3.4 Modelagem do Sistema

### 3.4.1 Diagrama de Casos de Uso
O diagrama de casos de uso ilustra as interações entre os atores (moradores e síndicos) e o sistema Vaga Livre.

#### Figura 1: Diagrama de Casos de Uso do Sistema.
![Sem título](https://github.com/user-attachments/assets/e2e274aa-4861-40cc-8c19-08fedee0f85a)
fonte: Elaboração Própria.
 
### 3.4.2 Descrições de Casos de Uso

### CSU01 – Cadastrar vaga
Sumário: Permite que o Morador cadastre uma vaga sua no sistema, informando os dados básicos da vaga.
Ator Primário: Morador
Pré-condições: O Morador deve estar autenticado.
Fluxo Principal:
 1. O Morador acessa a funcionalidade de cadastro de vaga.
 2. O Sistema exibe um formulário para preenchimento.
 3. O Morador informa os dados da vaga (ex: código, descrição, localização).
 4. O Sistema valida os dados e salva a vaga.
 5. O Sistema exibe uma mensagem de sucesso.
Fluxos Alternativos:
 4a. Dados inválidos: o sistema exibe mensagem de erro e solicita correção.

### CSU02 – Alterar Vaga
Sumário: Permite que o Morador modifique os detalhes de uma vaga previamente cadastrada, como descrição, código e/ou definir ou alterar os períodos de disponibilidade para reserva.
Ator Primário: Morador
Pré-condições: Morador autenticado e com ao menos uma vaga cadastrada.
Fluxo Principal:
 1. O Morador seleciona a vaga que deseja alterar.
 2. O Sistema exibe um formulário contendo os detalhes atuais da vaga (descrição, código, etc.) e as opções para modificar a disponibilidade (data inicial, final, preço).
 3. O Morador modifica os campos desejados e confirma as alterações.
 4. O Sistema valida e salva a disponibilidade.
Fluxos Alternativos:
 1a. O Morador não possui vagas cadastradas: O Sistema informa que o morador não tem vagas para alterar e encerra o caso de uso.

### CSU03 – Visualizar vagas disponíveis
Sumário: Permite que o Morador veja as vagas disponíveis para reserva no condomínio.
Ator Primário: Morador
Pré-condições: Morador autenticado.
Fluxo Principal:
 1. O Morador acessa o menu de visualização de vagas.
 2. O Sistema exibe uma lista de vagas disponíveis com filtros por data e preço.

### CSU04 – Fazer reserva
Sumário: Permite que o Morador realize a reserva de uma vaga disponível.
Ator Primário: Morador
Pré-condições: Morador autenticado.
Fluxo Principal:
 1. O Morador acessa a opção de Visualizar vagas disponíveis.
 2. O Morador escolhe uma vaga e clica em "Reservar".
 3. O Sistema registra a reserva e exibe mensagem de sucesso.
 4. Inclusões: Inclui Visualizar vagas disponíveis

### CSU05 – Cancelar reserva
Sumário: Permite ao Morador cancelar uma reserva que tenha feito anteriormente.
Ator Primário: Morador
Pré-condições: Morador autenticado com reserva ativa.
Fluxo Principal:
 1. O Morador acessa Visualizar suas reservas.
 2. O Morador seleciona a reserva e clica em "Cancelar".
 3. O Sistema atualiza o status e confirma o cancelamento.
Inclusões: Inclui Visualizar suas reservas

### CSU06 – Visualizar suas reservas
Sumário: Permite que o Morador visualize todas as reservas feitas por ele.
Ator Primário: Morador
Pré-condições: Morador autenticado.
Fluxo Principal:
 1. O Morador acessa o menu de reservas.
 2. O Sistema exibe a lista com detalhes de cada reserva.

### CSU07 – Visualizar suas vagas
Sumário: Permite que o Morador veja a lista de vagas cadastradas por ele.
Ator Primário: Morador
Pré-condições: Morador autenticado.
Fluxo Principal:
 1. O Morador acessa o menu de “Minhas Vagas”.
 2. O Sistema exibe a lista de vagas cadastradas pelo usuário.

### CSU08 – Cadastrar condomínio
Sumário: Permite que o Síndico cadastre um novo condomínio no sistema.
Ator Primário: Síndico
Pré-condições: Síndico autenticado.
Fluxo Principal:
 1. O Síndico acessa a opção de cadastro de condomínio.
 2. O Sistema exibe o formulário.
 3. O Síndico preenche os dados e confirma.
 4. O Sistema valida e salva o novo condomínio.

### CSU09 – Gerenciar moradores
Sumário: Permite que o Síndico aprove ou remova moradores do condomínio.
Ator Primário: Síndico
Pré-condições: Síndico autenticado.
Fluxo Principal:
 1. O Síndico acessa o menu de moradores.
 2. O Sistema exibe a lista de moradores com opções de aprovação ou exclusão.
 3. O Síndico executa a ação desejada.

### CSU10 – Visualizar todas as reservas do condomínio
Sumário: Permite que o Síndico acompanhe todas as reservas feitas dentro do seu condomínio.
Ator Primário: Síndico
Pré-condições: Síndico autenticado.
Fluxo Principal:
 1. O Síndico acessa o menu de reservas.
 2. O Sistema exibe a lista de todas as reservas do condomínio.

### 3.4.3 Diagrama de Classes 

A Figura 2 apresenta o diagrama de classes do sistema, que representa as principais entidades envolvidas no Vaga Livre. O sistema permite o gerenciamento de usuários (síndicos e moradores), cadastro de condomínios e suas respectivas vagas, além de funcionalidades como locação e reserva de vagas.

#### Figura 2: Diagrama de Classes do Sistema.
 
![Untitled Diagram (2)](https://github.com/user-attachments/assets/915c40f1-255c-4968-9747-cf3f34b9f293)
fonte: Elaboração Própria.


### 3.4.4 Descrições das Classes 

| # | Nome | Descrição |
|--------------------|------------------------------------|----------------------------------------|
| 1	|	Condominio |	Representa um condomínio, contendo informações como nome e endereço. Cada condomínio pode ter vários usuários associados. |
| 2	| Usuario |	Classe base para os perfis de Morador e Síndico. Armazena informações comuns como nome, email, senha e telefone. |
| 3 |	Morador |	Subclasse de Usuario. Pode cadastrar vagas, disponibilizar vagas para reserva e solicitar reservas em vagas de outros moradores. |
| 4 |	Síndico |	Subclasse de Usuario. Possui permissões administrativas como aprovação ou rejeição de reservas e gestão de usuários. |
| 5	|	Vaga |	Representa uma vaga de estacionamento pertencente a um morador. Pode ser disponibilizada para uso por outros moradores. |
| 6	| Disponibilidade	| Representa um intervalo de tempo em que uma vaga estará disponível para reserva, junto com seu preço. |
| 7	| Reserva	| Representa a solicitação de um morador para utilizar uma vaga disponível. Possui status que indica se foi aceita, rejeitada ou está pendente. |
