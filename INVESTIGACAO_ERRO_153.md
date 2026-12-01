# Investigação — erro 153 do player YouTube

CT-BKP-005 | 01/12/2026

| Ambiente | Resultado |
|---|---|
| HTML aberto via file:// | Erro 153, erro de configuração do player (E07) |
| Site publicado HTTPS | Reprodução funcionou, conforme relato |
| HTTP local em 127.0.0.1:8001 | Reprodução funcionou, conforme relato |

Hipótese: a origem file:// não fornece a identificação esperada pelo player incorporado. O resultado comparativo sustenta uma limitação do ambiente de teste, sem comprovação direta de cabeçalhos de rede. Nenhum código foi modificado. Reteste aprovado; não abrir defeito de produção com base apenas nesse resultado.

Referência técnica para consulta: https://developers.google.com/youtube/iframe_api_reference (evento onError).
