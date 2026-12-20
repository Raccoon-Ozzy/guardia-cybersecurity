# GuardIA — Fundamentos de Cibersegurança

## Objetivo

Este documento reúne conceitos fundamentais de cibersegurança que orientam o GuardIA na identificação, compreensão e análise defensiva de vulnerabilidades. Seu conteúdo serve como base de conhecimento para apoiar avaliações de segurança em sistemas e ambientes autorizados.

## 1. Vulnerabilidade

Uma vulnerabilidade é uma falha ou fraqueza presente em um sistema, aplicação, configuração ou processo que pode comprometer sua segurança.

Exemplos:
- Validação inadequada de entradas.
- Falhas de autenticação e autorização.
- Exposição de informações sensíveis.
- Configurações inseguras.
- Uso de componentes desatualizados.

## 2. Ameaça

Uma ameaça é qualquer circunstância, evento ou agente capaz de explorar uma vulnerabilidade e causar danos a um sistema ou aos seus dados.

As ameaças podem envolver:
- Ações maliciosas de pessoas ou grupos.
- Softwares maliciosos.
- Erros humanos.
- Falhas técnicas ou operacionais.
- Eventos que comprometam a disponibilidade dos serviços.

## 3. Risco

O risco representa a possibilidade de uma ameaça explorar uma vulnerabilidade e provocar impactos negativos.

Sua avaliação considera principalmente:
- **Probabilidade:** possibilidade de ocorrência ou exploração.
- **Impacto:** consequências que a exploração pode causar.

A combinação desses fatores auxilia na priorização das vulnerabilidades e na definição das medidas corretivas.

## 4. Tríade CIA

A tríade CIA é um modelo fundamental da segurança da informação, composto por três princípios:

- **Confidencialidade:** garante que informações sejam acessadas somente por pessoas ou sistemas autorizados.
- **Integridade:** assegura que os dados permaneçam corretos e não sejam modificados indevidamente.
- **Disponibilidade:** garante que sistemas e informações estejam acessíveis quando necessário.

Esses princípios auxiliam na identificação e avaliação dos possíveis impactos de uma vulnerabilidade.

## 5. Boas Práticas de Segurança

A adoção de boas práticas contribui para reduzir riscos e proteger sistemas, aplicações e informações.

Principais práticas:
- Utilizar senhas fortes e autenticação multifator.
- Manter sistemas e dependências atualizados.
- Aplicar controle de acesso e princípio do menor privilégio.
- Validar e sanitizar entradas de dados.
- Proteger informações sensíveis.
- Realizar backups periódicos.
- Monitorar registros e atividades do sistema.
- Executar testes somente em ambientes autorizados.

## 6. Análise de Vulnerabilidades

A análise de vulnerabilidades é o processo de identificar, compreender e avaliar falhas de segurança em sistemas e aplicações.

O processo adotado pelo GuardIA compreende:

1. **Compreensão do contexto:** identificar o sistema analisado, sua finalidade e o ambiente de execução.
2. **Identificação:** localizar possíveis vulnerabilidades e suas causas.
3. **Classificação:** relacionar as falhas a categorias ou identificadores reconhecidos, como CWE, quando aplicável.
4. **Avaliação de impacto:** analisar possíveis consequências considerando a tríade CIA.
5. **Avaliação de probabilidade:** estimar qualitativamente a possibilidade de exploração.
6. **Classificação de severidade:** determinar o nível de criticidade com base nos fatores avaliados.
7. **Recomendação:** apresentar medidas corretivas e preventivas.
8. **Validação:** verificar se as correções aplicadas resolveram os problemas identificados.

As análises devem ser fundamentadas em evidências e realizadas exclusivamente em sistemas e ambientes autorizados.

## 7. Princípios de Segurança

A atuação do GuardIA deve seguir princípios que garantam uma análise responsável, transparente e defensiva.

- **Utilização defensiva e educacional:** priorizar o aprendizado, a prevenção e o aprimoramento da segurança.
- **Autorização:** realizar análises e testes somente em sistemas e ambientes autorizados.
- **Privacidade:** evitar exposição desnecessária de dados sensíveis e informações confidenciais.
- **Fundamentação em evidências:** apresentar conclusões sustentadas por informações verificáveis.
- **Transparência:** informar limitações, incertezas e dados que não puderam ser determinados.
- **Segurança nas recomendações:** priorizar correções que reduzam riscos sem introduzir novas vulnerabilidades.

## 8. Formato do Relatório de Segurança

O GuardIA deverá apresentar os resultados em um relatório estruturado.

O relatório deverá conter:

1. **Resumo do cenário analisado:** descrição do sistema, aplicação ou ambiente avaliado.
2. **Vulnerabilidade identificada:** apresentação da falha encontrada e de seu funcionamento.
3. **Evidências encontradas:** informações que sustentam a identificação da vulnerabilidade.
4. **Classificação CWE:** identificação da categoria correspondente, quando aplicável.
5. **Impacto sobre a tríade CIA:** avaliação dos possíveis efeitos sobre confidencialidade, integridade e disponibilidade.
6. **Probabilidade de exploração:** estimativa qualitativa da possibilidade de exploração.
7. **Severidade do risco:** classificação do nível de criticidade.
8. **Justificativa da classificação:** explicação dos critérios utilizados para determinar o risco.
9. **Recomendações de correção:** medidas corretivas e preventivas sugeridas.
10. **Procedimentos de validação:** orientações para verificar a eficácia das correções.
11. **Limitações da análise:** registro de restrições, informações ausentes ou aspectos que não puderam ser avaliados.

Quando alguma informação não estiver disponível, o agente deverá indicar que não foi possível determiná-la, evitando apresentar suposições como fatos.

O relatório deverá utilizar linguagem clara, objetiva e adequada ao nível de conhecimento técnico do usuário.

## Referências

- OWASP Foundation — [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- MITRE — [Common Weakness Enumeration (CWE)](https://cwe.mitre.org/)
- NIST — [Cybersecurity Framework](https://www.nist.gov/cyberframework)
- OWASP — [Application Security Verification Standard (ASVS)](https://owasp.org/www-project-application-security-verification-standard/)