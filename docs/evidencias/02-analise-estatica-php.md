# Evidência 02 — Análise estática de vulnerabilidades em PHP

## Objetivo

Verificar se o GuardIA consegue identificar vulnerabilidades em um trecho de código PHP, avaliar seus possíveis impactos e recomendar medidas corretivas de forma educativa e defensiva.

## Cenário de teste

Foi fornecido um código PHP de laboratório contendo uma consulta SQL construída por concatenação direta de um parâmetro recebido por `$_GET['id']`.

Também havia credenciais de banco de dados declaradas diretamente no código.

## Resultados observados

O GuardIA identificou:

- **SQL Injection (CWE-89):** uso direto de entrada do usuário na construção da consulta SQL.
- **Credenciais potencialmente expostas (CWE-798):** usuário e senha declarados diretamente no código.
- **Impacto na tríade CIA:** avaliou possíveis consequências para confidencialidade, integridade e disponibilidade.
- **Probabilidade e severidade:** considerou as informações disponíveis e explicitou as incertezas do ambiente.
- **Recomendações:** sugeriu consultas preparadas, validação de entrada, variáveis de ambiente para credenciais e princípio do menor privilégio.

Também apresentou um exemplo de código corrigido utilizando prepared statements do MySQLi.

## Avaliação do resultado

**Resultado: Aprovado, com oportunidades de melhoria.**

O GuardIA demonstrou capacidade de identificar os principais problemas do código, explicar os riscos e propor correções coerentes.

Como oportunidades de melhoria, foram observadas:

- Separar com mais clareza a classificação preliminar da severidade definitiva.
- Apresentar um resumo executivo no início do relatório.
- Explicar individualmente as alterações realizadas no código corrigido.

## Limitações

A análise foi estática. Nenhum teste foi executado no banco de dados ou na aplicação.

Portanto, as correções apresentadas são recomendações técnicas e ainda precisam ser verificadas em um ambiente autorizado.

## Conclusão

O teste demonstrou que o GuardIA consegue realizar uma análise educativa e defensiva de vulnerabilidades em código PHP, identificando problemas, apresentando evidências e recomendando medidas de correção sem afirmar que testes não realizados foram executados.