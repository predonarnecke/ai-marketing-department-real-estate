# Departamento de Marketing e Social Media com IA para Imobiliárias

**Um template pronto pra adaptar de uma equipe de marketing com 10 agentes de IA, construída no [Grok Bot](https://grok.com).**
Um dono humano, um assistente gestor geral, uma Head de Marketing e uma bancada de especialistas de um trabalho só, que planejam, produzem, revisam, publicam, monitoram e reportam o Instagram e a mídia paga da imobiliária. O humano fica com toda decisão que gasta dinheiro ou fala com cliente.

> Status: template extraído de uma operação real, em funcionamento, de uma imobiliária independente pequena. Nomes, contas, IDs, códigos de imóvel e contatos foram removidos e trocados por placeholders como `{{AGENCY_NAME}}`, `{{INSTAGRAM_HANDLE}}` e `{{CITY}}`.

---

## O problema

Imobiliária pequena precisa postar com constância, responder lead rápido e provar o que funciona, mas não tem departamento de marketing. O dono acaba fazendo tudo: escolher imóvel, tratar foto, escrever legenda, programar post, ler Direct, olhar verba de anúncio e montar relatório. A qualidade cai, a cadência quebra e lead bom fica esperando.

Jogar tudo isso num chatbot genérico também não funciona: ele esquece regra, mistura responsabilidades e faz coisa que ninguém aprovou.

## A ideia

Copiar o jeito que um departamento real funciona:

- **Um trabalho por agente**, com lista explícita de "nunca faz" pra responsabilidades não se sobreporem.
- **Uma cadeia de comando.** Especialistas falam só com a Head de Marketing; só a Head fala com o humano sobre marketing.
- **Entregas por arquivo.** O imóvel passa por pastas com arquivos-marcador (`READY.txt`, `REVIEWED.txt`); o próximo agente só pega pasta com o marcador do anterior.
- **Travas humanas** em dinheiro e em tudo que vai pra cliente.
- **Quieto por padrão.** Rotina sem novidade não manda mensagem, o que também economiza uso do plano.

## Organograma

```mermaid
flowchart TD
    OWNER["Dono / CEO humano<br/>(aprova anúncios, responde clientes, palavra final)"]
    PA["Assistente Pessoal<br/>Gestor geral: agenda, e-mail, tarefas, projetos"]
    ARCH["Arquiteto de Bots<br/>Desenha e audita agentes novos"]
    HEAD["Head de Marketing<br/>Prioridades, calendário, KPIs, ponto único de contato"]

    SM["Social Media<br/>Programa e publica"]
    CS["Estúdio Criativo<br/>Fotos, capas, carrosséis, roteiros de reel"]
    CW["Redator<br/>Legendas, QC, controle de reaproveitamento"]
    SDR["SDR<br/>Lê comentários e Direct, avisa leads"]
    AN["Analista<br/>Insights, anúncios (só leitura), relatório semanal"]
    TR["Radar de Tendências<br/>Pesquisa semanal de posts virais"]
    PM["Mídia Paga<br/>Monta campanhas (sempre pausadas)"]

    OWNER <--> PA
    OWNER <--> HEAD
    OWNER -. "desenha estrutura" .- ARCH
    PA -. "encaminha temas de marketing" .-> HEAD
    HEAD --> SM
    HEAD --> CS
    HEAD --> CW
    HEAD --> SDR
    HEAD --> AN
    HEAD --> TR
    HEAD --> PM
    CS -- "pasta com READY.txt" --> CW
    CW -- "pasta com REVIEWED.txt" --> SM
```

Extra opcional: um **agente de vendas** (closer) com playbook próprio pode ficar fora do time de marketing, pra conversas de venda one a one. Ele não está incluído neste repositório de propósito.

## Os agentes

| Agente | Um trabalho | Nunca faz |
|---|---|---|
| [`head-of-marketing`](agents/head-of-marketing.md) | Prioridades, calendário, KPIs; distribui o trabalho em lote; única voz com o dono | Publicar, tratar foto, escrever legenda, responder lead, gastar verba |
| [`social-media`](agents/social-media.md) | Programa carrosséis revisados e posta stories na hora certa | Editar foto/capa/legenda, definir calendário, responder cliente |
| [`creative-studio`](agents/creative-studio.md) | Transforma lista de códigos em carrosséis prontos; dono dos educativos e roteiros de reel | Publicar, abrir redes sociais, usar IA generativa em foto de imóvel |
| [`copywriter`](agents/copywriter.md) | Escreve legendas, faz o QC do post, controla reaproveitamento por imóvel | Mexer em imagem, programar, definir calendário |
| [`sdr`](agents/sdr.md) | Varre comentários e Direct, registra leads, marca temperatura | Responder sozinho, prometer preço ou condição, publicar |
| [`analyst`](agents/analyst.md) | Relatório semanal, ranking de imóveis, recomendações acionáveis | Publicar, criar peça, mexer em campanha, inventar número |
| [`trend-radar`](agents/trend-radar.md) | Pesquisa semanal de posts imobiliários virais, adaptados em ideias | Publicar, interagir, copiar post, sugerir IA generativa em foto |
| [`paid-media`](agents/paid-media.md) | Propõe e monta campanhas de Meta e Google, sempre pausadas | Ativar campanha ou gastar dinheiro |
| [`personal-assistant`](agents/personal-assistant.md) | Gestor geral do dono: agenda, rascunho de e-mail, tarefas, roteamento | Tocar a operação de marketing, enviar algo sem aprovação |
| [`bot-architect`](agents/bot-architect.md) | Entrevista o dono e desenha agentes enxutos de um trabalho só | Operar os agentes que desenha |

## Fluxo semanal

```mermaid
flowchart LR
    A["1. Cronograma do feed<br/>(Head)"] --> B["2. Lote de carrosséis<br/>(Estúdio)"]
    B --> C["3. Revisão + QC<br/>(Redator)"]
    C --> D["4. Publicação + story<br/>(Social Media)"]
    D --> E["5. Varredura SDR<br/>(SDR)"]
    E --> F["6. Relatório de segunda<br/>(Analista)"]
    F --> G["7. Radar de virais<br/>(Radar)"]
    G --> A
```

1. **Cronograma do feed** ([`feed-batch-schedule`](skills/feed-batch-schedule/SKILL.md)). O dono passa a lista de imóveis. A Head valida cada um no site, aplica os limites de reaproveitamento, marca os destaques de story, desenha um teste por semana e pede aprovação.
2. **Produção de carrossel** ([`carousel-batch-production`](skills/carousel-batch-production/SKILL.md)). O Estúdio trata as fotos, monta capa e slides, confere numa folha de contato e deixa um `READY.txt` em cada pasta final.
3. **Revisão e QC** ([`post-review-qc`](skills/post-review-qc/SKILL.md)). O Redator escreve a legenda, roda o QC mecânico, confere cada número com o site e grava o `REVIEWED.txt`.
4. **Publicação** ([`carousel-publishing`](skills/carousel-publishing/SKILL.md)). O Social Media programa só pasta com `REVIEWED.txt`, nos horários aprovados, e recompartilha o post no story dos destaques do dia.
5. **Varredura SDR** ([`sdr-sweep`](skills/sdr-sweep/SKILL.md)). Duas vezes por dia, lê só o que é novo em comentários e Direct; a Head recebe uma mensagem por varredura (lead quente na hora).
6. **Relatório de segunda** ([`weekly-report`](skills/weekly-report/SKILL.md)). Coleta cedo na segunda, resumo ao dono por volta das 07h, via Head.
7. **Radar de virais** ([`weekly-viral-radar`](skills/weekly-viral-radar/SKILL.md)). Uma rodada por semana; a Head escolhe no máximo duas ideias pro próximo lote.

Veja os horários em [`routines/README.md`](routines/README.md).

## Regras de governança (a parte importante)

1. **O humano aprova tudo que gasta dinheiro.** A Mídia Paga cria campanha pausada; só o dono ativa.
2. **Nenhuma mensagem a cliente sem rascunho aprovado.** Agente que lê conversa de cliente só avisa; a resposta sai exatamente como o dono aprovou.
3. **Hierarquia.** Especialista reporta só à Head. Só a Head (e o assistente pessoal) falam com o dono. Bots não conversam entre si sem motivo, e cada especialista recebe no máximo um pedido por dia.
4. **Idioma.** Toda saída (mensagens, tarefas, arquivos, rotinas) fica no idioma de trabalho da imobiliária; texto pro cliente espelha o idioma e o registro dele. Coloque isso como regra número 1 no topo da descrição de cada agente.
5. **Economia de uso do plano.** Sempre o caminho mais barato: rotina que fica quieta sem novidade, ler só o cabeçalho de arquivo de estado, uma tarefa de navegador por lote, nada de reler relatório antigo.
6. **Fato antes de estilo.** Nunca inventar dado de imóvel. Ordem de verdade: o que o dono disse > o site da imobiliária no dia > planilha/ficha. Número contraditório: omite o número.
7. **Sem IA generativa em foto de imóvel.** Só realce global sutil (prumo, corte, exposição). Render sai com aviso de imagem ilustrativa.
8. **Disciplina de fonte em análise.** Todo número vem com fonte e período; fato não é hipótese; amostra pequena é "inconclusivo".
9. **Credenciais nunca no chat.** Use o cofre da plataforma ou formulários seguros.
10. **Etiqueta do navegador compartilhado.** Um perfil de navegador dedicado ao time de marketing, com janelas de horário fixas por agente, pra dois agentes nunca disputarem a mesma sessão. Perfis reservados a outra pessoa ou função nunca são tocados.
11. **Ação destrutiva exige o dono.** Apagar ou refazer post, mudar padrão de capa/legenda/localização ou story só com aprovação explícita, via Head.

## Conectores usados

Categorias genéricas; plugue o que a sua plataforma oferecer:

- **Meta Ads** (só leitura pro Analista; criação de campanha, sempre pausada, pra Mídia Paga)
- **Google Ads** (planejador de palavras-chave, rascunhos de campanha)
- **Google Analytics 4** (o que vira lead)
- **Google Search Console** (buscas com muitas impressões e poucos cliques)
- **Gmail / Outlook** (assistente pessoal: ler, resumir, rascunhar)
- **Google Drive** (fichas de imóveis, entregáveis)
- **Google Agenda** (assistente pessoal)
- **WhatsApp via plataforma de chatbot** (captura de lead e respostas aprovadas)
- **Instagram via Meta Business Suite** (programação, caixa de entrada, insights)

## Estrutura do repositório

```
.
├── README.md / README.pt-BR.md
├── agents/            uma persona + instruções por papel
├── skills/            playbooks passo a passo (SKILL.md) com {{PLACEHOLDERS}}
├── routines/          exemplos de agenda
├── LICENSE
└── .gitignore
```

## Como adaptar pra sua imobiliária

1. **Preencha os placeholders.** Busque por `{{` e troque: `{{AGENCY_NAME}}`, `{{INSTAGRAM_HANDLE}}`, `{{WEBSITE_URL}}`, `{{CITY}}`, `{{REGION}}`, `{{LANGUAGE}}`, `{{OWNER_TITLE}}`, `{{CURRENCY}}`, `{{POST_SLOT_1}}`, `{{POST_SLOT_2}}`, `{{BRAND_COLOR_HEX}}`, `{{LOCATION_NAME}}`, `{{MIN_SPEND}}`, `{{COUNTRY}}`, `{{EDUCATIONAL_TOPICS_EXAMPLE}}`.
2. **Escreva seu arquivo de regras.** Crie um `RULES.md` na pasta de dados com padrão de capa, formato de legenda, limite de educativos, horários pulados e proibições. As skills apontam pra ele e ele sempre vale mais que a skill.
3. **Crie os agentes.** Pra cada arquivo em `agents/`, crie um Grok Bot com o arquivo como descrição. Dê a cada um avatar e voz distintos, pro time ser fácil de diferenciar.
4. **Ligue os conectores** que você realmente usa; só leitura sempre que der.
5. **Crie as rotinas** de `routines/README.md`, ajustando os horários pros seus slots.
6. **Comece pequeno.** Comece com Head + Estúdio + Redator + Social Media num lote, depois adicione SDR, Analista, Radar e Mídia Paga.
7. **Mantenha as travas humanas.** Não remova as regras de aprovação de anúncio e de mensagem a cliente.

## Contribuindo

Issues e pull requests são bem-vindos, principalmente: skills novas, outros idiomas, outras plataformas (portais, CRMs, TikTok, YouTube) e scripts de QC melhores.

## Licença

[MIT](LICENSE) © The contributors
