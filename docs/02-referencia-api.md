# Referência da API

## Google Analytics

Na próxima versão, conteúdos carregados por ID voltam a enviar dados ao GA4,
também no embed em iframe. A propriedade vem de `sp_ga_tag` na configuração
do conteúdo/conta; se ausente ou vazia, vale `G-E000BMPWSK`. Uma tag inválida
gera aviso e não é substituída por outra propriedade.

São enviados `spalla_uid` (o valor de `getSessionId()`), `key` (ID do conteúdo)
e um `page_view` por carga. Os eventos `durationchange`, `fullscreenchange`,
`stalled`, `ended`, `seeking`, `seeked`, `waiting`, `playing`, `pause` e
`volumechange` levam também `evento`, `tipo` (`vod`/`live`), `titulo` e
`currentTime` inteiro em segundos. Ajustar a configuração sem nova carga não
duplica a visualização.

Não é preciso instalar o SDK na página pai do iframe: o player o carrega no
próprio documento. A fila `window.spallaDataLayer` fica separada do
`dataLayer`/`gtag` do site; múltiplos players encaminham os eventos apenas
para sua propriedade.

Desative com `features: { "google-analytics": false }` no construtor.
`telemetry` controla a coleta interna da Spalla e é independente. URL direta
e reprodução da cópia offline não ativam o Analytics. Falhas do SDK ou
bloqueadores não interrompem o vídeo; a CSP precisa permitir o serviço.
A integração não apresenta tela de consentimento: o hospedeiro deve
autorizar a coleta antes de habilitá-la.

## Vídeos 360 graus

Conteúdos marcados como `sp_video_360` no backend ativam projeção
equiretangular e navegador circular com quatro direções. É possível arrastar
com mouse/toque, usar WASD e ampliar com roda ou pinça.

O botão `cardboard` oferece tela dividida para visores simples, não WebXR
imersivo. Nas skins embarcadas entra automaticamente com os plugins; inclua
esse nome se informar uma lista personalizada de controles. A orientação por
sensores depende do gesto e da autorização do navegador; sem ela, use o toque.

Durante anúncios a projeção é suspensa e volta com direção e zoom preservados,
em vista única. O miniplayer por rolagem continua funcionando, exceto em
Cardboard. PiP, Cast, AirPlay e fullscreen exclusivo do vídeo (iPhone) ficam
bloqueados nesses conteúdos; fullscreen por container permanece disponível.
Sem WebGL ou com DRM há aviso e reprodução plana. TVs exibem vídeo plano,
sem navegação por D-pad nesta etapa.

`features: { "video-360": false }` desativa projeção e navegador. Fontes por
URL direta não deduzem 360 graus; a ativação depende da configuração do conteúdo.

## Construtor

```js
new SpallaPlayer(elementoOuSeletor, opcoes);
```

O primeiro argumento é um seletor CSS ou um elemento DOM. O segundo é
opcional; qualquer opção informada aqui **sempre vence** o que o backend da
Spalla configurou para aquele conteúdo.

### Compatibilidade com integrações antigas

O construtor também aceita o formato de uma integração anterior:

```js
const player = new SpallaPlayer("player", {
  videoId: "019e6f63-8821-7942-ba28-a7c1b403c5c4", // ou liveId / playlistId
  width: "100%",
  height: "100%",
  autoplay: false,
  muted: true,
  t: 20, // vira startTime
  bar: true, // vira showSeekButtons
  search: false, // vira aiSearch
  info: true, // vira showInfo
  controls: ["play", "pause", "time", "seekbar", "volume", "fullscreen"],
});
```

`videoId`, `liveId` e `playlistId` iniciam a carga automaticamente e a Promise
fica disponível em `player.loadPromise`. Omitir os três mantém o fluxo
moderno, com `await player.load(...)` explícito. O nome novo de uma opção
sempre vence quando os dois forem informados juntos.

### Opções completas

```js
const player = new SpallaPlayer("#player", {
  language: "pt", // pt | en | es; omitido usa o idioma do navegador
  autoplay: true,
  muted: false,
  debug: "warn", // silent | error | warn | info | debug
  aid: "parceiro-x", // identificador de afiliado
  referrer: "https://exemplo.com/", // sobrescreve o referrer enviado
  telemetry: true,
  ads: true,
  skin: "videojs", // ver docs/04-skins-personalizadas.md
  vodBufferingGoal: undefined, // alvo do buffer de VOD em segundos; omitido usa o perfil
  p2pVodDownloadTimeWindow: 60, // segundos de pré-download do VOD com P2P ativo
  showSeekButtons: undefined, // botões de salto de dez segundos
  deviceClass: undefined, // tv | mobile | desktop; só para testes manuais
  isApp: undefined, // roda dentro de app de TV; ver docs/06-tv-webos.md e docs/07-tv-tizen.md
  cast: { receiverAppId: "3C6B9439" },
  features: { ai: true }, // liga ou desliga plugins específicos
  allowUrlParams: false, // ver docs/03-parametros-de-url.md
});
```

Campo omitido preserva o que o backend configurou (ou o padrão do recurso);
`false` e `0` são valores explícitos, não ausência.

| Opção                      | Tipo                 | Efeito                                                                               |
| -------------------------- | -------------------- | ------------------------------------------------------------------------------------ |
| `autoplay`/`muted`/`loop`  | `boolean`            | Estado inicial de reprodução                                                         |
| `startTime`                | `number`             | Segundos iniciais do primeiro VOD; ignorado em conteúdo ao vivo                      |
| `resume`                   | `boolean`            | Retoma de onde parou (backend + armazenamento local)                                 |
| `showSeekButtons`          | `boolean`            | Botões de avanço/retrocesso de dez segundos, quando há linha do tempo                |
| `subtitles`                | `boolean`            | Exibição inicial de legendas externas                                                |
| `enableCc`                 | `boolean`            | Seleção inicial de legenda embutida (CC), separada da externa                        |
| `subtitleLanguage`         | `string \| null`     | Idioma preferido de legenda (`pt-br`, `en-US`, ...); `null` começa sem legenda       |
| `subtitlePosition`         | `'inner' \| 'outer'` | Legenda sobre o vídeo ou numa faixa reservada abaixo dele                            |
| `showInfo`                 | `boolean`            | Painel de estatísticas de transmissão                                                |
| `vodBufferingGoal`         | `number`             | Alvo do buffer à frente de VOD, em segundos; omitido usa o perfil do dispositivo     |
| `p2pVodDownloadTimeWindow` | `number`             | Janela em segundos para pré-download de VOD (CDN e peers) com P2P ativo; padrão `60` |
| `playbackSpeeds`           | `number[] \| string` | Velocidades do menu (positivas, até 16); string separada por vírgulas                |
| `controls`                 | `string[] \| false`  | Lista de controles da barra; `false` oculta e `[]` restaura o padrão                 |
| `cast`                     | `boolean \| object`  | Chromecast/AirPlay; aceita `{ receiverAppId, enabled }`                              |
| `isApp`                    | `boolean`            | App de TV empacotado; sem isso a skin automática de TV não entra                     |

`p2pVodDownloadTimeWindow` aceita um número finito não negativo; zero desliga
esse pré-download. Valor inválido gera aviso e mantém o padrão de 60 segundos.
Ele não altera o buffer normal de reprodução do player.

`vodBufferingGoal` configura o alvo do buffer à frente na reprodução normal do
VOD, inclusive sem P2P. Precisa ser um número finito maior que zero; valor
inválido gera aviso e mantém o perfil do dispositivo. A opção não altera lives,
valores abaixo do mínimo necessário para retomar são ajustados com aviso, e o
alvo pode não ser atingido se a rede ou a disponibilidade de segmentos não
permitirem.

### Miniplayer e PiP automático

Nas versões que incluem essas opções, os dois gatilhos são independentes e
desligados por padrão:

```js
const player = new SpallaPlayer("#player", {
  autoPipViewport: true,
  autoPipBlur: true,
});
```

`autoPipViewport` mostra o player no canto inferior direito quando sua caixa
sai totalmente do viewport. Preserva vídeo e skin, com largura máxima de 320px
adaptada à janela. Voltar à caixa original restaura a posição. Fechar impede
reabertura até a caixa voltar ao viewport e sair novamente. Pausar depois de
abrir mantém o miniplayer; conteúdo já pausado não abre automaticamente.

`autoPipBlur` solicita PiP nativo ao perder foco e integra a ação automática
da Media Session. Não é garantia de abertura: suporte e permissão são exigidos.
No Chrome desktop, a mídia deve estar na página principal, tocando e audível
recentemente, com os critérios de permissão/engajamento do navegador atendidos.
Uma recusa não interrompe o vídeo. Ao retornar ao foco, fecha apenas o PiP aberto
pela automação; PiP manual é preservado. Fechamento manual do PiP automático
suprime novas tentativas até retornar à página.

Autoplay permanece independente. `pip: false` ou
`features: { "auto-pip": false }` desativam ambos. TVs, áudio-only, Cast,
fullscreen e anúncios de cliente pendentes/ativos bloqueiam ativação. Anúncios
costurados no vídeo (DAI) podem continuar. A última instância que começou a tocar
tem prioridade entre vários players. Fim, troca de conteúdo e destruição
restauram os modos automáticos.

Flags do backend: `sp_player_auto_pip_viewport` e `sp_player_auto_pip_blur`,
aplicadas por conteúdo. Construtor vence URL, que vence as flags; `false`
explícito desliga. URL: `?autoPipViewport=1&autoPipBlur=1`, com
`allowUrlParams: true`, já habilitado no embed.

Dentro de iframe, os modos automáticos ficam inativos: não podem flutuar fora
dele e o mecanismo automático do Chrome exige mídia no frame principal.
Reposicionar o iframe inteiro exige integração no site hospedeiro, não fornecida
pelo player. PiP manual continua onde suportado. Sem `IntersectionObserver`,
somente a ativação por viewport fica indisponível.

### Recuperação automática de rede

Falha de reprodução não abre a tela de erro na primeira ocorrência: o player
percorre uma escada de recuperação antes de admitir a falha. Os primeiros
degraus são leves e reusam a sessão: a engine refaz manifesto e segmentos e
continua do mesmo ponto, sem refazer autorização nem configuração — o segundo
deles troca de CDN antes, quando o conteúdo tem mais de uma elegível. O último
degrau de cada rodada refaz a carga inteira, como recomeçar o player, prendendo
a menor qualidade, porque mídia truncada numa variante alta costuma tocar na
menor. O ciclo se repete `ciclos` vezes (padrão 2) e só então a tela de erro
abre, com botão para tentar de novo, que recomeça a escada. Trinta segundos de
reprodução estável renovam o orçamento e devolvem a qualidade livre.

`NETWORK_ERROR` nunca abre a tela de erro e retenta sem limite — subindo os
mesmos degraus — até recuperar ou a sessão ser interrompida. As esperas padrão
são 2, 4, 8, 16 e 30 segundos, mantendo o teto de 30 segundos depois disso.
A regra vale para qualquer HTTP ou tipo de requisição classificado com esse
código, inclusive com `autoRetry: false` ou `maxRetries: 0`.
Erros recuperáveis continuam sob a recuperação interna, sem recarregar a mídia;
eventos de erro e telemetria permanecem intactos durante toda a escada.

```js
const player = new SpallaPlayer("#player", {
  autoRetry: {
    maxRetries: 3,
    baseDelay: 2000,
    backoffFactor: 2,
    maxDelay: 30000,
    ciclos: 2,
  },
});
```

Omitir a opção ou passar `true` usa esses padrões. `autoRetry: false` ou
`maxRetries: 0` desliga o automático somente para os demais códigos de erro.
`baseDelay`, `backoffFactor` e `maxDelay` também ajustam as esperas de
`NETWORK_ERROR`. Os atrasos são em milissegundos;
valores inválidos usam os padrões. O limite é inteiro não negativo, o fator
é pelo menos 1, `ciclos` é inteiro pelo menos 1 e os atrasos são positivos.
Não há parâmetro de URL equivalente.

Entram na escada as falhas de transporte e, entre os fatais,
`MEDIA_ERROR`, `MANIFEST_ERROR`, `STREAMING_ERROR`, `TEXT_ERROR` e `DRM_ERROR`,
inclusive durante autorização e configuração. HTTP 401/403/404, bloqueios de
acesso, conteúdo inválido e erros de publicidade não são repetidos
automaticamente: recarregar não muda a resposta.

VOD conserva a posição e a intenção de reprodução; live retorna à posição
ao vivo. `load()`, `stop()`, `unload()` e `destroy()` cancelam a recuperação
anterior. `retry()` antecipa uma espera, recomeça a escada do primeiro degrau
e não cria cargas concorrentes. O orçamento automático só renova após 30
segundos de reprodução estável, sem pausa, buffering ou anúncio, ou por nova
carga explícita. A CDN escolhida numa recuperação não persiste: a próxima
carga volta à inicial, e uma origem fixada por `?cdn=` não é abandonada pelos
degraus de CDN.

### Fontes de conteúdo

```js
await player.load("019e6f63-…"); // detecta live, VOD ou playlist pelo ID
await player.load({ contentId: "019e…" });
await player.load({ contentId: "019e…", contentKind: "video" }); // ou 'live'
await player.load({ playlistId: "01a0…", startIndex: 3 });
await player.load({ url: "https://…/playlist.m3u8" }); // manifesto direto
```

IDs precisam ser UUIDs completos. Se você informar `contentKind` e ele
divergir do que a Spalla retorna para aquele ID, o carregamento é recusado —
prefira deixar o player autodetectar quando não tiver certeza.

### Várias instâncias na mesma página

```js
SpallaPlayer.getPlayers(); // todas as instâncias vivas
SpallaPlayer.getPlayerById("spalla-player-1");
SpallaPlayer.getPlayerByElement(el);
await SpallaPlayer.destroyAll();
SpallaPlayer.isSupported(); // navegador atende os requisitos mínimos
```

## Métodos e propriedades

### Reprodução

| Método/propriedade  | O que faz                                                         | Exemplo / retorno                         |
| ------------------- | ----------------------------------------------------------------- | ----------------------------------------- |
| `play()`            | Inicia ou retoma a reprodução                                     | `await player.play();` → `Promise<void>`  |
| `pause()`           | Pausa a reprodução                                                | `player.pause();`                         |
| `togglePlay()`      | Alterna entre tocar e pausar                                      | `player.togglePlay();`                    |
| `stop()`            | Para e volta ao início, sem descarregar a mídia                   | `player.stop();`                          |
| `seek(s)`           | Vai para um instante absoluto, em segundos                        | `player.seek(120);` // pula para 2min     |
| `seekBy(delta)`     | Avança ou retrocede a partir da posição atual                     | `player.seekBy(-10);` // volta 10s        |
| `seekToLive()`      | Vai para o ponto ao vivo mais recente (conteúdo live)             | `player.seekToLive();`                    |
| `replay()`          | Reinicia o conteúdo atual do zero                                 | `player.replay();`                        |
| `retry()`           | Tenta recarregar depois de um erro, preservando a posição atual   | `await player.retry();` → `Promise<void>` |
| `reload()`          | Recarrega o conteúdo atual do início                              | `await player.reload();`                  |
| `unload()`          | Descarrega a mídia sem destruir a instância                       | `await player.unload();`                  |
| `destroy()`         | Destrói a instância e libera todos os recursos                    | `await player.destroy();`                 |
| `trickPlay(rate)`   | Reproduz em velocidade diferente de 1x (avanço/retrocesso rápido) | `player.trickPlay(2);` // 2x              |
| `cancelTrickPlay()` | Volta à velocidade normal após `trickPlay()`                      | `player.cancelTrickPlay();`               |
| `setStartTime(s)`   | Define o instante inicial antes de carregar o conteúdo            | `player.setStartTime(30);`                |

Propriedades (leitura, e escrita quando indicado):

| Propriedade          | Tipo                            | Exemplo de valor                           |
| -------------------- | ------------------------------- | ------------------------------------------ |
| `currentTime`        | `number` (leitura/escrita)      | `player.currentTime` → `42.3`              |
| `duration`           | `number`                        | `player.duration` → `184.5`                |
| `paused`             | `boolean`                       | `player.paused` → `false`                  |
| `ended`              | `boolean`                       | `player.ended` → `false`                   |
| `seeking`            | `boolean`                       | `player.seeking` → `false`                 |
| `buffered`           | `TimeRanges`                    | intervalos de mídia já baixados            |
| `seekable`           | `TimeRanges`                    | intervalos para onde dá para saltar        |
| `volume`             | `number` (0–1, leitura/escrita) | `player.volume = 0.5;`                     |
| `muted`              | `boolean` (leitura/escrita)     | `player.muted = true;`                     |
| `playbackRate`       | `number` (leitura/escrita)      | `player.playbackRate = 1.5;`               |
| `poster`             | `string`                        | URL da imagem de capa                      |
| `src`                | `string`                        | URL do manifesto em reprodução             |
| `liveState`          | `string`                        | `'live'`, `'ended'`, etc.                  |
| `destroyed`          | `boolean`                       | `true` depois de `destroy()`               |
| `startTimeRequested` | `number \| undefined`           | valor passado a `setStartTime`/`startTime` |

Para desenhar controles próprios, `player.media` é o elemento de mídia
efetivo (equivalente a um `<video>`) e `player.engine` é o motor de
reprodução interno efetivo — durante uma sessão de Chromecast, os dois
passam a apontar para o dispositivo remoto automaticamente, sem precisar
tratar os dois casos separadamente no seu código.

### Live e DVR

| Método                | O que faz                                                                    | Exemplo / retorno                                   |
| --------------------- | ---------------------------------------------------------------------------- | --------------------------------------------------- |
| `isLive()`            | Diz se o conteúdo atual é uma transmissão ao vivo                            | `player.isLive()` → `true`                          |
| `getSeekRange()`      | Intervalo navegável da linha do tempo, em segundos                           | `player.getSeekRange()` → `{ start: 0, end: 3600 }` |
| `getLiveLatency()`    | Atraso atual em relação ao ponto ao vivo real, em segundos                   | `player.getLiveLatency()` → `4.2`                   |
| `getDvrWindow()`      | Duração da janela de DVR disponível, em segundos                             | `player.getDvrWindow()` → `1800`                    |
| `isAtLiveEdge()`      | Diz se a reprodução está exatamente no ponto ao vivo                         | `player.isAtLiveEdge()` → `false`                   |
| `getTimeUntilStart()` | Segundos até uma live agendada começar (0 se já começou)                     | `player.getTimeUntilStart()` → `120`                |
| `toggleSignal()`      | Alterna entre os sinais disponíveis de uma live com múltiplos ângulos/fontes | `player.toggleSignal();`                            |

### Faixas

| Método                                  | O que faz                                             | Exemplo / retorno                                        |
| --------------------------------------- | ----------------------------------------------------- | -------------------------------------------------------- |
| `getVideoQualities()`                   | Lista as qualidades de vídeo disponíveis              | `player.getVideoQualities()` → `[{ height: 1080, ... }]` |
| `setVideoQuality(altura)`               | Fixa a qualidade por altura, ou libera o ABR com `'auto'`. Na automática, subir de resolução exige 15% de folga de banda e 20s desde a última queda (ver [solução de problemas](09-solucao-de-problemas.md#a-qualidade-automática-oscila-entre-resoluções)). Se a conexão não der conta e o vídeo travar, a qualidade fixa volta para o automático sozinha | `player.setVideoQuality(720);`                          |
| `limitQuality(bool)`                    | Restringe a qualidade automática a um teto            | `player.limitQuality(true);`                             |
| `getAudioTracks()`                      | Lista as faixas de áudio disponíveis                  | `player.getAudioTracks()` → `[{ language: 'pt', ... }]`  |
| `setAudioTrack(idioma, papel)`          | Troca a faixa de áudio ativa                          | `player.setAudioTrack('en');`                            |
| `getTextTracks()`                       | Lista as faixas de legenda/CC disponíveis             | `player.getTextTracks()` → `[{ language: 'pt', ... }]`   |
| `setTextTrack(idioma)`                  | Troca a faixa de legenda ativa                        | `player.setTextTrack('en');`                             |
| `setTextTrackVisibility(bool)`          | Mostra ou esconde a legenda atual                     | `player.setTextTrackVisibility(false);`                  |
| `isTextTrackVisible()`                  | Diz se a legenda está visível no momento              | `player.isTextTrackVisible()` → `true`                   |
| `getTextStyle()`/`setTextStyle(estilo)` | Lê/define a aparência da legenda (fonte, cor, fundo)  | `player.setTextStyle({ fontSize: '120%' });`             |

### Playlist

| Método                  | O que faz                                  | Exemplo / retorno                                |
| ----------------------- | ------------------------------------------ | ------------------------------------------------ |
| `getPlaylist()`         | Lista os itens da playlist atual           | `player.getPlaylist()` → `[{ id, title, ... }]`  |
| `getCurrentItem()`      | Item da playlist tocando no momento        | `player.getCurrentItem()` → `{ id, title, ... }` |
| `getCurrentItemIndex()` | Posição (índice) do item atual na playlist | `player.getCurrentItemIndex()` → `2`             |
| `playItem(i)`           | Pula para um item específico da playlist   | `player.playItem(0);`                            |
| `next()`                | Avança para o próximo item                 | `await player.next();`                           |
| `previous()`            | Volta para o item anterior                 | `await player.previous();`                       |

### Interface

| Método                                                  | O que faz                                              | Exemplo / retorno                         |
| ------------------------------------------------------- | ------------------------------------------------------ | ----------------------------------------- |
| `showControls()` / `hideControls()`                     | Mostra ou esconde a barra de controles manualmente     | `player.hideControls();`                  |
| `setControlsVisible(bool)`                              | Define a visibilidade da barra diretamente             | `player.setControlsVisible(false);`       |
| `setControls(nomes)`                                    | Troca a lista de controles da barra (ver abaixo)       | `player.setControls([]);`                 |
| `addControlButton(spec)`                                | Adiciona um botão próprio à barra                      | ver exemplo abaixo                        |
| `removeControlButton(nome)`                             | Remove um botão adicionado com `addControlButton`      | `player.removeControlButton('ajuda');`    |
| `setSkin(slug)`                                         | Troca de skin com o vídeo já tocando                   | `player.setSkin('tv');`                   |
| `skin`                                                  | Slug da skin ativa (leitura)                           | `player.skin` → `'videojs'`               |
| `enterFullscreen()`/`exitFullscreen()`/`isFullscreen()` | Controla e consulta o modo tela cheia                  | `player.isFullscreen()` → `false`         |
| `enterPiP()`/`exitPiP()`/`isPiP()`                      | Controla e consulta o modo picture-in-picture          | `player.isPiP()` → `false`                |
| `setTheme({ accent })`                                  | Sobrescreve a cor de destaque da skin ativa em runtime | `player.setTheme({ accent: '#ff0055' });` |
| `toast(mensagem, opcoes)`                               | Mostra um aviso temporário sobre o vídeo               | `player.toast('Salvo!');`                 |

Adicionar um botão próprio à barra:

```js
player.addControlButton({
  name: "ajuda",
  label: "Ajuda",
  icon: "M11 18h2v-2h-2v2zm1-16A10…", // atributo `d` de um path SVG, viewBox 24x24
  onClick: () => player.toast("olá"),
});
player.removeControlButton("ajuda");
```

`setControls(nomes)` troca a lista inteira de controles da barra. A lista diz
**quem** aparece; a fileira é uma só — a do player, com o transporte e o tempo
à esquerda e os ajustes depois do espaço elástico — e não muda com a skin nem
com o dispositivo, igual ao formato antigo.

```js
player.setControls(["play_pause", "time_and_duration", "spacer", "fullscreen"]);
player.setControls([]); // volta ao padrão da skin/dispositivo
player.setControls(false); // mantém a barra oculta
```

Botões de plugin entram entre qualidade e velocidade. A lista que vem da
tradução do formato antigo (os nomes `play`, `time`, `settings`…) ainda acende
o PiP e os botões dos plugins ativos, que aquele formato não conhecia e que
seguiram os próprios interruptores — `pip: false` e `enableLikes: false`
continuam valendo. Recursos indisponíveis, PiP desligado, controles visuais em
modo áudio e saltos sem DVR continuam filtrados.

Em lives, com ou sem DVR, a seleção de velocidade fica oculta por padrão em
todas as skins. Para habilitá-la, inclua `playback_rate` na lista explícita de
`controls` do construtor ou de `setControls`. `playbackSpeeds` escolhe apenas
os valores do menu, não habilita o botão em lives. A configuração
`sp_player_seek` controla os saltos de dez segundos, não a velocidade.
VOD mantém o comportamento anterior.

#### Lista de controles suportados

Nomes aceitos em `controls` (opção do construtor) e em `setControls(nomes)`:

| Nome                                               | O que é                                    |
| -------------------------------------------------- | ------------------------------------------ |
| `play_pause` · `play_pause_buffering`              | Tocar e pausar; a segunda mostra o spinner |
| `rewind_10` · `forward_10`                         | Saltam dez segundos na linha do tempo      |
| `rewind` · `fast_forward`                          | Aceleram a reprodução, sem saltar          |
| `skip_previous` · `skip_next`                      | Item anterior e próximo da playlist        |
| `skip_previous_always` · `skip_next_always`        | Os mesmos, sempre visíveis                 |
| `time_and_duration`                                | Tempo decorrido e duração                  |
| `spacer`                                           | Espaço elástico, empurra o resto à direita |
| `mute` · `volume` · `mute_volume`                  | Áudio; `mute_volume` junta os dois         |
| `captions` · `captions-position` · `captions-size` | Legenda, posição e tamanho                 |
| `language` · `video_type`                          | Faixa de áudio e tipo de vídeo             |
| `quality` · `playback_rate`                        | Qualidade e velocidade                     |
| `chapter` · `queue`                                | Capítulos e fila                           |
| `loop` · `picture_in_picture`                      | Repetição e janela flutuante               |
| `cast` · `remote`                                  | Chromecast e Remote Playback (AirPlay)     |
| `fullscreen` · `overflow_menu` · `content_title`   | Tela cheia, menu "mais" e título           |

Mais os botões dos plugins ativos, quando existirem: `ai`, `audio_description`,
`comments`, `download`, `libras`, `like`, `playlist`, `statistics`, `voice`. Um nome
desconhecido é ignorado, com aviso no console — não interrompe a montagem da
barra.

Um botão de plugin próprio (`addControlButton`) entra onde a skin ativa citar
o token `plugins` dentro da lista de controles (ver
[skins personalizadas](04-skins-personalizadas.md)).

### Publicidade e cast

| Método                     | O que faz                                                       | Exemplo / retorno                            |
| -------------------------- | --------------------------------------------------------------- | -------------------------------------------- |
| `isAdPlaying()`            | Diz se um anúncio está tocando no momento                       | `player.isAdPlaying()` → `false`             |
| `skipAd()`                 | Pula o anúncio atual, se ele permitir pular                     | `player.skipAd();`                           |
| `requestAds(vastUrl)`      | Solicita a reprodução de um anúncio a partir de uma tag VAST    | `player.requestAds('https://.../vast.xml');` |
| `getAdManager()`           | Acesso ao gerenciador de anúncios interno, para casos avançados | `player.getAdManager()`                      |
| `isCastAvailable()`        | Diz se há um receptor de Chromecast na rede                     | `player.isCastAvailable()` → `true`          |
| `startCast()`/`stopCast()` | Inicia ou encerra uma sessão de Chromecast                      | `await player.startCast();`                  |
| `isCasting()`              | Diz se uma sessão de Chromecast está ativa                      | `player.isCasting()` → `false`               |
| `startAirPlay()`           | Abre o seletor nativo de AirPlay (Safari/WebKit)                | `player.startAirPlay();`                     |

#### Pre-roll de vídeo próprio

A configuração do backend pode incluir uma abertura em `sp_pre_roll`:

```json
{
  "sp_pre_roll": {
    "enabled": true,
    "source": "https://midia.exemplo.com/abertura.mp4",
    "destinationUrl": "https://site.exemplo.com/oferta",
    "skippable": true,
    "skipAfterSeconds": 5
  }
}
```

`source` aceita URL HTTP(S), com CORS quando exigido pelo formato, ou ID de
VOD Spalla (UUID ou ID Samba). IDs de live/playlist e vídeos em processamento
são recusados como peça. Sua autorização é isolada da sessão do conteúdo
principal, e anúncios configurados na própria peça não rodam.

- `enabled` precisa estar ligado; ausente ou desligado preserva o comportamento.
- Sem `skippable: true`, não há skip. Com ele, a espera padrão é **5 segundos**;
  `skipAfterSeconds: 0` libera imediatamente. Valores negativos, fracionários
  ou inválidos geram aviso e usam 5.
- `destinationUrl` é opcional e precisa ser HTTP(S). Clicar no vídeo abre
  nova aba sem pausar a peça; destino inválido é ignorado com aviso.
- A ordem é abertura própria → IMA/VMAP/VAST → conteúdo. Intervalos DAI
  costurados continuam valendo. Em playlist, só o primeiro item reproduzido
  recebe a abertura.
- `autoplay: false` espera gesto normalmente. `ads: false`, modo áudio, Cast e
  contextos sem suporte a vídeo de anúncio separado não exibem a peça. A
  proteção de fullscreen do iPhone vale como nos demais anúncios de cliente.
- Falhas da peça deixam seguir conteúdo e anúncios existentes, com diagnóstico
  no log e `aderror` se a falha ocorrer na reprodução. `adstarted`, `adended`,
  `isAdPlaying()` e `skipAd()` mantêm o contrato dos demais anúncios; pular
  respeita a permissão e o tempo configurados.

### Offline

| Método                | O que faz                                               | Exemplo / retorno                     |
| --------------------- | ------------------------------------------------------- | ------------------------------------- |
| `download()`          | Baixa o VOD carregado; resolve com o download concluído | `await player.download();`            |
| `getDownload(id?)`    | Estado do download do conteúdo carregado (ou de `id`)   | `await player.getDownload()` → `null` |
| `removeDownload(id?)` | Apaga a cópia, ou cancela o download em curso           | `await player.removeDownload();`      |
| `abortDownload(id?)`  | Cancela o download em curso sem apagar cópia concluída  | `player.abortDownload();`             |

Estáticos, para uma tela de downloads sem player na página:
`SpallaPlayer.offline.isSupported()` · `download(id, opções)` · `list()` ·
`get(id)` · `remove(id)` · `abort(id)` · `on(evento, fn)`. Ver
[Assistir offline](#assistir-offline).

### Diagnóstico

| Método                | O que faz                                                    | Exemplo / retorno                                  |
| --------------------- | ------------------------------------------------------------ | -------------------------------------------------- |
| `getStats()`          | Estatísticas de reprodução (bitrate, quedas de quadro, etc.) | `player.getStats()` → `{ bitrate: 2500000, ... }`  |
| `getConfig()`         | Configuração efetiva do conteúdo atual                       | `player.getConfig()` → `{ isVod: true, ... }`      |
| `updateConfig(patch)` | Aplica um ajuste pontual à configuração em runtime           | `player.updateConfig({ showInfo: true });`         |
| `getSessionId()`      | Identificador único da sessão de reprodução atual            | `player.getSessionId()` → `'a1b2c3...'`            |
| `getViewId()`         | Identificador único desta exibição de conteúdo               | `player.getViewId()` → `'x9y8z7...'`               |
| `getChapters()`       | Lista os capítulos do conteúdo, se houver                    | `player.getChapters()` → `[{ title, start }, ...]` |
| `seekToChapter(i)`    | Pula para o início de um capítulo                            | `player.seekToChapter(2);`                         |
| `getPlugin(nome)`     | Acessa a instância de um plugin já montado                   | `player.getPlugin('comments')`                     |
| `use(ClassePlugin)`   | Registra e monta um plugin diretamente nesta instância       | `player.use(MeuPlugin);`                           |

Estáticos:

| Método                                       | O que faz                                        | Exemplo / retorno                               |
| -------------------------------------------- | ------------------------------------------------ | ----------------------------------------------- |
| `SpallaPlayer.getPlayers()`                  | Lista todas as instâncias vivas na página        | `SpallaPlayer.getPlayers()` → `[player1, ...]`  |
| `SpallaPlayer.getPlayerById(id)`             | Busca uma instância pelo seu ID                  | `SpallaPlayer.getPlayerById('spalla-player-1')` |
| `SpallaPlayer.destroyAll()`                  | Destrói todas as instâncias da página            | `await SpallaPlayer.destroyAll();`              |
| `SpallaPlayer.registerPlugin(nome, fabrica)` | Registra um plugin próprio globalmente           | ver [plugins](05-plugins.md)                    |
| `SpallaPlayer.isSupported()`                 | Diz se o navegador atende aos requisitos mínimos | `SpallaPlayer.isSupported()` → `true`           |
| `SpallaPlayer.version`                       | Versão do player em uso                          | `SpallaPlayer.version` → `'1.0.0'`              |

## Eventos

```js
const cancelar = player.on("playing", () => {});
cancelar(); // cancela a inscrição

player.on("*", (event, metadata) => {
  // event.event e metadata.type trazem o nome do evento
});
```

- **Ciclo de vida**: `ready` `loading` `loaded` `unloaded` `destroyed` `error` `retry`
- **Reprodução**: `play` `playing` `pause` `ended` `timeupdate` `durationchange`
  `seeking` `seeked` `waiting` `ratechange` `volumechange`
- **Faixas**: `trackschanged` `variantchanged` `textchanged` `audiochanged`
- **Transmissão**: `livestatechange` `countdowntick`
- **Playlist**: `playlistloaded` `itemchange` `playlistended` `chapterchange`
- **Rede**: `segment` `networkfailure` `sessionauthorized` `configloaded`
- **Interface**: `fullscreenchange` `controlsshown` `controlshidden`
- **Publicidade e cast**: `adstarted` `adended` `aderror` `daifallback` `caststatechange`
- **Offline**: `offlineprogress` `offlinecomplete` `offlineerror` `offlineremoved`

Todo evento leva `offline`, verdadeiro quando a reprodução vem da cópia
baixada; o `offlineerror` leva `errorCode` e `errorMessage`.

O `aderror` traz `code` e `message` do erro de anúncio. O `daifallback` avisa
que o intervalo comercial costurado ao vídeo não veio, ou veio e não carregou,
e a reprodução seguiu pelo conteúdo normal, com o motivo em `reason`
(`sdk_ausente`, `stream_error` ou `erro_ao_iniciar`). O `error` só é emitido quando a reprodução para: falha que o
player recupera sozinho não chega a quem escuta.

Na próxima versão, erros `UNKNOWN` não emitem `error`, não abrem a tela de
erro nem acionam recuperação automática. O diagnóstico sanitizado segue
somente na telemetria como `erro_unknown`, sem `error` ou `initerror`,
inclusive antes do primeiro quadro. Isso não corrige a falha interna nem
garante continuidade da reprodução; se ocorrer durante `load()`, a Promise
continua rejeitando.

## Assistir offline

Um VOD liberado pela Spalla pode ser baixado e tocado sem rede. A liberação é
por conteúdo, na configuração do backend: `sp_player_offline_cache` permite o
download e `sp_player_offline_ttl` define, em segundos, por quanto tempo a
cópia vale — sete dias quando ausente. Lives não são baixadas; playlists, só
item a item.

O download acontece online, com a mesma autorização de uma reprodução comum. A
cópia guarda o vídeo na maior qualidade, todos os áudios (no áudio
multiplexado, só o do idioma preferido), todas as legendas, miniaturas,
capítulos e as imagens de capa. Conteúdo com AES-128 é guardado já decifrado.

```js
// Com o conteúdo carregado
await player.download(); // resolve com o download concluído
await player.getDownload(); // ou getDownload(id); null sem cópia
await player.removeDownload(); // apaga, ou cancela se ainda baixa
player.abortDownload(); // cancela sem apagar cópia concluída

// Sem player na página, para uma tela de downloads
SpallaPlayer.offline.isSupported();
await SpallaPlayer.offline.download("SEU_ID_AQUI", {
  apiKey,
  referrer,
  aid,
  language,
});
await SpallaPlayer.offline.list();
await SpallaPlayer.offline.get("SEU_ID_AQUI");
await SpallaPlayer.offline.remove("SEU_ID_AQUI");
SpallaPlayer.offline.abort("SEU_ID_AQUI");
const cancelar = SpallaPlayer.offline.on(
  "progress",
  ({ contentId, progress }) => {},
);
```

`SpallaPlayer.offline.download()` aceita as mesmas `apiKey`, `referrer` e
`aid` do construtor; `language` escolhe o áudio multiplexado e, ausente, segue
o idioma do navegador. `on()` aceita `progress`, `complete`, `error` e
`removed`.

Cada download é descrito por `{ contentId, title, status, progress, size,
duration, downloadedAt, expiresAt, thumbnail }`, com `status` em `queued`,
`downloading` ou `downloaded` e as datas em epoch de milissegundos. Os
downloads correm um de cada vez, na ordem em que foram pedidos; um download
interrompido recomeça do zero. O mesmo conteúdo sendo baixado em outra aba
recusa o segundo pedido.

O player avisa por `offlineprogress` (`progress` entre 0 e 1),
`offlinecomplete` (`size`, `expiresAt`), `offlineerror` (`code`, `message`) e
`offlineremoved` (`reason`: `user`, `expired` ou `aborted`, este último para o
download cancelado). Os eventos de uma instância cobrem o conteúdo carregado e
os downloads que ela pediu; `SpallaPlayer.offline.on()` cobre todos.

| Código                | Quando                                                                           |
| --------------------- | -------------------------------------------------------------------------------- |
| `OFFLINE_UNSUPPORTED` | Navegador sem armazenamento local, ou iPhone até o iOS 17.0                      |
| `OFFLINE_NOT_ALLOWED` | Conteúdo não liberado, em processamento, live, playlist ou baixando em outra aba |
| `OFFLINE_QUOTA`       | Sem espaço no aparelho para a cópia                                              |
| `OFFLINE_ABORTED`     | O `download()` foi cancelado; não emite `offlineerror`                           |

Com o conteúdo liberado, o botão `download` aparece na barra e faz o mesmo
ciclo: baixar, cancelar, remover com confirmação.

**A cópia vence a rede.** Um `load()` de conteúdo baixado toca do
armazenamento local mesmo com o aparelho online, sem anúncios, P2P, troca de
CDN nem Chromecast. `getStats().cdn` reporta `Offline`, e os recursos que
dependem de serviço remoto (comentários, formulário de leads, e-commerce,
Libras, logo, busca na transcrição, comandos de voz) não aparecem. Se a cópia
falhar, a reprodução segue pela rede; sem rede nem cópia, vale a
[recuperação automática](#recuperação-automática-de-rede) de sempre.
`removeDownload()` na cópia que está tocando volta pela rede no mesmo ponto.

A validade conta pelo maior relógio já visto pelo navegador: adiantar ou
atrasar o relógio do aparelho não estende a cópia, e um relógio que volta mais
de um dia a invalida. Uma cópia vencida é apagada na próxima consulta. A
telemetria gerada sem rede fica guardada no navegador (até 500 lotes, 10 MB e
sete dias) e é enviada quando a conexão volta.

Os dados ficam no armazenamento do navegador, que pode apagá-los sob pressão
de espaço ou, no Safari, depois de dias sem visita ao site; o player pede
armazenamento persistente, mas a decisão é do navegador. Dentro de iframe de
outra origem o armazenamento é separado por site: a cópia baixada num site não
aparece em outro.

### Abrir a página sem rede

O player toca a cópia, mas não abre sozinho a página que o contém: sem rede, o
site do integrador precisa abrir offline — em geral com um service worker
próprio que guarde a página, o `spalla-player.min.js` e, ao lado dele,
`wasm_exec.js` e `spalla-player.transmuxer-worker.js`, que alguns ambientes
pedem em runtime. A página de embed hospedada pela Spalla já traz o próprio
service worker; quem a usa num iframe só precisa que a página hospedeira
também abra offline.

## Chromecast

O envio replica o estado do player para o dispositivo — a API pública
inteira segue a sessão. Com cast ativo, `player.currentTime` é o tempo na TV,
`player.volume = 0.5` mexe no volume da TV e `player.on('timeupdate')` dispara
com os eventos que vêm de lá. Controles próprios funcionam iguais nos dois
modos:

```js
player.on("timeupdate", () => (barra.value = player.currentTime));
botaoPlay.onclick = () => player.togglePlay(); // local ou na TV, tanto faz
```

Quem precisa do elemento real — para PiP, AirPlay ou desenhar num canvas —
usa `player.video`, que é sempre o `<video>` local, mesmo durante o cast.

Um evento não atravessa para o Cast: `durationchange`. A duração continua
correta em `player.duration`, só a notificação de mudança não chega.

App ID padrão do receptor Spalla: `3C6B9439`. Para usar outro:

```js
new SpallaPlayer("#player", { cast: { receiverAppId: "XXXXXXXX" } });
```
