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

| Código | Requisito Não Funcional (Restrição) |
|--------------------|------------------------------------|
| RNF1 | O sistema deve responder uma solicitação de pesquisa de vaga em até 2 segundos |
| RNF2 |	O sistema deve ser capaz de processar até 2.000 solicitações simultâneas de usuários sem apresentar perda significativa de desempenho |
| RNF3 |	O sistema deve ser escalável para suportar o crescimento de usuários e condomínios sem apresentar perda significativa de desempenho |
| RNF4 |	O sistema deve implementar autenticação protegida por senhas de no mínimo 8 caractéres e com no mínimo um caractér especial |
| RNF5 |	O sistema deve garantir que cada usuário tenha acesso apenas aos dados e funcionalidades relevantes para seu papel |
| RNF6 |	O sistema deve fornecer mensagens claras e úteis para o usuário, como confirmações de ações e erros, com instruções para correção |
| RNF7 |	O sistema deve ter interface intuitiva e priorizar a versão mobile  |
| RNF8 |	O sistema deve realizar backups automáticos diários e garantir que dados possam ser recuperados em caso de falha. |
| RNF9 |	O sistema deve permitir a implementação de atualizações e correções de bugs sem interrupções significativas no serviço. |
| RNF10 |	O sistema deve manter logs detalhados de erros e eventos importantes para análise de desempenho e segurança. |
| RNF11 |	O sistema deve ser compatível com diversos dispositivos (desktop, tablet e smartphones) e navegadores (Chrome, Firefox, Safari, Edge). |


### 3.3.3 Usuários 

| Ator | Descrição |
|--------------------|------------------------------------|
| Morador |	Responsável por cadastrar, gerenciar e alugar vagas, além de se comunicar com outros moradores. |
| Síndico |	Responsável por gerenciar os moradores, visualizar transações, receber notificações e gerar relatórios. |

## 3.4 Modelagem do Sistema

### 3.4.1 Diagrama de Casos de Uso
O diagrama de casos de uso ilustra as interações entre os atores (moradores e síndicos) e o sistema Vaga Livre.

#### Figura 1: Diagrama de Casos de Uso do Sistema.

![Diagrama em branco - Página 1 (11)](https://github.com/user-attachments/assets/871a5a9f-08ce-4c12-a2e2-48914db33633)
fonte: Elaboração Própria.
 
### 3.4.2 Descrições de Casos de Uso

Cada caso de uso deve ter a sua descrição representada nesta seção. Exemplo:

#### Gerenciar Vagas (CSU01)

Sumário: O Síndico gerencia as vagas do condomínio, incluindo cadastro, edição e visualização.

Ator Primário: Síndico.

Pré-condições: O Síndico deve estar autenticado no sistema.

Fluxo Principal:

1) 	O Síndico solicita a gestão de vagas.
2) 	O Sistema exibe as operações disponíveis: cadastrar vaga, editar vaga, visualizar vagas.
3) 	O Síndico seleciona a operação desejada.
4) 	O Sistema executa a operação selecionada.
5) 	O Sistema exibe a tela de gestão de vagas.

Fluxo Alternativo (3): Cadastrar Vaga

a)	O Síndico solicita o cadastro de uma nova vaga. <br>
b)	O Sistema exibe um formulário para preencher os detalhes da vaga (número, tipo, localização, etc.). <br>
c)	O Síndico preenche o formulário e confirma. <br>
d)	O Sistema verifica a validade dos dados. <br>
e)	Se os dados forem válidos, o Sistema cadastra a vaga e exibe uma mensagem de sucesso. <br>
f)	Se os dados forem inválidos, o Sistema exibe uma mensagem de erro e solicita a correção. <br>

Fluxo Alternativo (3): Editar Vaga

a)	O Síndico seleciona uma vaga para editar. <br>
b)	O Sistema exibe os detalhes da vaga em um formulário editável. <br>
c) O Síndico modifica os dados e confirma. <br>
d) O Sistema verifica a validade dos dados. <br>
e) Se os dados forem válidos, o Sistema atualiza a vaga e exibe uma mensagem de sucesso. <br>
f) Se os dados forem inválidos, o Sistema exibe uma mensagem de erro e solicita a correção. <br>

Fluxo Alternativo (3): Visualizar Vagas

a)	O Síndico solicita a visualização das vagas. <br>
b)	O Sistema exibe uma lista de todas as vagas cadastradas. <br>
 
#### Reservar Vaga (CSU02)

Sumário: O Morador reserva uma vaga de estacionamento disponível para uso.

Ator Primário: Morador

Pré-condições: O Morador deve estar autenticado no sistema.

Fluxo Principal:

1) O Morador solicita a reserva de uma vaga.
2) O Sistema exibe as vagas disponíveis.
3) O Morador seleciona a vaga desejada e o período de reserva.
4) O Sistema verifica a disponibilidade da vaga no período selecionado.
5) Se a vaga estiver disponível, o Sistema confirma a reserva.
6) Se a vaga não estiver disponível, o Sistema informa ao morador.

Fluxo Alternativo (4): Vaga não disponível

a) O Sistema informa que a vaga selecionada não está disponível no período desejado. <br>
b) O Sistema oferece opções de vagas alternativas ou horários diferentes. <br>
c) O Morador escolhe uma nova opção ou cancela a reserva. <br>

Pós-condições: A vaga é reservada para o morador no período especificado, ou a reserva é cancelada.

#### Compartilhar Vaga (CSU03)

Sumário: O Morador compartilha sua vaga de estacionamento com outros moradores.

Ator Primário: Morador

Pré-condições: O Morador deve estar autenticado no sistema.

Fluxo Principal:

1) O Morador indica que deseja compartilhar sua vaga.
2) O Sistema exibe a vaga do Morador e solicita o período de disponibilidade.
3) O Morador especifica o período (data/hora inicial e final, recorrência).
4) O Sistema registra a disponibilidade da vaga para compartilhamento.

Fluxo Alternativo (4): Especificar Restrições

a) O Morador pode especificar restrições para o compartilhamento (ex: apenas para carros pequenos). <br>
b) O Sistema registra as restrições da vaga. <br>

Pós-condições: A vaga fica disponível para outros moradores no período especificado.

#### Locar Vaga (CSU04)

Sumário: O Morador aluga sua vaga para outro morador.

Ator Primário: Morador

Ator Secundário: Morador

Pré-condições: O Morador deve estar autenticado no sistema e ter uma vaga cadastrada para locação. O Morador que deseja alugar também deve estar autenticado.

Fluxo Principal:

1) O Morador que possui a vaga a ser alugada, a cadastra no sistema com o preço e a disponibilidade.
2) O Sistema notifica outros moradores sobre a vaga disponível para locação.
3) Outro Morador manifesta interesse em alugar a vaga.
4) O Sistema notifica o Morador que cadastrou a vaga sobre o interesse.
5) O Morador que cadastrou a vaga aceita ou recusa a solicitação de locação.
6) Se a solicitação for aceita, o Sistema registra a locação e atualiza a disponibilidade da vaga.

Fluxo Alternativo (5): Solicitação Recusada

a) O Morador que cadastrou a vaga recusa a solicitação de locação. <br>
b) O Sistema notifica o Morador interessado. <br>
c) A vaga permanece disponível para outros moradores. <br>

### 3.4.3 Diagrama de Classes 

A Figura 2 apresenta o diagrama de classes do sistema, que representa as principais entidades envolvidas no Vaga Livre. O sistema permite o gerenciamento de usuários (síndicos e moradores), cadastro de condomínios e suas respectivas vagas, além de funcionalidades como locação e reserva de vagas.

#### Figura 2: Diagrama de Classes do Sistema.
 
![Diagrama em branco - Página 1 (9)](https://github.com/user-attachments/assets/0307dd11-7658-4bd1-92da-4eaaacd86e4e)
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
