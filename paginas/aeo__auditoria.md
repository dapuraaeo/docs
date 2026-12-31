# Dossiê — Como diagnosticar presença em IA?
- URL canônica observada: https://dapura.ia.br/aeo/auditoria/
- Intenção: conversao
- Estado: fonte R216 comparada; HTTP atual não observado, 1 H1, 3 blocos details.
- Diretivas HTML: index, follow, max-image-preview:large, max-snippet:-1
- Schema da fonte R216: BreadcrumbList, Organization, Service, WebPage, WebSite.
- Evidência: https://github.com/dapuraaeo/schema/blob/main/snapshots/aeo__auditoria.json
- Grafos editoriais propostos: G2 G7 G8 (não é comprovação de conteúdo já implementado em todos os canais).
- Próxima ação: Separar pré-diagnóstico automático, auditoria real e monitoramento; conferir consentimento e conversão sem testar dados em produção.
- Verificação ainda necessária: indexação real, canonical escolhido pelo motor, desempenho e fontes/rotas conforme escopo. Não atribuir resultado de IA a este dossiê.

Revisão: 28/12/2026. A página oficial é a fonte canônica, o GitHub conserva evidências e procedimento.

## Fluxo atual
O site declara que o diagnóstico preliminar gratuito calcula a nota de base a partir das respostas, sem consultar IAs; requer autorização de notificações e informa frequência máxima de uma por dia, contato e cancelamento. A autorização fica no site; os repositórios públicos não contêm dados de leads, inscrições ou identificadores de dispositivos. Não se submeteu o formulário; funcionamento efetivo da entrega e revisão de consentimento permanecem testes separados.

## Revisão de 30/12/2026 — diagnóstico instantâneo publicado

**O que é?** Uma autoavaliação indicativa e gratuita de prontidão digital para AEO, calculada a partir de sete critérios confirmados pelo usuário. A nota de 0 a 100 não é percentual de presença, chance de recomendação, ranking, consulta real às IAs ou previsão financeira. Critério não marcado significa não confirmado, não uma falha comprovada.

| Dimensão | O que considera |
|---|---|
| Presença encontrável | Site acessível e perfil oficial pertinente ao negócio |
| Identidade e confiança | Consistência dos dados e avaliações legítimas |
| Conteúdo para intenção de compra | Respostas de contratação e conteúdo original útil |
| Conhecimento da presença em IA | Primeiro teste declarado em inteligência artificial |

O resultado exibe gráfico, pontos e situação por dimensão, até três prioridades de verificação, uma pergunta comercial contextualizada, e links para contato, planos e auditoria. A auditoria completa é diferente: realiza coleta em cinco sistemas de IA com 30 perguntas e três concorrentes; o monitoramento observa a evolução posteriormente. [Formulário oficial](https://dapura.ia.br/aeo/auditoria/#audit-form) · [Painel à Vista](https://dapura.ia.br/#painel-a-vista).

### Autorização e compatibilidade
O formulário informa a finalidade das notificações e depende da escolha expressa do usuário. Depois de validar os campos, a solicitação nativa é acionada diretamente no clique, com guia visual complementar. Se o navegador já concedeu autorização, o resultado é exibido; se o aviso expirou ou a permissão está bloqueada, são oferecidas instruções conforme o ambiente, sem contornar o navegador. iOS/iPadOS requerem app web na Tela de Início para Web Push nos sistemas compatíveis; nenhuma interface nativa pode ser garantida em todos os aparelhos. O formulário mantém a opção de cancelamento e referência à política de privacidade. [Documentação do Chrome](https://developer.chrome.com/blog/notification-prompts-android?hl=pt-br) · [WebKit](https://webkit.org/blog/13878/web-push-for-web-apps-on-ios-and-ipados/).

### Evidências e limites
Os dois formulários publicados e a navegação foram conferidos; o cálculo foi validado em 256 combinações simuladas e o fluxo de autorização em 408 cenários simulados com 17 perfis (reteste concluído). Simulação não equivale a execução física em cada dispositivo nem prova de entrega de notificações. Não foram criados leads fictícios na produção para esses testes. Dados privados, credenciais e detalhes de integração não integram esta documentação.

## R216 — fonte e escopo

Fonte R216 integralmente comparada; HTTP não confirmado nesta revisão.

[Fontes públicas e limites](https://github.com/dapuraaeo/docs/tree/main/paginas/evidencias-r216).
