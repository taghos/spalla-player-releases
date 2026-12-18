# Changelog

Convenção: [Keep a Changelog](https://keepachangelog.com/pt-BR/1.0.0/) e
[Semantic Versioning](https://semver.org/lang/pt-BR/).

Este arquivo cobre o player em si. Cada versão publicada aqui vira uma
[release pública](https://github.com/taghos/spalla-player-releases/releases)
com o tarball anexado.

## Como ler a severidade

A primeira linha de cada versão é a classificação do seu conteúdo mais grave —
é o que diz se vale pular a versão. `BUG/CRITICAL` pede atualização sem esperar;
`BUG/MAJOR` indica confiabilidade seriamente afetada, com contorno;
`BUG/MEDIUM` é um defeito que só se contorna com desajeito; `BUG/MINOR` é de
baixo risco. Versão sem correção abre com o risco da maior mudança (`MAJOR`,
`MEDIUM`, `MINOR`) ou com o tipo predominante (`DOC`, `BUILD`, `CLEANUP`,
`OPTIM`, `REORG`). Cada entrada repete a própria classificação.

## [1.3.9] — 2026-12-18

BUG/MAJOR

### Fixed

- BUG/MAJOR — Em TVs antigas (Chromium anterior ao 76, como Tizen 5 e webOS
  4/5), o embed ficava em tela preta: o pré-carregamento dos SDKs de anúncios,
  feito no construtor de toda TV, usava `Promise.allSettled`, que não existe
  nesse Chromium — o `TypeError` matava o script antes de qualquer interface e
  sem emitir evento nenhum. Assentamento próprio equivalente no lugar.
- BUG/MAJOR — Nas mesmas TVs, com a entrega entre espectadores ligada por
  flag, o player montava mas o vídeo não começava nunca: o modo alternativo
  de busca sobrescreve o atendimento de `http`/`https` da página inteira e
  devolve os segmentos comuns ao caminho que precisa de `AbortController`
  (Chromium 66) — sem a API, cada segmento pendurava em silêncio, com capa,
  controles e nenhum erro. Nessas motorizações o modo fica de fora e a
  reprodução segue por HTTP.

## [1.3.8] — 2026-12-11

BUG/MAJOR

### Fixed

- BUG/MAJOR — Ao vivo, a queda da transmissão seguida de reinício na origem
  (queda dos sinais, sessão encerrada e aberta de novo com numeração nova)
  deixava o vídeo parado para sempre: a falha do download era de um tipo que o
  player ignora de propósito e o vídeo ficava preso em busca, exatamente o
  estado em que a vigia de inanição zerava a própria contagem e nunca mais
  agia — só recarregar a página resolvia. Em live a vigia agora segue contando
  com o vídeo em busca e age a cada ~10 segundos enquanto ele estiver parado,
  sem teto de episódio; depois de um minuto de tentativas sem sucesso, recarrega
  o manifesto pelo mesmo caminho da retomada de live. Em VOD nada muda: a
  calma do espectador na busca e o teto de ações do episódio teimoso continuam
  valendo. Reproduzido numa live simulada que some por 56s e volta: sem o
  conserto a imagem ficava parada até o fim; com ele, a reprodução volta
  sozinha logo depois da transmissão retornar.

### Changed

- MINOR — Ao vivo, a volta depois de uma queda de transmissão ficou mais
  rápida: o estado dos sinais que o poll de status já traz antecipa a
  tentativa de recuperação para o instante em que o sinal volta no backend —
  o prazo do poll (5s) mais a carga, em vez de esperar o próximo ciclo da
  vigia (~10s) ou o recuo da escada de recuperação (~30s), que somavam dezenas
  de segundos entre o encoder religar e a imagem voltar.

## [1.3.7] — 2026-12-10

BUG/MAJOR

### Fixed

- BUG/MAJOR — Ao vivo, a reprodução podia congelar para sempre com o player
  dizendo "tocando" quando a transmissão corria à frente do relógio: o
  pedido de um segmento ficava retido na fila esperando a entrega entre
  espectadores e, podado o segmento da playlist, o pedido não era mais
  retomado nem cancelado — nem erro, nem tempo limite; a imagem parava até o
  espectador recarregar. Dois consertos: o pedido retido é solto na hora em
  que a playlist poda o segmento dele e a busca segue pela CDN, que costuma
  conservar o acervo além da playlist; e o vigia de inanição, que já
  recuperava reprodução parada sem erro sob demanda, agora atua também ao
  vivo, pela mesma retomada e escada — recarrega o stream sem refazer a
  carga nem perder a sessão. Medido numa live simulada adiantada: sem o
  conserto a imagem parava aos três minutos e não voltava; com ele, nenhum
  congelamento em sete minutos de acompanhamento.

## [1.3.6] — 2026-12-09

BUG/MAJOR

### Fixed

- BUG/MAJOR — Em vídeo com anúncio de cliente (VAST/VMAP), o pré-roll podia
  começar antes de o espectador dar play. O SDK do IMA inicia o intervalo
  assim que o player o prepara, sem esperar o comando de início — e era esse
  comando que segurava o anúncio até o primeiro play do conteúdo. Com
  `autoplay: false` o anúncio nascia sem gesto: onde o navegador recusa o
  `play()`, o anúncio piscava e o player ficava com a barra do anúncio — sem
  linha do tempo, tempo e menu — sobre o vídeo parado, sem o evento `adend`;
  onde o navegador aceita, o anúncio tocava com som e o vídeo começava sozinho
  atrás dele. O anúncio volta a esperar o primeiro play do conteúdo, e a barra
  normal retorna sempre que o intervalo termina, inclusive quando o navegador
  recusa o anúncio a tocar.
- BUG/MEDIUM — Com autoplay, se o navegador só aceita tocar mudo e o vídeo tem
  anúncio de cliente, o anúncio pausava o vídeo antes do primeiro quadro; o
  player lia essa pausa como recusa do autoplay, devolvia o som, e o vídeo
  ficava parado ao fim do anúncio até o espectador clicar. O mesmo caso
  levava para o mudo quem podia ouvir. A pausa feita pelo anúncio não entra
  mais nessa decisão: o vídeo retoma ao fim do anúncio como tinha começado.

## [1.3.5] — 2026-12-09

MINOR

### Changed

- MINOR — Melhorias de performance.

## [1.3.4] — 2026-12-04

MINOR

### Changed

- MINOR — Em live, o sinal atual do painel de estatísticas passa a vir do
  `sp_sinal_atual` do backend, entregue na configuração e no status e
  renovado a cada consulta de status. Antes o painel mostrava o sinal que o
  player tinha escolhido para carregar, que nem sempre é o sinal no ar; agora
  a coluna "Atual" mostra exatamente o que o backend informa e `-` quando
  nenhum sinal está no ar.

## [1.3.3] — 2026-11-30

MINOR

### Added

- MINOR — Google Analytics volta a acompanhar conteúdos por ID, inclusive no
  embed em iframe: usa `sp_ga_tag` ou a tag padrão, envia a identificação do
  espectador e do conteúdo e os eventos de reprodução do player anterior.
  A coleta pode ser desligada pelo plugin `google-analytics`, fica fora da
  cópia offline e não interfere no Analytics da página hospedeira.

## [1.3.2] — 2026-11-27

BUG/MINOR

### Fixed

- BUG/MINOR — Live encerrada podia entrar numa sequência de recomeços que
  ninguém consegue contornar. Duas situações: com a transmissão encerrada e o
  acervo servido pelo mesmo manifesto, o fim da reprodução era reemitido a
  cada checagem de status; e quando a origem passava a recusar o manifesto
  (404) depois do fim, a recuperação automática recarregava a carga em
  rodadas, cada uma tocando os últimos segundos e acabando de novo, até a
  página fechar. O estado da transmissão agora fecha no primeiro aviso de
  fim, uma retomada anunciada depois do fim não recarrega, e mídia já
  acabada com a origem recusando é descarregada uma única vez, sem escada de
  recuperação — o erro continua saindo em eventos e telemetria.

### Added

- MINOR — Telemetria ganha `recarga_midia`: a recarga que a retomada de uma
  live faz fora do caminho de carga normal não cria nova sessão de medição e
  até agora não deixava rastro identificável — só um play no segundo zero
  seguido de salto para a borda viva. O evento sai com o motivo
  (`retomada_live`) e a posição da mídia antes da recarga.

## [1.3.1] — 2026-11-25

MINOR

### Added

- MINOR — VOD pode ser baixado e assistido sem rede. O download passa pela
  autorização de sempre e guarda o vídeo na maior qualidade, todos os áudios,
  legendas, miniaturas, capítulos e capas.
  Um `load()` de conteúdo baixado toca da cópia mesmo online — sem anúncios,
  troca de CDN nem cast — e volta pela rede se a cópia falhar. Eventos
  `offlineprogress`, `offlinecomplete`,`offlineerror` e `offlineremoved`;
  erros `OFFLINE_UNSUPPORTED`,`OFFLINE_NOT_ALLOWED`, `OFFLINE_QUOTA` e
  `OFFLINE_ABORTED`;
  botão`download` na barra quando o conteúdo é liberado. Todo evento público passa
  a levar `offline`, e `getStats().cdn` reporta `Offline` na cópia.
- MINOR — A telemetria gerada sem rede fica guardada no navegador (até 500
  lotes, 10 MB e sete dias) e é enviada quando a conexão volta.
- MINOR — A página de embed traz um service worker, publicado em
  `/player/sw.js`, para abrir sem rede quando há cópia baixada. Ele busca
  sempre a rede primeiro e só é registrado onde o conteúdo libera download ou
  já existe cópia; `sw-desligar.js`, publicado no lugar do `sw.js`, o desliga.

## [1.3.0] — 2026-11-24

MINOR

### Added

- MINOR — Otimizações internas de performance na telemetria.

## [1.2.14] — 2026-11-24

MINOR

### Added

- MINOR — A requisição de autorização (`/cache/auth`) leva o localizador da
  instância na query, em `loc=`: é o código que o espectador dita ao suporte,
  o mesmo exibido na tela de erro e na marca anti-pirataria, e agora chega ao
  backend junto do `uid` e do `aid` em cada autorização — inclusive na
  segunda tentativa de playlist.

## [1.2.13] — 2026-11-23

MINOR

### Added

- MINOR — A marca anti-pirataria respeita a configuração de conteúdo
  `lm_vod_pp`: ligada, o overlay aparece desde o início da reprodução e troca
  de posição a cada 60 segundos, em vez do ritmo padrão de 5. Sem `aid` do
  integrador, a marca exibe o localizador da sessão — o recurso deixou de
  exigir o identificador do cliente para aparecer. Fundo e texto ficam a 10%
  de opacidade, discretos sobre o vídeo.

## [1.2.12] — 2026-11-18

BUG/MINOR

### Fixed

- BUG/MINOR — O primeiro clique no botão de Libras mostrava "Tradução em Libras
  indisponível" e só o segundo abria o avatar. Agora o primeiro clique espera o
  avatar terminar de carregar e já o exibe.

## [1.2.11] — 2026-11-18

BUG/MINOR

### Fixed

- BUG/MINOR — Refinamento do desarme da inanição de mídia introduzido na
  1.2.10, medido em produção: o episódio que a retomada leve não resolve
  martelava a mesma ação a cada trinta segundos por horas — uma única aba
  esquecida contou mais de dois mil disparos sem nenhuma retentativa na
  escada. Agora a terceira ação do episódio engaja a escada de recuperação
  completa (que troca de origem e tem orçamento e espera próprios), o episódio
  encerra as ações após quatro tentativas e a escada esgotada não é mais
  provocada. Junto, o diagnóstico do episódio volta a carregar a posição e o
  buffer do momento, que chegavam vazios desde a 1.2.10, e passa a contar as
  ações do episódio — é o que separa a retomada leve da escalada na leitura.

## [1.2.10] — 2026-11-16

BUG/MAJOR

### Fixed

- BUG/MAJOR — Ao vivo e sob demanda, a reprodução podia congelar para sempre
  com o player dizendo "tocando": um pedido de segmento ficava pendente sem
  resposta, sem erro e sem tempo limite, e nenhum caminho de recuperação
  enxergava aquele estado — a imagem parava no meio da aula até o espectador
  buscar outro ponto ou fechar. Dois consertos: quando o mesmo segmento
  acumula falhas de transferência da entrega entre espectadores, a tentativa
  seguinte dele vai direto à CDN em vez de disputar de novo a fila do peer;
  e um vigia de inanição observa o relógio da mídia — parado com o buffer
  vazio enquanto "tocando" — e manda a retomada leve abortar o pedido
  pendente e refazer o streaming, sem recarregar a carga nem perder a
  posição. Diagnóstico novo na telemetria para ler o episódio depois.

- BUG/MINOR — Conteúdo com intervalo comercial configurado sem URL no console
  acumulava um erro de anúncio a cada carga: o pedido partia para o SDK sem
  a tag, que recusa de imediato (AdError 1013). Entrada de VAST, VMAP ou IMA
  sem URL não é mais contada como publicidade nem pedida — o que não tem
  tag não vira intervalo.

- BUG/MINOR — O evento `firstplaying` não saía em parte das sessões que de
  fato tocaram: a medida do tempo até o primeiro quadro, cravada pelas
  estatísticas da engine na decodificação — que pode acontecer antes de
  qualquer reprodução em partidas lentas — era tomada pelo marcador de
  emissão, e o evento nunca era publicado. O marcador agora é próprio; a
  medida continua preferindo a da engine. Funil de partida e contagem de
  `initerror` voltam ao valor real.

## [1.2.9] — 2026-11-12

BUG/MAJOR

### Fixed

- BUG/MAJOR — Em iPhone com iOS anterior a 17.1 — incluindo o 16.7, o mais
  novo que o iPhone X aceita — o player novo não tocava nada: ao vivo ficava
  no carregamento com o selo "ao vivo" e nenhum aviso, e o vídeo sob demanda
  falhava igual. Nesses aparelhos o navegador expõe o MediaSource sem
  implementá-lo, e a reprodução sai pelo caminho nativo do sistema, que busca
  o manifesto por conta própria — sem a credencial da mídia que o player
  anexa a cada requisição do outro caminho. A origem recusava esse pedido e a
  reprodução morria antes do primeiro quadro, repetindo a tentativa algumas
  vezes antes de falhar. Agora a credencial viaja na própria URL entregue ao
  aparelho quando o caminho é o nativo, como o player anterior fazia.

## [1.2.8] — 2026-11-11

MINOR

### Changed

- MINOR — Em live com anúncios costurados pelo servidor (DAI), a telemetria
  passa a rotular também a entrega pela origem própria da Spalla
  (`Spalla_DAI`), além do host Akamai já coberto; a reserva segue com o
  próprio nome.

## [1.2.7] — 2026-11-10

MINOR

### Changed

- MINOR — Ao vivo, a entrega entre espectadores aproveita melhor o vídeo que
  outros espectadores já têm em mãos: o que está sendo baixado por um deles
  agora é anunciado ao grupo, e os demais esperam essa cópia em vez de cada
  um buscar a própria na origem; a busca antecipada também cobre 60s a mais
  de vídeo, dando tempo para a cópia circular antes de cada espectador
  precisar dela.

## [1.2.6] — 2026-11-09

MINOR

### Changed

- MINOR — Ao vivo, a entrega entre espectadores engaja mais cedo: a espera
  inicial cai de cerca de 100s para 40s de reprodução, então sessões curtas
  deixam de ficar inteiramente na origem, e passa a cobrir mais do vídeo
  recém-publicado. Quando ela insiste em falhar, a reprodução volta à origem
  por um minuto e a entrega religa sozinha, em vez de seguir tentando sobre a
  mesma rota ruim.

## [1.2.5] — 2026-11-09

BUG/MINOR

### Fixed

- BUG/MINOR — O evento `start` das mensagens saía sem os campos `played`,
  `playedIntervals` e `playedPercent`, que o player anterior enviava; e o
  evento `mediaview`, postado a cada mudança do percentual assistido, deixou
  de existir — quem acompanhava o percentual por esse evento nunca recebia
  nada. Agora o `start` leva os mesmos intervalos dos demais eventos e o
  `mediaview` volta a sair a cada mudança do percentual (uma única vez em
  transmissão ao vivo, onde não há duração). Junto, o evento `error` volta a
  levar a mensagem também no campo `message`, que alguns erros do player
  anterior usavam sozinhos.

## [1.2.4] — 2026-11-09

BUG/MINOR

### Fixed

- BUG/MINOR — O percentual assistido (`playedPercent`) das mensagens saía como
  fração completa, com todas as casas decimais; o player anterior arredondava
  a duas casas e chegava a 1 no fim do conteúdo, onde a fração completa sai
  0.99999 — quem compara com 1 para marcar o conteúdo assistido não fechava
  a conta. Agora `stats`, `load` e `progress` mandam o percentual arredondado
  a duas casas decimais, como lá.

## [1.2.3] — 2026-11-09

BUG/MINOR

### Fixed

- BUG/MINOR — O evento `progress` das mensagens para quem embute o player por
  iframe saía sem os campos `played`, `playedIntervals` e `playedPercent`, que
  o player anterior enviava em cada notificação de progresso; quem acompanha
  o percentual assistido por esse evento não tinha de onde ler o valor — os
  campos só existiam no `stats` de 1 segundo e no `load`. Agora o `progress`
  leva os mesmos intervalos de reprodução, na mesma escala.

## [1.2.2] — 2026-11-06

BUG/MAJOR

### Fixed

- BUG/MAJOR — Transmissões ao vivo deixavam de usar a entrega entre
  espectadores e voltavam 100% à origem: o ciclo de atualização de estado
  (a cada 5 segundos) reenvia a configuração inteira mesmo sem mudança, e a
  reconfiguração reiniciava o contador da partida do motor de entrega, que
  precisa de dez mídias servidas pela rede antes de engajar a distribuição.
  Sob o ciclo, a partida nunca terminava: o motor ficava desligado para
  sempre e deixava até de se anunciar para formar os grupos de espectadores —
  numa transmissão de grande audiência, as sessões com entrega ativa caíram
  de quase metade para menos de 2%. O defeito entrou na 1.1.32 com a afinação
  da partida em vídeo sob demanda e afetou as versões até a 1.2.1; agora a
  partida só é reiniciada quando o conteúdo troca entre ao vivo e vídeo sob
  demanda. A reprodução nunca foi afetada — o espectador não via nada; o
  custo era da origem.

## [1.2.1] — 2026-11-06

MINOR

### Added

- MINOR — Otimizações internas de performance na telemetria.

## [1.2.0] — 2026-11-05

MINOR

### Added

- MINOR — Otimizações internas de performance na telemetria.

## [1.1.33] — 2026-11-05

MEDIUM

### Added

- MEDIUM — Em rede intermediária, a qualidade automática oscilava entre
  resoluções sem parar: os limiares de subir e de descer eram o mesmo valor,
  e a estimativa de banda rondando a borda de uma variante invertia a
  escolha a cada intervalo de troca — cada inversão engasgava a imagem com o
  buffer curto. Subir agora exige folga de 15% de banda sobre a variante
  nova e 20 segundos desde a última queda; descer segue livre, porque fome
  de buffer não espera. Custo assumido: com banda entre o bitrate do topo e
  15% acima dele, a qualidade fica um degrau abaixo por estabilidade. Para
  ignorar a regra, fixe a qualidade pela API (`setVideoQuality`).

## [1.1.32] — 2026-11-05

MINOR

### Added

- MINOR — Otimizações internas de performance na telemetria.

## [1.1.31] — 2026-11-05

BUG/MINOR

### Fixed

- BUG/MINOR — Na skin samba, caixa estreita ficava sem controle de volume: a
  fileira de larguras menores herdou a composição do celular do player de
  produção, que não traz mudo nem volume. Eles voltam à fileira estreita, o
  tratamento compacto que era da faixa de 360px passa a valer abaixo de 480px
  para tudo caber (abaixo de 360px o slider sai, como no celular do
  original), e o contador de tempo volta para dentro da fileira, na posição
  do player anterior. O tempo sai para a linha acima da barra apenas na
  fileira pedida explicitamente pelo integrador (`?controls=`,
  `setControls`), que não acompanha a faixa da caixa e não caberia com ele
  dentro — o limiar dessa exceção sobe de 480px para 600px de caixa, largura
  em que a fileira explícita já transbordava mesmo antes deste conserto.

## [1.1.30] — 2026-10-30

BUG/MINOR

### Fixed

- BUG/MINOR — Em live com anúncios costurados pelo servidor (DAI), o rótulo
  de CDN da telemetria apontava a CDN ativa do player, que ali é só a
  reserva: o manifesto costurado traz os segmentos pela URL do host escolhido
  no anúncio, e 87% do tráfego de uma live grande estava rotulado como a
  origem de reserva. O rótulo agora segue o host que entrega os segmentos —
  a costura sai como `Akamai_DAI`, a reserva mantém o próprio nome e fora do
  DAI nada muda.

## [1.1.29] — 2026-10-29

BUG/MEDIUM

### Added

- MINOR — O nome `like` numa lista explícita de `controls` (construtor,
  `setControls` ou `?controls=`) ativa o botão de curtidas na barra, mesmo
  sem a flag de curtidas do backend. Como no player anterior, a lista é quem
  fala; a flag `sp_player_curtidas` segue ativando sozinha, e o formato
  legado de `controls` mantém o comportamento de sempre.

### Fixed

- BUG/MINOR — Na skin `samba`, o botão de legenda usava um desenho próprio e o
  de PiP o ícone padrão do motor; nenhum dos dois era o do player de produção,
  que é a referência da skin. Os dois agora usam os glifos de lá — legenda com
  o mesmo desenho ligada e desligada, sem o risco sobreposto, e PiP com o
  quadro e o quadradinho do canto.

- BUG/MINOR — Na skin `samba`, passar o cursor por um botão da barra desenhava
  uma linha escura logo acima dele: a dica de texto do hover nasce acima da
  fileira, e a rolagem horizontal de listas longas a corta — só na `samba`,
  cujo painel é mais alto que os botões, sobrava uma fatia visível. A dica
  nunca chegou a aparecer em skin nenhuma; desligada até ganhar um lugar fora
  do corte, como no player de produção, que não tem rótulo no hover.

- BUG/MEDIUM — A lista de `controls` era aplicada na ordem em que era escrita;
  no player anterior ela dizia apenas **quais** controles aparecem, sobre uma
  fileira de layout fixo. Quem veio da integração antiga passou a ver a barra
  desfigurada — botões amontoados à esquerda, sem o espaço elástico que separa
  o bloco da direita, e cada botão fora do lugar de lá. A lista explícita agora
  usa a fileira do player de produção, igual em qualquer skin: a lista escolhe
  quem aparece e a fileira nunca muda. `settings` volta a acender o botão de
  qualidade, que era o mesmo controle no formato anterior, e o que a lista
  legada não conhecia — PiP e botões de plugin — segue os próprios
  interruptores (`pip`, `enableLikes`), como seguia no player anterior. A
  lista legada também é traduzida quando vem pela query string
  (`?controls=`), que antes recebia os nomes brutos e montava a fileira com
  nomes desconhecidos.

## [1.1.28] — 2026-10-29

BUG/MEDIUM

### Fixed

- BUG/MEDIUM — A flag de rebuffer ficava presa em `true` pelo resto da
  sessão depois de um buffering que terminava sem um novo evento `playing`
  na mídia — em gagueja ou logo após um seek, o elemento nunca sai do
  estado playing, e cada segundo da sessão passava a contar como travado.
  Numa live de apostas, 98,5% dos pings marcados em rebuffer tinham o
  playhead avançando normalmente. O fim do buffering da engine agora
  encerra o rebuffer, além dos sinais de mídia que já fechavam.
- BUG/MINOR — Partidas mais rápidas que o módulo de telemetria perdiam o
  evento `firstplaying` (e os demais do arranque): os listeners só eram
  ligados depois do WebAssembly carregar, e o marco de “assistiu” saía
  apenas quando o espectador demorava a tocar — nas partidas mais rápidas, a maioria das sessões ficava sem ele. Os eventos de
  reprodução agora são registrados desde a criação do coletor e drenados na
  chegada do módulo, com o horário original.

## [1.1.27] — 2026-10-28

BUG/MINOR

### Fixed

- BUG/MINOR — O bloqueio por referrer não mostrava a imagem enviada pela
  autorização e expunha o código `REFERRER_BLOCKED` na tela. A thumb do
  `/auth` agora fica como fundo do poster, e o código técnico não aparece no
  overlay.

### Changed

- MINOR — A retomada do automático em qualidade fixa (1.1.25) ficou menos
  gatilho: fome logo depois de um seek não conta — quem fixa a qualidade e
  navega pela aula aterrissa em trechos sem buffer o tempo todo, e o primeiro
  `waiting` retomava o ajuste contra a intenção do espectador, que refixava
  na sequência; e a retomada agora exige duas fomes na mesma altura, porque
  a primeira pode ser oscilação passageira. Refixar outra faixa ou trocar de
  conteúdo recomeça a conta. O evento de telemetria `abr_auto_retomado`
  continua, e deve sair bem menos.

## [1.1.26] — 2026-10-28

BUG/MEDIUM

### Fixed

- BUG/MEDIUM — A escada de retry ficava presa na origem inicial em VOD gravado
  de live: o filtro de CDNs por DVR ignorava que o `lm_live_dvr` da gravação
  sobrevive na configuração, a lista elegível saía com uma origem só (a de
  peso 255, quando existe) e nenhuma troca de CDN acontecia — enquanto a CDN
  inicial falhasse, o conteúdo era inatingível e o player repetia a carga sem
  fim. O filtro agora vale só em live, onde a janela de DVR de fato depende
  da origem. Visto na tempestade de erros de 2026-10-28, com 140 mil eventos
  de um único conteúdo numa CDN bloqueada por WAF.

## [1.1.25] — 2026-10-28

MINOR

### Added

- MINOR — Qualidade fixada à mão volta para o automático sozinha quando o
  vídeo trava por falta de banda: faixa presa não desce sozinha, e o
  rebuffer recorrente nela é o que o espectador relata como “não ajusta”.
  A retomada sai no evento de telemetria `abr_auto_retomado`, com a altura
  presa, para acompanhar o efeito por sessão. Reproduz por `player.bus`
  (`abrautoresumed`); o cast fica de fora.

## [1.1.24] — 2026-10-28

BUG/MINOR

### Added

- MEDIUM — Pre-roll de vídeo próprio por `sp_pre_roll`, com URL HTTP(S) ou
  ID de VOD, destino de clique e skip configurável. A abertura antecede os
  anúncios já configurados, respeita autoplay e o primeiro item da playlist,
  e deixa o conteúdo seguir se a peça falhar.

### Fixed

- BUG/MINOR — Contador e botão de pular compartilham um único bloco
  arredondado; o rótulo em português passa a ser apenas “Pular”.

## [1.1.23] — 2026-10-28

BUG/MEDIUM

### Fixed

- BUG/MEDIUM — O convite para o próximo vídeo da playlist aparece somente nos
  últimos cinco segundos e acompanha a posição da mídia, inclusive em pausas e
  buscas. O avanço automático espera o vídeo terminar, em vez de cortar a
  reprodução cinco segundos depois de abrir o convite.
- BUG/MINOR — A lista lateral da playlist exibe a miniatura de cada vídeo e
  limita títulos longos ao espaço disponível com reticências, sem ultrapassar
  a largura do painel. O título completo continua disponível ao passar o mouse.

## [1.1.22] — 2026-10-22

BUG/MINOR

### Fixed

- BUG/MINOR — A telemetria deixa de contar como rebuffer o tempo em que o
  player está pausado, no fim do conteúdo ou descarregado. A flag
  `fazendo_rebuffer` só desligava no quadro seguinte: pausar no meio de uma
  espera, ou cair no banner de fim depois dela, seguia reportando rebuffer a
  cada ping até o espectador voltar a tocar, e os painéis liam audiência parada
  como rebuffer. Nada muda na reprodução.

## [1.1.21] — 2026-10-22

MINOR

### Changed

- MINOR — Em caixas de menos de 360px, comuns em celular, as skins `vibranium` e
  `samba` encolhem a fileira de controles e o menu de configurações, que antes
  ficavam grandes demais. A raiz do player publica a nova classe `sp-w-xs` a
  partir de 360px. No celular, os ícones do menu da `samba` seguem a mesma
  medida compacta e a `vibranium` volta a listar as estatísticas no menu.

## [1.1.20] — 2026-10-22

MINOR

### Added

- MINOR — Falha de reprodução não vira tela de erro na primeira ocorrência. O
  player percorre uma escada de recuperação: os primeiros degraus são leves e
  reusam a sessão — a engine refaz manifesto e segmentos e continua do mesmo
  ponto, sem refazer autorização nem configuração —, o segundo deles troca de
  CDN antes, e o último de cada rodada refaz a carga inteira, como recomeçar o
  player, prendendo a menor qualidade. O ciclo se repete duas vezes por
  padrão antes de abrir a tela, que passa a oferecer nova tentativa para todos
  esses códigos. `MEDIA_ERROR`, `MANIFEST_ERROR`, `STREAMING_ERROR`,
  `TEXT_ERROR` e `DRM_ERROR` fatais entram na escada junto das falhas de
  transporte; `NETWORK_ERROR` segue ilimitado e sem tela. O orçamento é
  `maxRetries × ciclos`, com `ciclos` novo em `autoRetry` (padrão 2), renovado
  após 30 segundos de reprodução estável, que também devolve a qualidade livre.
  Com `?cdn=` ou `setCdn()` fixando a origem, os degraus de CDN ficam de fora.
  Recusas de acesso, conteúdo inválido e erros de uso da API seguem sem
  retentativa.

## [1.1.19] — 2026-10-22

BUG/MINOR

### Fixed

- BUG/MINOR — Os itens do seletor de qualidade da skin `samba` deixam de ter
  cantos arredondados.
- BUG/MINOR — O menu de velocidade da skin `samba` volta a ser uma lista
  vertical simples, sem o ajuste contínuo nem os botões em cápsula, e a
  velocidade 1x aparece como "Normal".

## [1.1.18] — 2026-10-22

BUG/MINOR

### Fixed

- BUG/MINOR — O controle de velocidade fica oculto por padrão em lives, com
  ou sem DVR, em todas as skins. O integrador pode habilitá-lo incluindo
  `playback_rate` na lista explícita de controles.

## [1.1.17] — 2026-10-21

BUG/MAJOR

### Fixed

- BUG/MAJOR — Em transmissões ao vivo, a camada interna de entrega de vídeo
  podia encaixar um trecho de outro momento no lugar do atual: a imagem
  saltava, travava por alguns segundos e áudio e vídeo saíam de fase.
  Corrigida a identificação dos segmentos nessa camada e adicionada uma
  conferência de continuidade que descarta o que chega fora de lugar.

### Changed

- MEDIUM — Erros `UNKNOWN` deixam de abrir a tela de erro, emitir o evento
  público `error` ou interferir na recuperação e no miniplayer. O diagnóstico
  segue somente na telemetria, como `erro_unknown`, sem `error` nem `initerror`.

## [1.1.16] — 2026-10-21

BUG/MEDIUM

### Fixed

- BUG/MEDIUM — Corrige lives com Google DAI que não iniciavam no desktop
  quando um dos sinais estava indisponível e os encoders anunciavam bitrates
  diferentes. O pré-roll de cliente também deixa de impedir a reserva sem
  anúncios do servidor caso o manifesto costurado falhe.
- BUG/MINOR — Remove a seleção duplicada de áudio em transmissões com áudio
  multiplexado quando variantes ainda não identificadas repetem a faixa já
  conhecida, preservando idiomas e opções multicanal reais.

## [1.1.15] — 2026-10-20

MINOR

### Added

- MINOR — Otimizações internas de performance na telemetria.

## [1.1.14] — 2026-10-20

MINOR

### Added

- MINOR — Otimizações internas de performance na telemetria.

## [1.1.13] — 2026-10-20

MINOR

### Added

- MINOR — Otimizações internas de performance na telemetria.

## [1.1.12] — 2026-10-19

MINOR

### Changed

- MINOR — Lives ao vivo agora mantêm de 25 a 30 segundos de vídeo já baixado
  à frente da reprodução (antes, 15 a 20), para assistir sem engasgos em
  redes instáveis. Em contrapartida, a transmissão chega com cerca de 10
  segundos a mais de atraso em relação ao ao vivo.

## [1.1.11] — 2026-10-19

MINOR

### Added

- MINOR — Otimizações internas de performance na telemetria.

## [1.1.10] — 2026-10-19

MINOR

### Added

- MINOR — Otimizações internas de performance na telemetria.

## [1.1.9] — 2026-10-19

BUG/MEDIUM

### Fixed

- BUG/MEDIUM — Legendas externas em SRT informadas pela configuração do vídeo
  passam a aparecer no menu e na reprodução, mesmo quando ausentes do manifesto.
- BUG/MINOR — O item de estatísticas da skin `vibranium` volta a abrir o painel
  depois de anúncios ou outras reconstruções da barra de controles.

## [1.1.8] — 2026-10-19

MINOR

### Added

- MINOR — Otimizações internas de performance na telemetria.

## [1.1.7] — 2026-10-19

MINOR

### Added

- MINOR — Otimizações internas de performance na telemetria.

## [1.1.6] — 2026-10-17

BUG/MAJOR

### Fixed

- BUG/MAJOR — Em live com dois sinais redundantes (inclusive com anúncios
  costurados pelo DAI), a queda de um sinal antes do início fazia a carga
  falhar com erro de rede, mesmo com o outro sinal no ar. A playlist que não
  responde agora é pedida ao outro sinal já na tentativa seguinte, e as demais
  qualidades passam a preferir o sinal que respondeu.

- BUG/MAJOR — Se o stream com anúncios costurados pelo DAI não carregar, a
  reprodução segue pelo conteúdo normal, sem anúncios do servidor, em vez de
  exibir erro. O `daifallback` é emitido com `reason: 'erro_ao_iniciar'`.

### Changed

- MINOR — Após recarregar a página, o player volta a iniciar pela CDN definida
  na configuração, mesmo que uma troca automática tenha ocorrido antes.

- MEDIUM — `NETWORK_ERROR` não exibe aviso de erro e retenta sem limite,
  mesmo com recuperação automática desligada ou limite zero. As esperas
  continuam progressivas, com teto padrão de 30 segundos; nova carga ou
  interrupção da sessão cancela as tentativas.

- MINOR — Otimizações internas de performance na telemetria.

## [1.1.5] — 2026-10-15

BUG/MINOR

### Fixed

- BUG/MINOR — O parâmetro `info=1` no embed mostrava o painel de estatísticas
  legado, com o vocabulário dele e sem CDN, sinal nem latência, no
  lugar do painel do player. O nome `statistics` só entra nos menus com o
  botão do plugin registrado.

## [1.1.4] — 2026-10-14

MINOR

### Added

- MINOR — Otimizações internas de performance na telemetria.

## [1.1.3] — 2026-10-14

MINOR

### Added

- MINOR — Otimizações internas de performance na telemetria.

## [1.1.2] — 2026-10-14

BUG/MINOR

### Fixed

- BUG/MINOR — Erros recuperáveis deixam de gerar eventos de erro na telemetria,
  inclusive durante a inicialização. Falhas fatais continuam sendo enviadas.

## [1.1.1] — 2026-10-14

MINOR

### Changed

- MINOR — Otimizações internas de performance na telemetria.

## [1.1.0] — 2026-10-08

MEDIUM

### Added

- MEDIUM — Vídeos marcados como 360 graus passam a ter projeção esférica,
  navegador direcional, arraste, zoom e modo de tela dividida para Cardboard.
  PiP, Cast, AirPlay e fullscreen exclusivo do vídeo ficam indisponíveis nesses
  conteúdos; dispositivos sem WebGL mantêm a reprodução plana com aviso.

## [1.0.19] — 2026-10-08

BUG/MEDIUM

### Fixed

- BUG/MEDIUM — Otimizações internas de performance na telemetria.

## [1.0.18] — 2026-10-08

BUG/MEDIUM

### Fixed

- BUG/MEDIUM — Otimizações internas de performance na telemetria.

## [1.0.17] — 2026-10-08

BUG/MEDIUM

### Fixed

- BUG/MEDIUM — Otimizações internas de performance na telemetria.

## [1.0.16] — 2026-10-07

BUG/MEDIUM

### Fixed

- BUG/MEDIUM — Otimizações internas de performance na telemetria.

## [1.0.15] — 2026-10-07

MINOR

### Changed

- MINOR — Otimizações internas de performance na entrega de vídeo, sem
  mudança de API nem de comportamento visível.

## [1.0.14] — 2026-10-06

BUG/MINOR

### Fixed

- BUG/MINOR — Erros durante a inicialização da telemetria passam a ser
  registrados com o localizador e o horário original, em vez de se perderem
  antes dos pings.

## [1.0.13] — 2026-10-06

BUG/MEDIUM

### Fixed

- BUG/MEDIUM — A tela de erro só aparece quando a recuperação automática se
  esgota ou a falha não permite recuperação. Falhas recuperáveis deixam de
  gerar avisos visuais enquanto o player volta a funcionar.

## [1.0.12] — 2026-10-01

BUG/MAJOR

### Fixed

- BUG/MAJOR — Transmissões ao vivo não caem mais na tela de erro (`UNKNOWN`)
  quando uma atualização da playlist chega sem nenhum segmento de vídeo
  disponível; o player segue tentando atualizar e o evento `error` deixa de ser
  emitido como fatal nesse caso.

## [1.0.11] — 2026-10-01

BUG/MEDIUM

### Fixed

- BUG/MEDIUM — A live deixa de ficar para trás do ponto ao vivo quando o
  espectador volta de outra aba ou janela: navegadores congelam abas ocultas
  com vídeo mudo, o relógio da reprodução para, e ao voltar o player retomava
  de onde parou, sem reconquistar a posição. Agora a correção acontece em duas
  escalas — deriva pequena é reconquistada pelo `liveSync`, que acelera até
  1.1x até a folga de início do conteúdo (no LL-HLS, o `PART-HOLD-BACK`
  anunciado pela playlist); atraso grande adquirido fora da aba (cresceu mais
  de 10 s entre a ida e a volta) salta direto para o fio, como o botão "Ao
  vivo". Quem recuou de propósito, pausou, está assistindo por cast ou sob
  anúncio não é arrastado de volta.

## [1.0.10] — 2026-10-01

BUG/MINOR

### Fixed

- BUG/MINOR — As coletas de telemetria passam a carregar o schema base
  completo desde o primeiro evento, com timestamps UTC sincronizados pelo
  servidor e detalhes técnicos de erro sanitizados, sem expor credenciais. O
  `view_id` volta a ser um UUID, sem timestamp concatenado.

## [1.0.9] — 2026-09-30

BUG/MINOR

### Fixed

- BUG/MINOR — O campo `view_start` da telemetria passa a ser enviado como
  epoch inteiro, sem a fração introduzida pela sincronização do relógio.

## [1.0.8] — 2026-09-30

MINOR

### Changed

- MINOR — Vídeo ainda em processamento deixa de cair na tela de erro: o player
  mostra um banner "Vídeo em processamento" sobre a imagem de capa do
  conteúdo, como fazia o player anterior.

## [1.0.7] — 2026-09-30

BUG/MAJOR

### Added

- MINOR — Eventos `aderror` e `daifallback`, também publicados por
  `postMessage` no embed. O primeiro leva o código e a mensagem do erro de
  anúncio (e sai igualmente com o nome antigo `adserror`); o segundo avisa que
  o intervalo comercial costurado ao vídeo não veio e a reprodução seguiu pelo
  conteúdo normal, com o motivo em `reason`.

### Fixed

- BUG/MAJOR — Ativar o picture-in-picture pelo menu dentro de um iframe de
  outra origem não interrompe mais a reprodução: o navegador recusa ali a
  janela de documento, e o player passa a usar o PiP do próprio vídeo. Fora de
  iframe nada muda.
- BUG/MEDIUM — Uma ação da barra recusada pelo navegador deixa de ser tratada
  como falha de reprodução — antes cobria com a tela de erro um vídeo que
  continuava tocando.
- BUG/MINOR — O console não recebe mais um aviso por segundo sobre a
  configuração interna de recuperação de falhas.
- BUG/MEDIUM — A lista de controles no formato antigo
  (`play,pause,time,seekbar,…`) volta a produzir a barra de progresso, o botão
  de tocar e o tempo. Eles sumiam quando a lista chegava pelo iframe, porque a
  tradução dos nomes acontecia duas vezes.
- BUG/MEDIUM — O evento `error` deixa de ser emitido para falhas que o player
  recupera sozinho; só chega quando a reprodução para de fato.
- BUG/MINOR — `subtitleLanguage=null` volta a significar "comece sem legenda",
  com as faixas disponíveis no menu. Antes o vídeo começava legendado.

## [1.0.6] — 2026-09-29

BUG/MINOR

### Added

- MINOR — Miniplayer opcional quando o vídeo sai do viewport
  (`autoPipViewport`) e PiP nativo ao perder foco (`autoPipBlur`), sujeito ao
  suporte e às permissões do navegador. Gatilhos independentes, desligados por
  padrão, configuráveis por construtor, URL e flags do backend, com retorno
  automático sem fechar PiP aberto manualmente. Modos automáticos não atuam
  dentro de iframe.

### Fixed

- BUG/MINOR — Abrir PiP pelo menu enquanto o miniplayer está flutuando
  preserva a reprodução e o retorno à página, sem disputar a posição do vídeo
  entre as duas janelas.

## [1.0.5] — 2026-09-28

BUG/MINOR

### Added

- MINOR — Mensagens de erro exibem o localizador da visualização em destaque,
  selecionável, acompanhado da data e hora da ocorrência em UTC.
- MEDIUM — Recuperação automática de falhas transitórias de rede, com três
  retentativas extras após 2, 4 e 8 segundos, contagem na tela e limite
  configurável pela opção `autoRetry` do construtor.

### Fixed

- BUG/MINOR — Os controles da skin `vibranium` permanecem agrupados nas
  pontas em players estreitos, sem espaços excessivos entre os botões.

## [1.0.4] — 2026-09-28

MINOR

### Changed

- MINOR — Anúncios CSAI em conteúdos verticais passam a informar ao IMA o slot
  9:16 ajustado à área disponível no player, favorecendo a seleção de criativos
  verticais.

## [1.0.3] — 2026-09-25

BUG/MAJOR

### Fixed

- BUG/MAJOR — O receptor do Chromecast não falha mais com o erro 3018 ao
  iniciar em aparelhos sem `Map.getOrInsert()` e `Map.getOrInsertComputed()`.
- BUG/MEDIUM — Fullscreen pedido assim que o botão aparece (ainda com o
  pré-roll de cliente pendente) não entra mais em fullscreen no Safari iOS
  enquanto o anúncio (VAST/VMAP) estiver pendente ou tocando; o fullscreen é
  retomado sozinho ao fim do anúncio. O mesmo vale para mid-roll CSAI iniciado
  com o player já em fullscreen: ele sai para o anúncio e retorna ao fim. Sem
  essa espera, o anúncio (que usa um `<video>` próprio, fora do fullscreen
  nativo do iOS) tocava embutido enquanto a live seguia sozinha em tela cheia.
  A trava agora vale desde a criação do pedido de publicidade, e não só a
  partir da resposta do DAI — essa resposta pode demorar mais que o clique do
  espectador no botão.

## [1.0.2] — 2026-09-24

MINOR

### Changed

- MINOR — A implementação do ABR agora considera o tempo até o primeiro byte
  (TTFB) para ajustes mais precisos em cenários de baixa latência.

## [1.0.1] — 2026-09-23

MEDIUM

### Added

- MINOR — Opção `isApp` no construtor, para distinguir app de TV empacotado do
  navegador da própria TV.

### Changed

- MINOR — A tira de miniaturas (`seekMode: 'strip'`) só ativa quando o
  manifesto traz trilha de imagens (`EXT-X-IMAGE-STREAM-INF` ou
  `thumbnail.vtt`); sem ela, cai para o cursor automaticamente.
- MEDIUM — A skin automática de TV passa a valer só dentro de app (`isApp`);
  `tv` deixou de ser automática em qualquer cenário.

## [1.0.0] — 2026-09-23

MINOR

### Added

- MINOR — Marco de disponibilidade pública para integradores: tarball assinado
  por SHA-256, exemplos de implementação (HTML puro, webOS, Tizen, React, skin
  própria) e documentação detalhada, publicados em
  [taghos/spalla-player-releases](https://github.com/taghos/spalla-player-releases).
