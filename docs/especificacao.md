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
Como observado no diagrama de casos de uso da Figura 1, a secretária poderá gerenciar as matrículas e professores no sistema, enquanto o coordenador, além dessas funções, poderá gerenciar os cursos de aperfeiçoamento.

#### Figura 1: Diagrama de Casos de Uso do Sistema.

![dcu](https://github.com/user-attachments/assets/41f6b731-b44e-43aa-911f-423ad6198f47)
 
### 3.4.2 Descrições de Casos de Uso

Cada caso de uso deve ter a sua descrição representada nesta seção. Exemplo:

#### Gerenciar Professor (CSU01)

Sumário: A Secretária realiza a gestão (inclusão, remoção, alteração e consulta) dos dados sobre professores.

Ator Primário: Secretária.

Ator Secundário: Coordenador.

Pré-condições: A Secretária deve ser validada pelo Sistema.

Fluxo Principal:

1) 	A Secretária requisita manutenção de professores.
2) 	O Sistema apresenta as operações que podem ser realizadas: inclusão de um novo professor, alteração de um professor, a exclusão de um professor e a consulta de dados de um professor.
3) 	A Secretária seleciona a operação desejada: Inclusão, Exclusão, Alteração ou Consulta, ou opta por finalizar o caso de uso.
4) 	Se a Secretária desejar continuar com a gestão de professores, o caso de uso retorna ao passo 2; caso contrário o caso de uso termina.

Fluxo Alternativo (3): Inclusão

a)	A Secretária requisita a inclusão de um professor. <br>
b)	O Sistema apresenta uma janela solicitando o CPF do professor a ser cadastrado. <br>
c)	A Secretária fornece o dado solicitado. <br>
d)	O Sistema verifica se o professor já está cadastrado. Se sim, o Sistema reporta o fato e volta ao início; caso contrário, apresenta um formulário em branco para que os detalhes do professor (Código, Nome, Endereço, CEP, Estado, Cidade, Bairro, Telefone, Identidade, Sexo, Fax, CPF, Data do Cadastro e Observação) sejam incluídos. <br>
e)	A Secretária fornece os detalhes do novo professor. <br>
f)	O Sistema verifica a validade dos dados. Se os dados forem válidos, inclui o novo professor e a grade listando os professores cadastrados é atualizada; caso contrário, o Sistema reporta o fato, solicita novos dados e repete a verificação. <br>

Fluxo Alternativo (3): Remoção

a)	A Secretária seleciona um professor e requisita ao Sistema que o remova. <br>
b)	Se o professor pode ser removido, o Sistema realiza a remoção; caso contrário, o Sistema reporta o fato. <br>

Fluxo Alternativo (3): Alteração

a)	A Secretária altera um ou mais dos detalhes do professor e requisita sua atualização. <br>
b)	O Sistema verifica a validade dos dados e, se eles forem válidos, altera os dados na lista de professores, caso contrário, o erro é reportado. <br>
 
Fluxo Alternativo (3): Consulta

a)	A Secretária opta por pesquisar pelo nome ou código e solicita a consulta sobre a lista de professores. <br>
b)	O Sistema apresenta uma lista professores. <br>
c)	A Secretária seleciona o professor. <br>
d)	O Sistema apresenta os detalhes do professor no formulário de professores. <br>

Pós-condições: Um professor foi inserido ou removido, seus dados foram alterados ou apresentados na tela.

### 3.4.3 Diagrama de Classes 

A Figura 2 mostra o diagrama de classes do sistema. A Matrícula deve conter a identificação do funcionário responsável pelo registro, bem com os dados do aluno e turmas. Para uma disciplina podemos ter diversas turmas, mas apenas um professor responsável por ela.

#### Figura 2: Diagrama de Classes do Sistema.
 
![image](https://github.com/user-attachments/assets/abc7591a-b46f-4ea2-b8f0-c116b60eb24e)


### 3.4.4 Descrições das Classes 

| # | Nome | Descrição |
|--------------------|------------------------------------|----------------------------------------|
| 1	|	Aluno |	Cadastro de informações relativas aos alunos. |
| 2	| Curso |	Cadastro geral de cursos de aperfeiçoamento. |
| 3 |	Matrícula |	Cadastro de Matrículas de alunos nos cursos. |
| 4 |	Turma |	Cadastro de turmas.
| 5	|	Professor |	Cadastro geral de professores que ministram as disciplinas. |
| ... |	... |	... |
