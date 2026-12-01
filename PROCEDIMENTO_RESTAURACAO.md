# Procedimento de recuperação local

1. Acessar a pasta autorizada de backups no serviço de nuvem e baixar a cópia datada escolhida.
2. Validar o ZIP com `unzip -t "arquivo.zip"` (ajustar o nome). Extrair em uma pasta nova, sem sobrescrever a versão de desenvolvimento.
3. Conferir HTMLs, assets/css, assets/img, assets/js, robots.txt, sitemap.xml e arquivos ocultos esperados. No Finder, Command + Shift + ponto mostra ocultos.
4. Abrir Terminal na pasta extraída. Executar `python3 -m http.server 8001 --bind 127.0.0.1` (usar porta livre).
5. Abrir `http://127.0.0.1:8001/` e executar os casos de teste. Encerrar o servidor com Control+C na janela correspondente.
6. Registrar resultado, data, cópia utilizada e evidências; manter o ZIP original intacto.

## Reversão em produção — proposta, não executada
Obter aprovação; criar e validar cópia atual antes da mudança; identificar diferenças entre versão atual e versão a restaurar; verificar regras de hospedagem e arquivos de verificação; testar em ambiente de homologação quando disponível; transferir somente arquivos autorizados via FTPS, sem exclusão indiscriminada; validar HTTPS, redirecionamentos, páginas e integrações; registrar alterações e possibilidade de retorno. Caso haja incidente de segurança, investigar a origem antes de republicar qualquer cópia. Não restaurar automaticamente arquivos potencialmente comprometidos. Esta rotina não cobre e-mails, banco de dados ou conta inteira.
