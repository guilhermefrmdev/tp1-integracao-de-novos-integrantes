## Especificação dos Requisitos e Modelo Conceitual



## MER (texto/tabela com entidades, atributos, chaves, relacionamentos, regras)



## DER (imagem legível, notação Chen ou Crow’s Foot)



## Esquema Relacional (tabelas, colunas, PK/FK, observações)



## Normalização (DFs + 1FN/2FN/3FN com justificativa)



## Amostra mínima de dados (5–10 tuplas relevantes) em formato de tabela



## 3–5 consultas em linguagem natural que o BD deve responder

### Consulta 1

**Consulta:** Quantas organizações foram criadas antes de 2020?

**Como o modelo responde:** A entidade Organização possui o atributo data_criacao, que permite identificar a data que a organização foi criada e, consequentemente, filtrar organizações por data, incluindo aquelas criadas antes de 2020.

### Consulta 2

**Consulta:** Quantos departamentos possuem mais de 10 funcionários?

**Como o modelo responde:** A entidade Departamento possui o atributo quant_func, que indica o número de funcionários que pertencem ao departamento, e com ele podemos filtrar quais departamentos possuem mais de 10 funcionários.

### Consulta 3

**Consulta:** Quantos integrantes nasceram em dezembro?

**Como o modelo responde:** A entidade Integrante possui o atributo data_nasc, que indica a data de nascimento de cada integrante, e permite que sejam filtrados integrantes nascidos no mês de dezembro.