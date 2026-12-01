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
| RBD07 | Armazenar os professores de cada curso              | Armazenar os professores de cada curso, associando qual curso que leciona (código professor, nome, cpf, data de nascimento, especialidade, códico do curso)                                                    |
| RBD08 | Armazenar os integrantes da instituição             | Armazenar os integrantes da organização, com sua associação com o departamento (matricula, nome, cpf, data de nascimento, e-mail, contato, cargo ou vínculo, departamento que ele está incluído, tutor, status da integração, data prevista para fim da integração)           |
| RBD09 | Armazenar o ranking de conhecimento                 | Armazenar o ranking de conhecimento dos integrantes (cpf do integrante, quantidade de cursos concluidos, posição no ranking, carga horária total de cursos estudados)                                 |
| RBD10 | Armazenar o progresso dos cursos dos integrantes    | Armazenar o progresso dos cursos feitos pelos integrantes (entidade fraca) (cpf do integrante, código do curso, progresso, concluído (True or False)) |
| RBD11 | Armazenar dados dos processos internos para consulta    | Catalogar os processos organizacionais (identificador, título, objetivo, passo a passo, público-alvo, prazo médio e data de atualização) e os documentos de apoio (manuais, normativas e formulários, tipo, link/conteúdo e data de publicação) |

### Regras de negócio:
- A Organização só pode ter 1 Administrador
- A Organização pode ter N Departamentos
- Somente o Administrador pode criar Departamentos
- O Administrador não pode criar cursos
- Cada um dos departamentos só pode ter 1 Gerente
- Cada Departamento pode ter N Integrantes
- Cada Departamento pode ter N Cursos
- Cada Curso pode ter N Professores
- Um Professor também é um Integrante
- Cada Integrante pode fazer N Cursos
- Cada Integrante tem que estar em somente 1 Departamento
- Cada tutor pode ter N integrantes
- Cada integrante pode ter apenas 1 tutor

## MER (texto/tabela com entidades, atributos, chaves, relacionamentos, regras)

**Termos usados:** `(PK)` chave primária, `(FK)` chave estrangeira, *(derivado)* atributo calculável a partir de outros dados, `(mín,máx)` ao lado de uma entidade indica a quantidade que .

### Entidades e seus atributos

| Entidade | Atributos | Chaves e observações |
|---|---|---|
| **Organização** | `cnpj`, `nome`, `tipo`, `data_criacao`, `id_admin`, `quant_func` *(derivado)* | PK: `cnpj`. FK: `id_admin` → Administrador |
| **Administrador** | `id_admin`, `nome`, `cpf`, `data_nasc`, `especialidade` | PK: `id_admin`. `cpf` único. Não é Integrante |
| **Departamento** | `id_departamento`, `nome`, `sigla`, `email`, `telefone`, `quant_func` *(derivado)*, `cnpj`, `id_gerente` | PK: `id_departamento`. FKs: `cnpj` → Organização; `id_gerente` → Gerente |
| **Integrante** (supertipo) | `matricula`, `nome`, `cpf`, `data_nasc`, `telefone`, `email`, `cargo`, `id_departamento` | PK: `matricula`. `cpf` único. FK: `id_departamento` → Departamento |
| **Tutor** (subtipo) | `matricula`, `quant_integrantes` *(derivado)* | PK/FK: `matricula` → Integrante.|
| **Gerente** (subtipo) | `matricula`, `especialidade` | PK/FK: `matricula` → Integrante |
| **Professor** (subtipo) | `matricula`, `especialidade`, `numero_curso` | PK/FK: `matricula` → Integrante; FK: `numero_curso` → Curso |
| **Curso** (entidade **fraca** de Departamento) | `id_departamento`, `numero_curso`, `nome`, `carga_horaria`, `matricula_professor` | PK composta: `id_departamento` (FK identificadora) + **`numero_curso` (chave parcial**, 1, 2, 3... dentro de cada departamento). FK: `matricula_professor` → Professor |
| **Avaliacao** | `id_avaliacao`, `matricula_gerente`, `matricula_novo`, `data_avaliacao`, `nota`, `parecer` | PK: `id_avaliacao`. FKs: → Gerente, → Novo_Integrante |
| **Processo_Interno** | `id_processo`, `id_departamento`, `titulo`, `objetivo`, `passo_a_passo`, `publico_alvo`, `prazo_medio`, `data_atualizacao` | PK: `id_processo`. FK: `id_departamento` → Departamento (responsável) |
| **Documento_Apoio** | `id_documento`, `titulo`, `tipo`, `link_conteudo`, `data_publicacao` | PK: `id_documento`. `tipo` ∈ {manual, normativa, formulário} |
| **Ranking_Conhecimento** | `matricula`, `qtd_cursos_concluidos` *(derivado)*, `posicao` *(derivado)*, `carga_horaria_total` *(derivado)* | PK/FK: `matricula` → Integrante (1:1). Atributos calculados a partir de CURSA |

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
| 1 | TEM_ADMIN | Organização (1,1) | Administrador (1,1) | 1:1 | |
| 2 | POSSUI | Organização (1,N) | Departamento (1,1) | 1:N | |
| 4 | GERENCIA | Departamento (1,1) | Gerente (1,1) | 1:1 | `data_designacao` |
| 5 | LOTA | Departamento (1,N) | Integrante (1,1) | 1:N | |
| 6 | OFERTA (identificador) | Departamento (0,N) | Curso (1,1) | 1:N | |
| 7 | LECIONA | Professor (0,N) | Curso (1,1) | 1:N | |
| 8 | **CURSA** | Integrante (0,N) | Curso (0,N) | **N:M** | `data_inicio`, `data_conclusao`, `progresso`, `concluido` |
| 9 | ACOMPANHA | Tutor (0,N) | Novo_Integrante (0,1) | 1:N | `data_vinculo` |
| 10 | DESIGNA | Gerente (0,N) | Tutor (1,1) | 1:N | `data_designacao` |
| 11 | CLASSIFICA | Perfil_Ingresso (0,N) | Novo_Integrante (1,1) | 1:N | |
| 12 | DEFINE | Perfil_Ingresso (1,N) | Etapa_Integracao (1,1) | 1:N | |
| 13 | EXIGE_TREINAMENTO | Etapa_Integracao (0,1) | Curso (0,N) | N:1 | |
| 14 | EXIGE_LEITURA | Etapa_Integracao (0,1) | Documento_Apoio (0,N) | N:1 | |
| 15 | EXIGE_TAREFA | Etapa_Integracao (0,1) | Atividade_Pratica (0,N) | N:1 | |
| 16 | POSSUI_ATIVIDADE | Departamento (0,N) | Atividade_Pratica (1,1) | 1:N | |
| 17 | **REALIZA** | Novo_Integrante (0,N) | Atividade_Pratica (0,N) | **N:M** | `data_entrega`, `situacao`, `nota` |
| 18 | EMITE | Gerente (0,N) | Avaliacao (1,1) | 1:N | |
| 19 | RECEBE | Novo_Integrante (0,N) | Avaliacao (1,1) | 1:N | |
| 20 | RESPONSAVEL_POR | Departamento (0,N) | Processo_Interno (1,1) | 1:N | |
| 21 | **APOIADO_POR** | Processo_Interno (0,N) | Documento_Apoio (0,N) | **N:M** | |
| 22 | POSSUI_RANKING | Integrante (1,1) | Ranking_Conhecimento (1,1) | 1:1 | |
| 23 | ESPECIALIZAÇÃO (é um) | Integrante | Novo_Integrante, Tutor, Gerente, Professor | Parcial e sobreposta | |

### Regras de negócio

1. A Organização tem exatamente 1 Administrador, e cada Administrador administra apenas 1 Organização. O Administrador **não** é Integrante.
2. A Organização tem N Departamentos, e cada Departamento pertence a exatamente 1 Organização.
3. Um Departamento pode ser subordinado a no máximo 1 Departamento superior (a hierarquia não pode ter ciclos).
4. Somente o Administrador cria Departamentos e designa Gerentes. *(regra de aplicação)*
5. Cada Departamento tem exatamente 1 Gerente, e cada Gerente gerencia somente 1 Departamento, o mesmo em que está lotado.
6. O Administrador não cria cursos; somente o Gerente do departamento cria cursos e atividades práticas. *(regra de aplicação)*
7. Todo Integrante pertence a **exatamente 1** Departamento.
8. A hierarquia de Integrante é parcial e sobreposta; um mesmo integrante não pode ser Novo_Integrante e Tutor ao mesmo tempo.
9. Um Tutor acompanha N novos integrantes; cada novo integrante tem no máximo 1 Tutor. Tutor e novo integrante devem ser do **mesmo** Departamento.
10. O Tutor é designado por um Gerente do mesmo Departamento.
11. Cada Curso pertence a 1 Departamento, e `numero_curso` é único dentro do Departamento (entidade fraca).
12. Cada Curso tem exatamente 1 Professor; um Professor pode lecionar N cursos. Todo Professor é Integrante.
13. Um Integrante pode cursar N cursos, e um curso pode ser cursado por N integrantes. `progresso` varia de 0 a 100, `concluido` só é verdadeiro com `progresso = 100`, e `data_conclusao ≥ data_inicio`.
14. Um Novo_Integrante só pode cursar cursos do **próprio** Departamento.
15. Cada Novo_Integrante tem exatamente 1 Perfil_Ingresso. As etapas do perfil têm `ordem` única dentro do perfil, e cada etapa referencia **exatamente um** conteúdo coerente com seu `tipo` (curso, documento ou atividade). O prazo da etapa é contado a partir de `data_ingresso`.
16. Um Novo_Integrante realiza N atividades práticas, e uma atividade pode ser realizada por N novos integrantes. `nota` varia de 0 a 10.
17. A Avaliação é emitida por um Gerente sobre um Novo_Integrante do seu Departamento.
18. Existe um Ranking por Integrante. Seus atributos são derivados de CURSA e atualizados a cada curso concluído. A `posicao` ordena por `qtd_cursos_concluidos`, com desempate por `carga_horaria_total`.
19. Cada Processo_Interno é de responsabilidade de exatamente 1 Departamento. Um Documento_Apoio pode apoiar vários processos, e um processo pode ter vários documentos.
20. `quant_func` (Organização e Departamento) e `quant_integrantes` (Tutor) são derivados.

### Atendimento aos requisitos obrigatórios

| Requisito | Atendimento |
|---|---|
| ≥ 8 entidades | 12 (16 contando os subtipos) |
| ≥ 2 N:M | 3: CURSA, REALIZA, APOIADO_POR |
| Entidade fraca com chave parcial | Curso (`numero_curso`) |
| Hierarquia com mapeamento justificado | Integrante → Novo_Integrante / Tutor / Gerente / Professor |

## DER (imagem legível, notação Chen ou Crow’s Foot)



## Esquema Relacional (tabelas, colunas, PK/FK, observações)



## Normalização (DFs + 1FN/2FN/3FN com justificativa)



## Amostra mínima de dados (5–10 tuplas relevantes) em formato de tabela



## 3–5 consultas em linguagem natural que o BD deve responder
