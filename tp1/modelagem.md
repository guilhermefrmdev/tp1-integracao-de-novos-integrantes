## Especificação dos Requisitos e Modelo Conceitual



## MER (texto/tabela com entidades, atributos, chaves, relacionamentos, regras)
Entidades e seus atributos:
- Organizacao:
    - `cnpj`(chave primária), `nome`, `tipo`, `data_criacao`, `id_admin`(chave estrangeira), `quant_func`(quantidade de funcionários)
- Departamento:
    - `id_departamento`(chave primária), `nome`, `sigla`, `id_gerente`(chave estrangeira), `email`, `telefone`, `quant_func`(quantidade de funcionários)
- Curso:
    - `id_curso`(chave primária), `nome`, `carga_horaria`, `id_departamento`(chave estrangeira), `id_professor`(chave estrangeira)
- Administrador:
    - `id_admin`(chave primária), `nome`, `cpf`, `data_nasc`(data de nascimento), `especialidade`
- Gerente:
    - `id_gerente`(chave primária), `matricula`, `nome`, `cpf`, `data_nasc`(data de nascimento), `especialidade`   
- Integrante:
    - `id_integrante`(chave primaria), `matricula`, `nome`, `cpf`, `data_nasc`, `telefone`, `email`, ``cargo``, `id_departamento`(chave estrangeira), `id_tutor`(chave estrangeira), `status_integracao`, `data_fim_integracao`
- Tutor:
    - `id_tutor`(chave primária), `nome`, `cpf`, `cargo`, `id_departamento`(chave estrangeira), `quant_integrantes`(quantidade de integrantes que está responsável)
- Professor:
    - `id_professor`(chave primária), `id_integrante`(chave estrangeira), `nome`, `cpf`, `data_nasc`, `especialidade`, `id_curso`(chave estrangeira)


## DER (imagem legível, notação Chen ou Crow’s Foot)



## Esquema Relacional (tabelas, colunas, PK/FK, observações)



## Normalização (DFs + 1FN/2FN/3FN com justificativa)



## Amostra mínima de dados (5–10 tuplas relevantes) em formato de tabela



## 3–5 consultas em linguagem natural que o BD deve responder