# Casos de teste

Data: 01/12/2026. Pré-condições: backup recuperado do iCloud, Chrome e Mac; internet para integrações externas. Servidor local na porta 8001 para reteste e testes finais.

## CT-BKP-001 — Recuperação e navegação

- **Procedimento:** Baixar ZIP do iCloud, extrair em pasta separada, exibir ocultos, conferir estrutura, abrir index.html e sete destinos do menu.
- **Esperado:** Estrutura recuperada e navegação funcional.
- **Obtido:** ZIP extraído; .htaccess, .well-known, HTML, robots, sitemap e assets presentes; home visível; sete destinos funcionaram segundo executora.
- **Status:** Aprovado no escopo observado.
- **Evidência:** E01–E05; relato.

## CT-BKP-002 — Perguntas frequentes

- **Procedimento:** Abrir Dúvidas; clicar na primeira pergunta duas vezes.
- **Esperado:** Resposta aparece e desaparece.
- **Obtido:** Primeira pergunta abriu e fechou, segundo executora. Demais perguntas não testadas.
- **Status:** Aprovado no escopo observado.
- **Evidência:** Relato.

## CT-BKP-003 — Guia de assuntos

- **Procedimento:** Selecionar Medicamentos e tratamentos.
- **Esperado:** Orientação correspondente e botão de contato aparecem.
- **Obtido:** Título e orientação correspondentes exibidos. Outras opções não testadas.
- **Status:** Aprovado no escopo observado.
- **Evidência:** E06.

## CT-BKP-004 — Artigos

- **Procedimento:** Abrir os três artigos pelo menu Artigos.
- **Esperado:** Três artigos abrem corretamente.
- **Obtido:** Três artigos abriram segundo executora; falta de fontes no terceiro registrada separadamente.
- **Status:** Aprovado no escopo observado.
- **Evidência:** Relato.

## CT-BKP-005 — Podcast

- **Procedimento:** Reproduzir via file://; comparar produção HTTPS; repetir via servidor HTTP local.
- **Esperado:** Podcast reproduz no ambiente web adequado.
- **Obtido:** Erro 153 via file://; produção e HTTP local funcionaram segundo executora.
- **Status:** Aprovado no escopo observado após reteste.
- **Evidência:** E07; relato do reteste.

## CT-BKP-006 — WhatsApp

- **Procedimento:** Clicar no botão de contato no servidor local; verificar abertura do destino, sem enviar mensagem.
- **Esperado:** Redirecionamento funcional.
- **Obtido:** Funcionou segundo executora; número e texto não foram registrados separadamente.
- **Status:** Aprovado no escopo observado.
- **Evidência:** Relato.

## CT-BKP-007 — Responsividade

- **Procedimento:** Simular iPhone 16 Pro Max (440×956) e SE (375×667); abrir menu; navegar para Contato e rolar.
- **Esperado:** Menu visível e navegação/rolagem funcional sem cortes aparentes.
- **Obtido:** Oito opções visíveis nos dois tamanhos; Contato abriu no SE e rolagem vertical demonstrada; e-mail quebrou linha. Sem medição de overflow.
- **Status:** Aprovado no escopo observado.
- **Evidência:** E08–E10.
