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
| RBD06 | Armazenar os cursos de cada departamento            | Armazenar os cursos de cada departamento (código do curso, nome, carga horária, departamento que ele está incluído, professor que leciona)                   |
| RBD07 | Armazenar os professores de cada curso              | Armazenar os professores de cada curso, associando qual curso que leciona (código professor, nome, cpf, data de nascimento, especialidade)                                                    |
| RBD08 | Armazenar os integrantes da instituição             | Armazenar os integrantes da organização, com sua associação com o departamento (matricula, nome, cpf, data de nascimento, e-mail, contato, cargo ou vínculo, departamento que ele está incluído, tutor, status da integração, data prevista para fim da integração)           |
| RBD09 | Armazenar o ranking de conhecimento                 | Armazenar o ranking de conhecimento dos integrantes (cpf do integrante, quantidade de cursos concluidos, posição no ranking, carga horária total de cursos estudados)                                 |
| RBD10 | Armazenar o progresso dos cursos dos integrantes    | Armazenar o progresso dos cursos feitos pelos integrantes (entidade fraca) (cpf do integrante, código do curso, progresso, concluído (True or False)) |



## MER (texto/tabela com entidades, atributos, chaves, relacionamentos, regras)

**Termos usados:** `(PK)` chave primária, `(FK)` chave estrangeira, *(derivado)* atributo calculável a partir de outros dados, `(mín,máx)` ao lado de uma entidade indica a quantidade que .

### Entidades e seus atributos

| Entidade | Atributos | Chaves e observações |
|---|---|---|
| **Organização** | `cnpj`, `nome`, `tipo`, `data_criacao`, `id_admin`, `quant_func` *(derivado)* | PK: `cnpj`. FK: `id_admin` → Administrador |
| **Administrador** | `id_admin`, `nome`, `cpf`, `data_nasc`, `especialidade` | PK: `id_admin`. `cpf` único. Não é Integrante |
| **Departamento** | `id_departamento`, `nome`, `sigla`, `email`, `telefone`, `quant_func_dep` *(derivado)*, `cnpj`, `id_gerente` | PK: `id_departamento`. FKs: `cnpj` → Organização; `id_gerente` → Gerente |
| **Integrante** (supertipo) | `matricula`, `nome`, `cpf`, `data_nasc`, `telefone`, `email`, `cargo`, `id_departamento` | PK: `matricula`. `cpf` único. FK: `id_departamento` → Departamento |
| **Tutor** (subtipo) | `matricula`, `quant_maxima_integrantes`, `quant_integrantes` *(derivado)* | PK/FK: `matricula` → Integrante.|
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
| 2 | POSSUI | Organização (1,1) | Departamento (1,N) | 1:N | |
| 3 | GERENCIA | Departamento (1,1) | Gerente (1,1) | 1:1 |  |
| 4 | LOTA | Departamento (1,1) | Integrante (1,N) | 1:N | |
| 5 | OFERECE | Departamento (1,1) | Curso (0,N) | 1:N | |
| 6 | LECIONA | Professor (0,N) | Curso (0,N) | N:M | `data_inicio` |
| 7 | CURSA | Integrante (0,N) | Curso (0,N) | N:M | `data_inicio`, `data_conclusao`, `progresso`, `concluido` |
| 8 | ACOMPANHA | Tutor (0,1) | Integrante (0,N) | 1:N | |


### Regras

-  A Organização tem exatamente 1 Administrador, e cada Administrador administra apenas 1 Organização. O Administrador **não** é Integrante.
-  A Organização tem N Departamentos, e cada Departamento pertence a exatamente 1 Organização.
-  Somente o Administrador cria Departamentos e designa Gerentes. *(regra de aplicação)*
-  Cada Departamento tem exatamente 1 Gerente, e cada Gerente gerencia somente 1 Departamento, o mesmo em que está lotado.
-  O Administrador não cria cursos; somente o Gerente do departamento cria cursos e atividades práticas. *(regra de aplicação)*
-  Todo Integrante pertence a **exatamente 1** Departamento.
-  A hierarquia de Integrante é parcial; um integrante pode ou não pertencer a um subtipo.
-  Um Tutor acompanha N novos integrantes; cada novo integrante tem no máximo 1 Tutor. Tutor e integrante devem ser do **mesmo** Departamento.
-  O Tutor é designado por um Gerente do mesmo Departamento.
-  Cada Curso pertence a 1 Departamento, e `numero_curso` é único dentro do Departamento (entidade fraca).
-  Cada Curso tem N Professores; um Professor pode lecionar N cursos. Todo Professor é Integrante.
-  Um Integrante pode cursar N cursos, e um curso pode ser cursado por N integrantes. `progresso` varia de 0 a 100, `concluido` só é verdadeiro com `progresso = 100`, e `data_conclusao ≥ data_inicio`.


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
| Matricula_integrante_(PK/FK) → Integrante | Num_curso_(PK/FK) → Curso | data_inicio | data_conclusao | progresso | concluido |
|:---:|:---:|:---:|:---:|:---:|:---:|
| | | | | | |
| | | | | | |

- A tabela Curso possui chave primária composta por (id_departamento, Num_curso).

### Acompanha
| Matricula_integrante_(PK/FK) → Integrante | Matricula_Tutor_(FK) → Tutor |
|:---:|:---:|
| | | | | | |
| | | | | | |


## Normalização (DFs + 1FN/2FN/3FN com justificativa)



## Amostra mínima de dados (5–10 tuplas relevantes) em formato de tabela

### ADMINISTRADOR (2 tuplas)

| id_admin | nome | cpf | data_nasc | especialidade |
|---|---|---|---|---|
| 1 | Ricardo Menezes | 200.000.001-01 | 1976-03-08 | Gestão Empresarial |
| 2 | Patrícia Gondim | 200.000.002-02 | 1983-09-21 | Administração Pública |

### ORGANIZACAO (2 tuplas)

| cnpj | nome | tipo | data_criacao | id_admin | quant_func *(derivado)* |
|---|---|---|---|---|---|
| 33.333.333/0001-33 | Nordeste Digital Ltda. | Empresa privada | 2012-06-15 | 1 | 9 |
| 44.444.444/0001-44 | Fundação Cariri Futuro | Instituição pública | 2022-02-10 | 2 | 1 |

### DEPARTAMENTO (3 tuplas)

| id_departamento | nome | sigla | email | telefone | quant_func *(derivado)* | cnpj | id_gerente |
|---|---|---|---|---|---|---|---|
| D01 | Desenvolvimento de Software | DEV | dev@nordestedigital.exemplo.com | (88) 3600-0001 | 5 | 33.333.333/0001-33 | 2001 |
| D02 | Gestão de Pessoas | GP | gp@nordestedigital.exemplo.com | (88) 3600-0002 | 4 | 33.333.333/0001-33 | 2002 |
| D03 | Coordenação Pedagógica | CPE | cpe@caririfuturo.exemplo.org | (88) 3600-0003 | 1 | 44.444.444/0001-44 | 2003 |

### INTEGRANTE (10 tuplas)

| matricula | nome | cpf | data_nasc | telefone | email | cargo | id_departamento | matricula_tutor |
|---|---|---|---|---|---|---|---|---|
| 2001 | Henrique Barros | 100.000.001-01 | 1979-04-17 | (88) 98888-0001 | henrique.barros@exemplo.com | Gerente de Desenvolvimento | D01 | NULL |
| 2002 | Luciana Torres | 100.000.002-02 | 1981-12-22 | (88) 98888-0002 | luciana.torres@exemplo.com | Gerente de Gestão de Pessoas | D02 | NULL |
| 2003 | Antônio Sampaio | 100.000.003-03 | 1972-08-30 | (88) 98888-0003 | antonio.sampaio@exemplo.com | Coordenador Pedagógico | D03 | NULL |
| 2004 | Viviane Rocha | 100.000.004-04 | 1990-11-05 | (88) 98888-0004 | viviane.rocha@exemplo.com | Desenvolvedora Sênior | D01 | NULL |
| 2005 | Eduardo Franco | 100.000.005-05 | 1992-01-26 | (88) 98888-0005 | eduardo.franco@exemplo.com | Analista de Pessoas | D02 | NULL |
| 2006 | Camila Nunes | 100.000.006-06 | 1987-06-12 | (88) 98888-0006 | camila.nunes@exemplo.com | Engenheira de Software | D01 | NULL |
| 2007 | Gustavo Araújo | 100.000.007-07 | 1989-03-19 | (88) 98888-0007 | gustavo.araujo@exemplo.com | Analista de Treinamento | D02 | NULL |
| 2008 | Isabela Freitas | 100.000.008-08 | 2000-10-14 | (88) 98888-0008 | isabela.freitas@exemplo.com | Desenvolvedora Júnior | D01 | 2004 |
| 2009 | Thiago Mendes | 100.000.009-09 | 1998-05-03 | (88) 98888-0009 | thiago.mendes@exemplo.com | Assistente Administrativo | D02 | 2005 |
| 2010 | Larissa Cunha | 100.000.010-10 | 2003-12-09 | (88) 98888-0010 | larissa.cunha@exemplo.com | Estagiária de TI | D01 | 2004 |

### TUTOR (2 tuplas)

| matricula | quant_integrantes *(derivado)* |
|---|---|
| 2004 | 2 |
| 2005 | 1 |

### GERENTE (3 tuplas)

| matricula | especialidade |
|---|---|
| 2001 | Engenharia de Software e Gestão de Equipes |
| 2002 | Desenvolvimento Organizacional |
| 2003 | Gestão Pedagógica |

### PROFESSOR (2 tuplas)

| matricula | especialidade | numero_curso |
|---|---|---|
| 2006 | Engenharia de Software | 1 |
| 2007 | Treinamento Corporativo | 1 |

### CURSO (5 tuplas)

| id_departamento | numero_curso | nome | carga_horaria | matricula_professor |
|---|---|---|---|---|
| D01 | 1 | Onboarding Técnico e Ferramentas | 6 | 2006 |
| D01 | 2 | Git e Versionamento | 4 | 2006 |
| D01 | 3 | Segurança no Desenvolvimento | 8 | 2006 |
| D02 | 1 | Cultura e Valores da Organização | 3 | 2007 |
| D02 | 2 | Processos Administrativos Internos | 5 | 2007 |

### LECIONA (5 tuplas)

| matricula_professor | id_departamento | numero_curso | data_inicio |
|---|---|---|---|
| 2006 | D01 | 1 | 2026-01-12 |
| 2006 | D01 | 2 | 2026-01-12 |
| 2006 | D01 | 3 | 2026-02-02 |
| 2007 | D02 | 1 | 2026-01-19 |
| 2007 | D02 | 2 | 2026-02-09 |

### CURSA (7 tuplas)

| matricula | id_departamento | numero_curso | data_inicio | data_conclusao | progresso | concluido |
|---|---|---|---|---|---|---|
| 2008 | D01 | 1 | 2026-02-02 | 2026-02-06 | 100 | TRUE |
| 2008 | D01 | 2 | 2026-02-09 | NULL | 70 | FALSE |
| 2008 | D01 | 3 | 2026-03-02 | NULL | 25 | FALSE |
| 2009 | D02 | 1 | 2026-02-04 | 2026-02-05 | 100 | TRUE |
| 2009 | D02 | 2 | 2026-02-16 | 2026-03-06 | 100 | TRUE |
| 2010 | D01 | 1 | 2026-02-03 | 2026-02-10 | 100 | TRUE |
| 2010 | D01 | 2 | 2026-02-12 | NULL | 0 | FALSE |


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
