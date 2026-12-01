# Relatório de execução — 01/12/2026

## Resumo
7 casos executados, 7 aprovados no escopo testado (um após reteste); duas melhorias registradas. Backup com 47 arquivos e 6 diretórios conforme log; ZIP de aproximadamente 1,6 MB; cópia presente no serviço de nuvem e recuperada por download.

| Caso | Resultado | Base |
|---|---|---|
| CT-BKP-001 | Aprovado | E01–E05; relato |
| CT-BKP-002 | Aprovado | Relato |
| CT-BKP-003 | Aprovado | E06 |
| CT-BKP-004 | Aprovado | Relato |
| CT-BKP-005 | Aprovado após reteste | E07; relato do reteste |
| CT-BKP-006 | Aprovado | Relato |
| CT-BKP-007 | Aprovado | E08–E10 |

## Limites e riscos residuais
Não houve comparação por hash de todos os arquivos com a origem, teste exaustivo de links ou dispositivos físicos, medição de overflow, validação integral das perguntas ou opções do guia, teste de envio de mensagens, restauração em produção, teste de regras Apache/HTTPS, e-mails ou bancos de dados. A execução pelo agendador permanece pendente. A ausência de erros visuais não certifica acessibilidade. As capturas não comprovam os retestes relatados verbalmente.

## Decisão
Recuperação local funcional aprovada no escopo; manter publicação de alterações condicionada à revisão da versão, plano de reversão e autorização. Conferir primeira execução agendada em 07/12/2026 às 11h (horário local).
