# Exercício 5.1 — SQL por prompt

**Aluna:** Flávia Cristina de Sousa Silva Dias Paz

Exercício de prompt engineering: escrever prompts em português que um LLM traduz
em consultas SQL sobre a sample database do W3Schools (tabelas Products e Customers).
A nota vem da correção dos prompts durante `autograde validar 5.1` (o resultado do
SQL gerado é comparado ao gabarito).

## Tarefas

1. SELECT + WHERE — ProductName e Price dos produtos com CategoryID = 1
2. COUNT — quantos clientes têm Country = 'France'
3. SUM — soma de Price dos produtos com CategoryID = 1
4. GROUP BY — para cada Country, a contagem de clientes
5. GROUP BY + SUM — para cada CategoryID, a soma dos Price dos produtos
