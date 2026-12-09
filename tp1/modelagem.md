## Especificação dos Requisitos e Modelo Conceitual
### Minimundo:
O minimundo é descrito como uma organização (privada ou pública) que deseja organizar e gerenciar de forma mais efetiva a integração de novos integrantes. A organização pode ter vários setores (departamentos, coordenação, diretorias etc.) que podem estar vinculados e gerenciar recursos e infraestrutura.

Todos os membros possuem um vínculo institucional com pelo menos um setor. Membros veteranos podem atuar como mentores, acompanhando novos integrantes durante o período de adaptação. Para cada perfil de ingresso, a organização define etapas de integração: leituras, treinamentos e tarefas práticas.

É necessário a construção de um sistema que facilite a integração de novos integrantes de organizações reduzindo o tempo e a dificuldade de adaptação.
O sistema deve oferecer:

* Um mapeamento da estrutura da organização, como hierarquia de setores e/ou departamentos e seus responsáveis;

* Informações sobre a organização dos fluxos internos (processos administrativos, acesso a sistemas etc.);
* Vincular o novo membro a um tutor ou chefe de departamento/setor para direcionar e sanar dúvidas relacionadas ao departamento/setor;
* Apresentar roteiros das atividades obrigatórias conforme perfil do novo integrante, permitindo acompanhar prazos e obrigações.

Esse sistema vai servir para qualquer tipo de organização: empresas, instituições públicas, universidades. E por isso é preciso ter um administrador da organização para controlar partes do sistema.

O administrador terá acesso a criação de departamentos e a designação de gerentes do departamento.

Os gerentes dos departamentos poderão administrar somente 1 departamento e poderão desguinar tutores criar treinamentos e atividades práticas, assim como, avaliar a evolução dos novos integrantes.

Um único tutor poderá acompanhar mais de um novo integrante daquele departamento/setor.

O novo integrante será associado a somente um departamento, e assim irá ter acesso aos treinamentos ofertados por aquele departamento.

Como forma de fomento a realização dos treinamentos, terá um ranking de conhecimento baseado na quantidade de cursos concluídos entre os integrantes de todos os departamentos.

### Tabela de Requisitos do Banco de Dados:
| #RBD  | Nome RBD                                            | Descrição RBD                                                                                                                                                |
| ----- | --------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| RBD01 | Armazenar as informações da organização             | Armazenar os atributos da organização que irá usar o sistema (cnpj, nome, tipo, quando foi criada, administrador que gerencia a organização, quantidade de funcionários.)                       |
| RBD02 | Armazenar as informações do administrador do sistema | Armazenar os atributos do administrador do sistema (código identificador, nome, cpf, data de nascimento, especialidade.)  |
| RBD03 | Armazenar os departamentos e seus atributos         | Armazenar cada departamento da organização (código do departamento, nome, sigla, gerente do departamento, contato (e-mail e telefone), quantidade de funcionários)                                                           |
| RBD04 | Armazenar os gerentes dos departamentos             | Armazenar os gerentes dos departamentos com sua designação (matrícula, nome, cpf, data de nascimento, especialidade)   
| RBD05 | Armazenar informações dos tutores            | Armazenar os dados dos tutores de cada departamento (código identificador, nome, cpf, cargo, departamento que ele está incluído, quantidade de novos integrantes que está responsável)                   |                                                                |
| RBD06 | Armazenar os cursos de cada departamento            | Armazenar os cursos de cada departamento (código do curso, nome, carga horária, departamento que ele está incluído)                   |
| RBD07 | Armazenar os professores de cada curso              | Armazenar os professores de cada curso, associando quais cursos que leciona (código professor, nome, cpf, data de nascimento, especialidade)                                                    |
| RBD08 | Armazenar os integrantes da instituição             | Armazenar os integrantes da organização, com sua associação com o departamento (matricula, nome, cpf, data de nascimento, e-mail, contato, cargo ou vínculo, departamento que ele está incluído, tutor, status da integração, data prevista para fim da integração)           |
| RBD09 | Armazenar o ranking de conhecimento                 | Armazenar o ranking de conhecimento dos integrantes (cpf do integrante, quantidade de cursos concluidos, posição no ranking, carga horária total de cursos estudados)                                 |
| RBD10 | Armazenar o progresso dos cursos dos integrantes    | Armazenar o progresso dos cursos feitos pelos integrantes (entidade fraca) (cpf do integrante, código do curso, progresso, concluído (True or False)) |



## MER (texto/tabela com entidades, atributos, chaves, relacionamentos, regras)

**Termos usados:** `(PK)` chave primária, `(FK)` chave estrangeira, **(derivado)** atributo calculável a partir de outros dados, `(mín,máx)` ao lado de uma entidade indica a quantidade de relacionametos que ela pode possuir, **(multivalorado)** indica atributo não atômico(possue N valores).

### Entidades e seus atributos

| Entidade | Atributos | Chaves e observações |
|---|---|---|
| **Organização** | `cnpj`, `nome`, `tipo`, `data_criacao`, `id_admin`, `quant_func` **(derivado)** | PK: `cnpj`. FK: `id_admin` → Administrador |
| **Administrador** | `id_admin`, `nome`, `cpf`, `data_nasc`, `especialidade` | PK: `id_admin`. `cpf` único. Não é Integrante |
| **Departamento** | `id_departamento`, `nome`, `sigla`, `email`, `telefone`, `quant_func_dep` **(derivado)**, `cnpj`, `id_gerente` | PK: `id_departamento`. FKs: `cnpj` → Organização; `id_gerente` → Gerente |
| **Integrante** (supertipo) | `matricula`, `nome`, `cpf`, `data_nasc`, `telefone` **(multivalorado)**, `email`, `cargo`, `id_departamento` | PK: `matricula`. `cpf` único. FK: `id_departamento` → Departamento |
| **Tutor** (subtipo) | `matricula`, `quant_maxima_integrantes`, `quant_integrantes` **(derivado)** | PK/FK: `matricula` → Integrante.|
| **Gerente** (subtipo) | `matricula`, `especialidade` | PK/FK: `matricula` → Integrante |
| **Professor** (subtipo) | `matricula`, `especialidade` | PK/FK: `matricula` → Integrante|
| **Curso** (entidade **fraca** de Departamento) | `id_departamento`, `numero_curso`, `nome`, `carga_horaria` | PK composta: `id_departamento` (FK identificadora) + `numero_curso` (chave parcial, 1, 2, 3... dentro de cada departamento)|

### Hierarquia (generalização/especialização)

**Integrante** → **Tutor**, **Gerente**, **Professor**
- **Parcial:** existem integrantes que não são de nenhum subtipo (integrantes comuns).
- **Estratégia de mapeamento (justificativa):** uma tabela para o supertipo e **uma tabela por subtipo**, com a PK do subtipo sendo também FK do supertipo.
  - A tabela única com coluna "tipo" não serve, porque geraria muitos campos com NULL para integrantes comuns.
  - Tabelas só de subtipos repetiriam `nome`, `cpf` e demais atributos comuns.
  - Os subtipos têm atributos e relacionamentos próprios (Tutor acompanha, Gerente gerencia, Professor leciona), e as FKs apontam direto para a tabela do subtipo correto.

### Relacionamentos

| # | Relacionamento | Entidade A (mín,máx) | Entidade B (mín,máx) | Tipo | Atributos do relacionamento |
|---|---|---|---|---|---|
| 1 | ADMINISTRA | Organização (1,1) | Administrador (1,1) | 1:1 | |
| 2 | POSSUI | Organização (0,N) | Departamento (1,1) | 1:N | |
| 3 | GERENCIA | Departamento (0,1) | Gerente (0,1) | 1:1 |  |
| 4 | LOTA | Departamento (0,N) | Integrante (1,1) | 1:N | |
| 5 | OFERECE | Departamento (0,N) | Curso (1,1) | 1:N | |
| 6 | LECIONA | Professor (0,N) | Curso (0,N) | N:M | `data_inicio` |
| 7 | CURSA | Integrante (0,N) | Curso (0,N) | N:M | `data_inicio`, `data_conclusao`, `progresso`|
| 8 | ACOMPANHA | Tutor (0,N) | Integrante (0,1) | 1:N | |


### Regras

-  A Organização tem exatamente 1 Administrador, e cada Administrador administra apenas 1 Organização. O Administrador **não** é Integrante.
-  A Organização tem N Departamentos, e cada Departamento pertence a exatamente 1 Organização.
-  Somente o Administrador cria Departamentos e designa Gerentes. **(regra de aplicação)**
-  Cada Departamento tem exatamente 1 Gerente, e cada Gerente gerencia somente 1 Departamento, o mesmo em que está lotado.
-  O Administrador não cria cursos; somente o Gerente do departamento cria cursos e atividades práticas. **(regra de aplicação)**
-  Todo Integrante pertence a **exatamente 1** Departamento.
-  A hierarquia de Integrante é parcial; um integrante pode ou não pertencer a um subtipo.
-  Um Tutor acompanha N novos integrantes; cada novo integrante tem no máximo 1 Tutor. Tutor e integrante devem ser do **mesmo** Departamento.
-  O Tutor é designado por um Gerente do mesmo Departamento.
-  Cada Curso pertence a 1 Departamento, e `numero_curso` é único dentro do Departamento (entidade fraca).
-  Cada Curso tem N Professores; um Professor pode lecionar N cursos. Todo Professor é Integrante.
-  Um Integrante pode cursar N cursos, e um curso pode ser cursado por N integrantes. `progresso` varia de 0 a 100.


## DER (imagem legível, notação Chen ou Crow’s Foot)

[Link para o arquivo draw.io](https://viewer.diagrams.net/?tags=%7B%7D&lightbox=1&viewer-ui=classic&highlight=0000ff&edit=_blank&layers=1&nav=1&title=Diagrama%20Entidade-Relacionamento&dark=auto#Uhttps%3A%2F%2Fdrive.google.com%2Fuc%3Fid%3D1zUQhJ_QU7Mr0MnwHlc_xT4Nyfjtw8QE3%26export%3Ddownload)

![Diagrama Entidade-Relacionamento](https://drive.google.com/uc?export=view&id=1c0Ab3GHWcr4oQeoSFMJ398pI2Gr_Qnba)

## Esquema Relacional (tabelas, colunas, PK/FK, observações)
### Organização
| CNPJ_(PK) | Nome | Tipo | Data_criacao | id_admin_(FK/UNIQUE) → Administrador |
|:---:|---|---|:---:|:---:|
| | | | | | |

- O atributo Quant_func é do tipo derivado e não é armazenado na tabela Organização.

### Administrador
| id_admin_(PK) | Nome | CPF_(UNIQUE) | Data_nasc | Especialidade |
|:---:|---|---|---|---|
| | | | | |

### Departamento
| id_depart_(PK) | Nome | Telefone | Sigla | Email | Matricula_gerente_(FK/UNIQUE) → Gerente| CNPJ_(FK) → Organização |
|:---:|---|:---:|:---:|:---|:---:|:---:|
| | | | | | | | |
| | | | | | | | |

- O atributo Quant_func_dep é do tipo derivado e não é armazenado na tabela Departamento.

### Integrante
| Matricula_(PK) | CPF_(UNIQUE) | Nome | Data_nasc | Cargo | Email | id_depart_(FK) → Departamento |
|:---:|:---:|:---|:---:|:---|:---:|:---:|
| | | | | | | | |
| | | | | | | | |


### Telefone (Multivalorado)
| Matricula_(PK/FK) → Integrante | Telefone_(PK)|
|:---:|:---:|
| | | | | | | | |
| | | | | | | | |

- O Tabela Telefone é do tipo multivalorado (cada integrante pode ter mais de um telefône).


### Tutor
| Matricula_(PK/FK) → Integrante | Quant_máxima_integrante |
|:---:|:---:|
| | |
| | |

- O atributo Quant_integrantes é do tipo derivado e não é armazenado na tabela Tutor.

### Gerente
| Matricula_(PK/FK) → Integrante | Especialidade |
|:---:|:---:|
| | |
| | |

### Professor
| Matricula_(PK/FK) → Integrante | Especialidade |
|:---:|:---|
| | |
| | |


### Curso
| id_departamento_(PK/FK) → Departamento | Num_curso_(PK) | Nome | Carga_horária |
|:---:|:---:|:---|:---:|
| | | | | |
| | | | | |

- Curso é entidade fraca: depende de Departamento para ser identificado. Sua PK é composta por (id_departamento, Num_curso).


### Leciona
| Matricula_professor_(PK/FK) → Professor | Num_curso_(PK/FK) → Curso | data_inicio |
|:---:|:---:|:---:|
| | | |
| | | |

- A tabela Curso possui chave primária composta por (id_departamento, Num_curso).

### Cursa
| Matricula_integrante_(PK/FK) → Integrante | Num_curso_(PK/FK) → Curso | data_inicio | data_conclusao | progresso |
|:---:|:---:|:---:|:---:|:---:|
| | | | | |
| | | | | |

- A tabela Curso possui chave primária composta por (id_departamento, Num_curso).

### Acompanha
| Matricula_integrante_(PK/FK) → Integrante | Matricula_Tutor_(FK) → Tutor |
|:---:|:---:|
| | | | | | |
| | | | | | |


## Normalização (DFs + 1FN/2FN/3FN com justificativa)
### DFs
A maior parte das tabelas utiliza chaves primárias únicas(não compostas), eliminando a existência de dependências parciais, ou seja, predomina nas tabelas depências funcionais e funcionais totais.<br>
Todas os atributos chaves determinam os demais atributos não_chaves:
- **Organizacao**: `CNPJ` →  `Nome`, `Tipo`, `Data_criacao`, `id_admin`
- **Administrador** : `id_admin` → `Nome`, `CPF`, `Data_nasc`, `Especialidade`
- **Departamento**: `id_depart` → `Nome`, `Telefone`, `Sigla`,  `Email`, `Matricula_gerente`, `CNPJ`
- **Integrante**:  `Matricula` → `CPF`, `Nome`, `Data_nasc`, `Cargo`, `Email`, `id_depart`
- **Telefone**: `Matricula`, `Telefone` → (nenhum atributo não-chave; a tabela só tem a PK composta)
- **Tutor**: `Matricula` → `Quant_maxima_integrante`
- **Gerente**: `Matricula` → `Especialidade`
- **Professor**: `Matricula` → `Especialidade`
- **Curso**: `id_departamento`, `Num_curso` → `Nome`, `Carga_horaria`
- **Leciona**: `Matricula_professor`, `Num_curso` → `data_inicio`
- **Cursa**: `Matricula_integrante`,  `Num_curso` → `data_inicio`, `data_conclusao`, `progresso`
- **Acompanha**: `Matricula_integrante` → `Matricula_tutor` <br>

A tabela Cursa possui chave composta(`matricula_integrante` e `Num_curs`), mas todo atributo depende integralmente da junção dessas duas chaves primárias, e não apenas de uma, excluindo dependência parcial.<br>
Os atributos não-chaves de todas as tabelas(ex.: `Departamento` com `Matricula_gerente` e `CNPJ_`) não determinam outros atributos, excluindo dependências transitivas.

### 1FN
Tivemos apenas **um problema** com atributos multivalorados, esse sendo `telefone` da tabela `Integrante`. Para solucionar, criamos uma tabela apenas para esse atributo: `Telefone`, que guarda os telefones de baseado na matrícula. Assim, as tabelas estão de acordo com a **1FN**.

### 2FN
As tabelas que possuem chaves composta(`Cursa` e `Leciona`) definem todos os atributos não-chaves da própria tabela, não havendo dependências parciais. Ao criar as tabelas, colocamos na tabela `Cursa` também o atributo `id_departamento`, isso causou uma dependência parcial, pois esse atributo dependia apenas da chave primária `Matrícula`, já que todo integrante só poderia participar de cursos do mesmo departamento. Para resolver, tiramos o atributo `id_departamento`, que está na tabela `Integrante`, resolvendo o problema da 2FN. Assim, as tabelas estão também dentro da **2FN**.

### 3FN
Como falado no tópico de DFs, todas os atributos não-chaves dependem exclusivamente da chave primária ou da junção de chaves primárias. Quando criamos a entidade `Cursa` tínhamos um atributo `concluido` que dependia de outro atributo não chave, criando uma dependência transitiva, depois que perecebemos excluímos esse atributo. Assim, todas as tabelas estão de acordo com a **3FN**.




## Amostra mínima de dados (5–10 tuplas relevantes) em formato de tabela



## 3–5 consultas em linguagem natural que o BD deve responder

### Consulta 1

**Consulta:** Quantas organizações foram criadas antes de 2020?

**Como o modelo responde:** A entidade Organização possui o atributo data_criacao, que permite identificar a data que a organização foi criada e, consequentemente, filtrar organizações por data, incluindo aquelas criadas antes de 2020.

### Consulta 2

**Consulta:** Quantos departamentos possuem mais de 10 funcionários?

**Como o modelo responde:** O atributo derivado `quant_func` da entidade Departamento é calculado pela contagem dos integrantes vinculados a cada departamento por meio do atributo `id_departamento` da entidade Integrante. Selecionam-se os departamentos com `quant_func > 10` e conta-se quantos atendem a essa condição, obtendo a quantidade de departamentos que possuem mais de 10 funcionários.

### Consulta 3

**Consulta:** Quantos integrantes nasceram em dezembro?

**Como o modelo responde:** A entidade Integrante possui o atributo data_nasc, que indica a data de nascimento de cada integrante, e permite que sejam filtrados integrantes nascidos no mês de dezembro.
