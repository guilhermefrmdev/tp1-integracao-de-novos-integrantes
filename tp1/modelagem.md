## Especificação dos Requisitos e Modelo Conceitual



## MER (texto/tabela com entidades, atributos, chaves, relacionamentos, regras)
### Entidades e seus atributos:
- Organização:
    - `cnpj`(chave primária), `nome`, `tipo`, `data_criacao`, `id_admin`(chave estrangeira), `quant_func`(quantidade de funcionários)
- Departamento:
    - `id_departamento`(chave primária), `nome`, `sigla`, `id_gerente`(chave estrangeira), `email`, `telefone`, `quant_func`(quantidade de funcionários)
- Curso(entidade fraca, depende de Departamento):
    - `id_curso`(chave primária), `id_departamento`(chave primária estrangeira),  `nome`, `carga_horaria`, `id_professor`(chave estrangeira)
- Administrador:
    - `id_admin`(chave primária), `nome`, `cpf`, `data_nasc`(data de nascimento), `especialidade`
- Gerente:
    - `matricula`(chave primária), `nome`, `cpf`, `data_nasc`(data de nascimento), `especialidade`   
- Integrante:
    - `matricula`(chave primária), `nome`, `cpf`, `data_nasc`, `telefone`, `email`, ``cargo``, `id_departamento`(chave estrangeira), `id_tutor`(chave estrangeira), `status_integracao`, `data_fim_integracao`
- Tutor:
    - `matricula`(chave primária), `nome`, `cpf`, `cargo`, `id_departamento`(chave estrangeira), `quant_integrantes`(quantidade de integrantes que está responsável)
- Professor(entidade fraca, depende de integrante):
    - `id_professor`(chave primária), `matricula`(chave primária estrangeira), `especialidade`, `id_curso`(chave estrangeira)

### Relações e regras:
- Organização precisa possuir um administrador: <br>``Organização 1:1 Administrador``
- Organização pode ter N departamentos mas todo departamento precisa pertencer a apenas uma organização: <br>``Organização 1:N Departamento``
- Departamento pode possuir apenas um gerente e gerente precisa gerenciar um departamento : <br>``Departamento 1:1 Gerente``
- Departamento que pode ter N integrantes e todo integrante precisar pertencer a apenas um departamento: <br>``Departamento 1:N Integrante``
- Departamento que pode ter N cursos e todo curso precisa pertencer a apenas um departamento: <br>``Departamento 1:N Curso``
- Curso que pode possuir apenas um professor e todo professor precisa pertencer a apenas um curso : <br>``Curso 1:1 Professor``
- Cursos que  podem possuir N integrantes e integrantes que podem participar de M cursos; possui atributos próprios `progresso` e `concluido`: <br>``Curso N:M Integrante``
- Tutor que pode possuir N integrantes e integrantes que podem possuir M tutores: <br>``Tutor N:M Integrante``

## DER (imagem legível, notação Chen ou Crow’s Foot)



## Esquema Relacional (tabelas, colunas, PK/FK, observações)



## Normalização (DFs + 1FN/2FN/3FN com justificativa)



## Amostra mínima de dados (5–10 tuplas relevantes) em formato de tabela



## 3–5 consultas em linguagem natural que o BD deve responder
