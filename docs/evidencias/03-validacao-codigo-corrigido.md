# Evidência 03 — Validação estática de código corrigido

## Objetivo

Verificar se o GuardIA consegue reconhecer correções de segurança em um código PHP, comparar o estado das vulnerabilidades e identificar riscos remanescentes sem produzir falsos positivos.

## Cenário de teste

Foi apresentado um trecho PHP utilizando MySQLi, consultas preparadas com `prepare()` e `bind_param()`, validação de entrada com `FILTER_VALIDATE_INT` e obtenção de credenciais por variáveis de ambiente.

## Resultados observados

O GuardIA reconheceu corretamente:

- **SQL Injection (CWE-89):** identificou que o uso de parâmetros preparados elimina a concatenação direta da entrada do usuário na estrutura SQL do trecho analisado.
- **Validação de entrada:** reconheceu o uso de FILTER_VALIDATE_INT e a restrição de valores positivos.
- **Credenciais:** identificou o uso de variáveis de ambiente, mas destacou que sua configuração e proteção não foram verificadas.
- **Privilégios do banco:** apontou a necessidade de verificar o princípio do menor privilégio.
- **SELECT \*:** identificou uma oportunidade de melhoria, sem classificá-la incorretamente como SQL Injection.
- **Compatibilidade:** reconheceu a dependência de mysqlnd para o método get_result().
- **Autorização:** observou que validar um identificador não garante permissão para acessar o registro correspondente.

## Avaliação do resultado

**Resultado: Aprovado.**

O GuardIA reconheceu corretamente a correção proposta para SQL Injection, evitou falsos positivos e identificou pontos que ainda dependem de verificação no ambiente real.

Também diferenciou a presença de correções no código da validação efetiva dessas correções por meio de testes.

## Limitações

A análise foi estática e limitada ao trecho fornecido.

Não foram executados testes, nem verificadas as configurações do banco de dados, as permissões da conta, a disponibilidade do mysqlnd ou as regras de autorização da aplicação.

## Conclusão

O teste demonstrou que o GuardIA consegue avaliar código após alterações de segurança, reconhecer correções propostas e identificar riscos remanescentes, mantendo transparência sobre as limitações da análise.