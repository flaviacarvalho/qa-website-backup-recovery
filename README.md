# QA | Recuperação de backup de um site institucional

Estudo de caso de um projeto real, com identificação da cliente omitida nesta versão. Execução em 01/12/2026, no macOS e Chrome. Site estático HTML/CSS/JavaScript.

## Objetivo
Validar a recuperação local de uma cópia da produção armazenada em nuvem e executar testes básicos de navegação, funcionalidades e responsividade, sem modificar a hospedagem.

## Processo
Backup por FTPS, compactação e verificação ZIP, sincronização em nuvem, recuperação isolada e smoke test manual. A rotina semanal foi instalada com launchd e testada por execução manual; o primeiro disparo agendado ainda não foi observado.

## Resultado
7/7 casos aprovados no escopo definido, com um reteste de reprodução de vídeo. Não equivale a cobertura completa, restauração em produção ou certificação de segurança. Os resultados combinam capturas e relatos da executora. Não houve automação dos testes funcionais.

## Documentação
- [Casos de teste](CASOS_DE_TESTE.md)
- [Relatório](RELATORIO_DE_TESTES.md)
- [Investigação do erro 153](INVESTIGACAO_ERRO_153.md)
- [Procedimento de recuperação](PROCEDIMENTO_RESTAURACAO.md)
- [Melhorias](MELHORIAS_IDENTIFICADAS.md)
- [Índice de evidências](evidencias/README.md)

Competências demonstradas: testes manuais, análise de ambiente, reteste, documentação, validação de backup, privacidade e controle de mudanças. Antes de publicar, revisar autorização da cliente e evidências; não publicar o backup ou credenciais.
