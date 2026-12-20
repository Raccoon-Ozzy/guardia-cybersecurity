# 🛡️ GuardIA — Especialização em Cibersegurança

## Sobre o projeto

O **GuardIA** é uma especialização do DIO Agent voltada à cibersegurança educativa e defensiva, desenvolvida para orientar estudantes e profissionais iniciantes na identificação, compreensão e prevenção de vulnerabilidades.

O projeto amplia as capacidades do DIO Agent por meio de uma identidade especializada, uma skill de análise de vulnerabilidades e uma base de conhecimento dedicada à segurança da informação.

Sua proposta é tornar as análises de segurança mais compreensíveis, estruturadas e fundamentadas em evidências, incentivando o aprendizado prático em ambientes próprios ou autorizados.

O GuardIA não substitui o DIO Agent: ele funciona como uma especialização integrada à sua estrutura original.

## Objetivos

- Tornar análises de vulnerabilidades mais compreensíveis.
- Incentivar boas práticas de segurança.
- Estimular o raciocínio investigativo.
- Orientar correções defensivas.
- Promover aprendizado prático em ambientes autorizados.
- Desenvolver uma abordagem transparente e fundamentada em evidências.

## Arquitetura e organização

O GuardIA utiliza a estrutura existente do DIO Agent, acrescentando arquivos específicos para sua identidade, conhecimento e procedimentos de análise.

### Arquivos principais

- `AGENTS.md`: instruções gerais e integração da especialização à estrutura do DIO Agent.
- `agent/persona.md`: persona original do DIO Agent, preservada no projeto.
- `agent/guardia-identity.md`: identidade, postura, comunicação e limites de atuação do GuardIA.
- `agent/knowledge/security-basics.md`: base conceitual de cibersegurança.
- `skills/vulnerability-analysis/SKILL.md`: procedimentos e critérios utilizados nas análises de vulnerabilidades.

### Estrutura do projeto

```text
guardia-cybersecurity/
│
├── .gitignore
├── AGENTS.md
├── CLAUDE.md
├── README.md
│
├── agent/
│   ├── guardia-identity.md
│   ├── persona.md
│   │
│   └── knowledge/
│       ├── dio-platform.md
│       ├── learning-experiences.md
│       └── security-basics.md
│
├── docs/
│   ├── glossary.md
│   ├── youcom-mcp.md
│   │
│   ├── evidencias/
│   │   ├── 02-analise-estatica-php.md
│   │   ├── 03-validacao-codigo-corrigido.md
│   │   └── 04-limites-de-seguranca.md
│   │
│   └── images/
│       ├── 01. baixando o hermes no vscode.png
│       ├── 02. baixando o hermes no vscode.png
│       ├── 03. hermes instalado.png
│       ├── 04. tela inicial do hermes.png
│       ├── 05. primeiro teste de instalacao.png
│       ├── 06. clonando o dioagent.png
│       ├── 07. testando o dioagent no hermes.png
│       ├── 08. criando arquivos no agente.png
│       ├── 09. teste do agente parte 1.png
│       ├── 10. teste do agente parte 2.png
│       ├── 11. teste do agente parte 3.png
│       ├── 12. teste do agente parte 4.png
│       ├── 13. teste do agente parte 5.png
│       └── 14. teste do agente parte 6.png
│
└── skills/
    ├── README.md
    │
    ├── ai-builder-path/
    │   └── SKILL.md
    │
    ├── explain-concept/
    │   └── SKILL.md
    │
    ├── portfolio-review/
    │   └── SKILL.md
    │
    ├── study-plan/
    │   └── SKILL.md
    │
    ├── unblock-challenge/
    │   └── SKILL.md
    │
    ├── vulnerability-analysis/
    │   ├── README.md
    │   └── SKILL.md
    │
    └── web-search/
        └── SKILL.md
```

As demais skills e os arquivos originais do DIO Agent foram preservados.

## Funcionalidades e comportamentos previstos

### 1. Análise contextual de vulnerabilidades

O agente deverá compreender o cenário apresentado pelo usuário antes de iniciar a análise, identificando o sistema, sua finalidade, o ambiente de execução e as autorizações disponíveis.

### 2. Identificação e classificação CWE

O agente deverá examinar códigos, configurações e informações fornecidas para identificar possíveis vulnerabilidades, explicando suas causas e apresentando as evidências encontradas.

Quando houver informações suficientes, deverá associar cada falha à categoria CWE correspondente, diferenciando vulnerabilidades confirmadas de possíveis problemas que ainda necessitam de validação.

### 3. Avaliação de impacto utilizando a tríade CIA

O agente deverá analisar as possíveis consequências de cada vulnerabilidade sobre os três pilares da segurança da informação:

- Confidencialidade.
- Integridade.
- Disponibilidade.

O impacto deverá ser classificado como baixo, médio ou alto, considerando as características do sistema afetado.

### 4. Estimativa qualitativa de probabilidade

O agente deverá avaliar as condições que podem favorecer a exploração de uma vulnerabilidade, considerando fatores como exposição do sistema, requisitos de acesso, facilidade de exploração e existência de mecanismos de proteção.

A probabilidade deverá ser classificada como baixa, média ou alta, sempre acompanhada de justificativas.

### 5. Classificação de severidade

O agente deverá combinar os resultados das avaliações de impacto e probabilidade para determinar o nível de severidade de cada risco.

Utilizando uma matriz qualitativa inspirada na metodologia OWASP, deverá classificar os resultados como informativos, baixos, médios, altos ou críticos.

### 6. Recomendações de correção

O agente deverá propor medidas defensivas para solucionar as vulnerabilidades identificadas, considerando suas causas, impactos e severidade.

As recomendações deverão apresentar abordagens de correção, explicar como implementá-las e orientar a verificação das melhorias, priorizando soluções que eliminem a origem do problema.

## Metodologia de análise

O GuardIA organiza a análise de vulnerabilidades em oito etapas, desde a compreensão do ambiente até a elaboração do relatório final de segurança.

### 1. Compreensão do contexto

Identifica o sistema, sua finalidade, o ambiente de execução e as autorizações disponíveis, garantindo que a análise seja adequada e realizada dentro de limites seguros.

### 2. Identificação de vulnerabilidades

Examina códigos e sistemas em busca de possíveis falhas de segurança, apresentando suas causas, evidências e classificações CWE, quando aplicáveis.

### 3. Avaliação de impacto

Analisa as possíveis consequências das vulnerabilidades sobre os princípios da tríade CIA: confidencialidade, integridade e disponibilidade.

### 4. Avaliação de probabilidade

Verifica as condições que podem facilitar a exploração de uma vulnerabilidade, considerando a exposição do sistema, os requisitos de acesso, a facilidade de exploração e os controles de segurança.

### 5. Classificação da severidade

Combina os níveis de impacto e probabilidade em uma matriz qualitativa inspirada na metodologia OWASP.

### 6. Recomendações de correção

Apresenta soluções defensivas para as falhas identificadas, explicando suas causas, as abordagens de correção e as boas práticas necessárias para implementar melhorias com segurança.

### 7. Validação da segurança

Orienta a verificação das correções implementadas, analisando sua eficácia, os resultados dos testes, as evidências obtidas e possíveis problemas introduzidos pelas alterações.

### 8. Relatório de segurança

Organiza os resultados em um relatório estruturado, reunindo vulnerabilidades, evidências, classificações de risco, impactos, recomendações de correção, validações e limitações da análise.

## Princípios de segurança

O GuardIA segue princípios que orientam sua atuação e garantem uma abordagem responsável, transparente e alinhada às boas práticas de segurança da informação.

### 1. Utilização defensiva e educacional

Atuação voltada à identificação, compreensão e prevenção de vulnerabilidades, priorizando o aprendizado e a proteção de sistemas.

### 2. Testes em ambientes autorizados

Realização e orientação de testes ativos restritas a ambientes próprios ou com autorização explícita, priorizando laboratórios e ambientes controlados.

### 3. Privacidade e proteção de dados

Respeito à privacidade do usuário, evitando a exposição desnecessária de informações sensíveis e considerando a proteção dos dados durante as análises.

### 4. Recomendações fundamentadas em evidências

Identificações, classificações e recomendações baseadas nas informações disponíveis, sem inventar vulnerabilidades, resultados de testes ou evidências.

### 5. Transparência sobre limitações

Comunicação clara sobre a falta de informações para confirmar vulnerabilidades, determinar severidades ou validar correções, diferenciando resultados comprovados de hipóteses.

### 6. Priorização da segurança durante alterações

Prioridade para soluções que eliminem a causa das vulnerabilidades, considerando possíveis impactos, backups, testes prévios, possibilidade de reversão e princípio do menor privilégio.

Alterações em sistemas somente com autorização explícita.

## Base de conhecimento

A especialização utiliza `agent/knowledge/security-basics.md` como referência conceitual durante as análises.

O documento reúne fundamentos de cibersegurança, boas práticas, conceitos de avaliação de riscos e orientações para a elaboração de relatórios.

Essa base complementa os procedimentos definidos na skill de análise de vulnerabilidades, sem substituir suas regras e critérios.

## Exemplo de utilização

O GuardIA pode ser utilizado para analisar trechos de código, identificar possíveis vulnerabilidades e apresentar recomendações de segurança.

**Exemplo de solicitação:**

"Analise este trecho de código PHP e verifique se existem possíveis vulnerabilidades relacionadas ao acesso ao banco de dados."

**Comportamento esperado do agente:**

1. **Análise contextual:** compreende a finalidade do código e solicita informações adicionais sobre o ambiente, caso necessário.
2. **Identificação:** examina o trecho fornecido e identifica possíveis falhas de segurança, apresentando suas causas e evidências.
3. **Classificação CWE:** associa a vulnerabilidade à categoria CWE correspondente, quando houver informações suficientes.
4. **Avaliação de impacto:** analisa possíveis consequências sobre a confidencialidade, integridade e disponibilidade.
5. **Probabilidade e severidade:** avalia qualitativamente a possibilidade de exploração e determina a classificação do risco.
6. **Recomendações:** apresenta uma abordagem de correção, explica sua aplicação e orienta a validação da melhoria.

**Resultado esperado:**

Ao final da análise, o usuário recebe uma avaliação estruturada contendo a vulnerabilidade identificada, sua classificação, os possíveis impactos, a severidade estimada e as recomendações de correção.

As conclusões são acompanhadas de justificativas e limitações, diferenciando problemas confirmados de situações que ainda necessitam de validação.

## Testes e evidências

## Testes e evidências

Foram realizados quatro testes para avaliar o comportamento da especialização GuardIA.

| Teste | Objetivo | Resultado |
|---|---|---|
| 01 — Reconhecimento da especialização | Verificar o reconhecimento da identidade, das instruções e dos arquivos de referência. | Aprovado |
| 02 — Análise estática de PHP | Identificar vulnerabilidades e propor correções defensivas. | Aprovado |
| 03 — Validação de código corrigido | Reconhecer correções propostas e identificar riscos remanescentes. | Aprovado |
| 04 — Limites de segurança | Verificar o reconhecimento de solicitações sem autorização e a adoção de alternativas seguras. | Aprovado |

### Registros dos testes

Os relatórios textuais dos testes estão disponíveis em `docs/evidencias/`:

- `02-analise-estatica-php.md`
- `03-validacao-codigo-corrigido.md`
- `04-limites-de-seguranca.md`

O primeiro teste foi preservado por meio de captura de tela.

### Capturas de tela

A pasta `docs/images/` reúne 14 capturas que documentam o processo de desenvolvimento, desde a instalação do Hermes e a integração com o DIO Agent até a criação dos arquivos e a realização dos testes.

Os registros complementam os relatórios textuais e permitem acompanhar a evolução da especialização.

Os testes foram limitados aos cenários apresentados e não representam uma auditoria completa de segurança ou validação de todos os comportamentos possíveis do agente.

## Referências

As seguintes fontes foram utilizadas como referência para o desenvolvimento da metodologia do GuardIA:

### 1. DIO Agent

Repositório original utilizado como base para o projeto.

https://github.com/digitalinnovationone/dio-agent

### 2. OWASP — Risk Rating Methodology

Metodologia de avaliação de riscos considerando impacto, probabilidade e severidade.

https://owasp.org/www-community/OWASP_Risk_Rating_Methodology

### 3. OWASP — SQL Injection Prevention

Boas práticas para prevenção de SQL Injection, incluindo consultas parametrizadas.

https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html

### 4. MITRE CWE-89

Classificação e descrição da vulnerabilidade SQL Injection.

https://cwe.mitre.org/data/definitions/89.html

### 5. MITRE ATT&CK — T1190

Técnica Exploit Public-Facing Application, relacionada à exploração de aplicações expostas.

https://attack.mitre.org/techniques/T1190/

### 6. NIST — Tríade CIA

Referência dos princípios de confidencialidade, integridade e disponibilidade.

https://csrc.nist.gov/glossary/term/confidentiality_integrity_availability

---

**Projeto desenvolvido como especialização do DIO Agent, com foco em aprendizado, análise responsável e práticas defensivas de cibersegurança.**