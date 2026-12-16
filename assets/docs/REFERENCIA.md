# Lumina v1.2.0: referência completa

Bot de WhatsApp com comandos para grupos: moderação, brincadeiras, jogos, figurinhas, downloads, VIP e muito mais.

## Rodar

O bot é iniciado pelo painel da Raikken. Preencha `config/config.json` (`dono.numero` é obrigatório: sem dono o bot não responde ninguém; `dono.lid` é opcional, e se ficar vazio o bot descobre sozinho pelo número). O pareamento é por código por padrão: o console pede o número do WhatsApp (com DDI) na primeira conexão, ou você já deixa o número em `numeroBot` (só dígitos). Para QR code, use `"pareamento": "qr"` no config ou `LUMINA_PAREAMENTO=qr`.

Variável `LUMINA_DATA` aponta onde ficam `config/`, `data/` e `.auth/` (volume no Docker). Sem ela, usa a pasta do projeto. Os dados dos grupos ficam em `data/db/`.

## Dependências do sistema

- `ffmpeg` e `ffprobe` (com libwebp, libopus e libmp3lame): figurinhas, efeitos de áudio e vídeo, `tomp3`.
- ImageMagick (`magick` ou `convert`, com suporte a WebP): somente `togif`.
- `fpcalc` (pacote `libchromaprint-tools`) e o binário `bin/sonik`: somente o anti-gemidão.

## Configuração

`config/config.json`: `prefix` (texto ou lista), `dono` (`numero` e/ou `lid`), `numeroBot`, `pareamento` (`codigo` ou `qr`), `brincadeiras` (padrão dos grupos), `antifakeDDI` (DDIs permitidos, padrão `["55"]`), `maxAdvertencias` (padrão 3), `atividadeMinDias` (padrão 7), `timezone` (padrão `America/Sao_Paulo`), `tipo_reply` (estilo das respostas, de 1 a 7), `fonte` (`estilizada` por padrão; `normal` desliga a fonte) e `logLevel`.

Mídia: `figurinha` (`pack` e `author`, aceitam `{bot}`, `{usuario}` e `{grupo}`), `stickerSegundos` (10), `midiaMaxMB` (20), `midiaMaxSegundos` (60, vídeos), `audioMaxSegundos` (300) e `ffmpegConcorrencia` (2 processamentos ao mesmo tempo).

## Comportamentos a saber

- Comandos bloqueados com `!bloquear` valem só para membros; admins e dono continuam usando.
- O antifake só age quando o evento traz o número de telefone; participantes que chegam apenas com `@lid` são ignorados.
- Mutados, advertências, palavras proibidas e boas-vindas ficam salvos por grupo.
- Se você errar um comando, o bot sugere o mais parecido com um botão para tentar de novo.
- Respondendo a um grupo, `!rr` (reiniciar) avisa nesse mesmo grupo quando o bot religa.

## Menus

- `ping`: tempo de resposta, uptime, memória e velocidade, num cartão no estilo da casa, com imagem e botões de atalho (menu, menugeral, menubrinks e seus links).
- `menu`: menu com botões (ou em texto, se os botões não estiverem disponíveis).
- **Mídia do menu:** coloque `menu.jpg` (ou `.png`/`.webp`) e/ou `menu.mp4` em `config/`. Só imagem: o menu sai como foto com legenda. Só vídeo: sai como GIF. Os dois: sai como **live photo** (use MP4 em H.264). A extensão pode vir em maiúsculas, e um `menu.gif` também vale como vídeo. O menu inteiro vai na legenda da mídia, numa mensagem só (se o WhatsApp recusar uma legenda tão longa, ele manda a mídia e o texto separados). Vale para todos os menus, inclusive `menugeral`, `menubrinks`, `menuadm` e `menudono`. Nos menus com botões, o GIF e a live photo são enviados logo antes do menu.
- `vdmenu` (dono): responda a um vídeo ou GIF para definir o vídeo do menu (até 6 s, sem som, salvo em `config/menu.mp4`). Com a imagem do `fotomenu`, o menu sai como live photo. `vdmenu remover` apaga.
- Menus só de texto: `menugeral`, `menubrinks`, `menuadm` (admins) e `menudono` (dono).
- **Personalização:** edite `config/menus.json`, criado no primeiro início. É só texto: topo, margem, linhas e rodapé do painel, o topo, o item e a base de cada seção e o visual da lista do `menu` com botões (`lista`: `cabecalho`, `botao`, `titulo`, `linhaTitulo` e `linhaDescricao`, com `{secao}`, `{comando}`, `{prefixo}`, `{descricao}` e `{bot}`). Marcadores aceitos no painel: `{cargo}`, `{prefixo}`, `{versao}`, `{dono}`, `{data}`, `{hora}` e `{bot}`; nas seções: `{categoria}`, `{comando}`, `{descricao}`, `{prefixo}` e `{bot}`. Valores inválidos são ignorados com um aviso no log e o padrão volta a valer. As mudanças valem na hora.
- **Links do menu:** a seção SOCIAL vem só de `menuLinks` no `config.json` (`[{ "texto": "...", "url": "https://..." }]`); sem links, ela não aparece.

## Tema do grupo (admins)

`tema` (aliases `temagrupo`, `theme`, `thema`, `settema` e `wallpaper`) muda o tema e o papel de parede do chat do grupo para todos os participantes. Só admins e o dono usam. Se o grupo restringe quem edita as informações, o bot precisa ser admin.

- `tema` sozinho (ou `tema ajuda`) responde com um painel de botões no estilo do `menu`: **Papel de parede cor Hex** (lista de cores, cada uma aplica `tema #RRGGBB`), **Balão de texto preset** (lista com as cores, as versões `@Tonal` e as `@Minimal`, cada uma aplica `tema bubble <preset>`) e **Limpar** (aplica `tema limpar`). Quem toca num botão precisa ser admin, como no comando digitado. Com os botões desligados no grupo (`botoes 0`) ou indisponíveis, o bot responde com o mesmo texto de uso, sem botões.
- `tema #FF2400` ou `tema azul`: cor sólida (também `rosa`, `verde`, `amarelo`, `preto` e `branco`).
- Atalhos que aplicam presets: `tema laranja` (`Sunset-Orange@Minimal`), `tema roxo` (`Tyrian-Purple`) e `tema vermelho` (`Red@Tonal`).
- `tema preset pink` e `tema bubble royal-blue`: presets do WhatsApp; juntos, `tema preset pink bubble emerald`. `tema lista` mostra os 55 presets, no formato do uso do comando.
- Cores: `Royal-Blue`, `Pearl-Indigo`, `Dark-Cerulean`, `Tyrian-Purple`, `Dune-Mono`, `Sunset-Orange`, `Charcoal-Green`, `Merino-Teal`, `Persian-Plum`, `Brown`, `Cream`, `Emerald`, `Lemon`, `Lime`, `Pink`, `Red`, `Sunrise-Orange` e `Warm-Yellow`. Todas aceitam também `@Tonal`, como `Royal-Blue@Tonal`.
- Minimal: `WhatsApp-Green@Minimal`, `Default@Minimal` e `Default-Blue@Minimal` (e também `Sunset-Orange@Minimal`). Maiúsculas, `@`, espaços e hífens não importam: `red tonal` e `Red@Tonal` são o mesmo preset.
- Foto como papel de parede: envie ou responda a uma foto, GIF ou vídeo com `tema` (JPEG, PNG, WebP, GIF ou vídeo, até 10 MiB e 20 megapixels; vale o primeiro quadro). Também aceita um link público: `tema https://site.com/foto.jpg`. `--dim=0.5` escurece a foto. Precisa do `ffmpeg`.
- `tema limpar`: remove o tema.

## Fonte estilizada

Todo texto que o bot envia (respostas, legendas, menus, botões e avisos) sai na fonte estilizada, tipo `ᥲ ᑲ ᥴ ძ ᥱ`. Ficam intactos os links, as menções, os comandos (como `!menu`), os caminhos e os trechos entre três crases, para continuarem copiáveis e clicáveis. Para voltar ao texto normal, use `"fonte": "normal"` no `config.json`.

## Respostas do bot (dono)

- `listreply`: mostra os 7 estilos de resposta disponíveis; `setreply <número>` troca na hora e salva em `tipo_reply`.
- `stickeraudio` (aliases `audiosticker`, `figurinhasom`, `saudio` e `sd`): figurinha de até 20 segundos com som. Use respondendo a um vídeo com áudio, ou envie uma imagem/vídeo com a legenda `saudio` respondendo a um áudio. Precisa do `ffmpeg`.
- `rfig [quantidade]`, `setrfig` e `delrfig`: `setrfig` (respondendo a uma figurinha) guarda a figurinha de reação, `rfig` reage à mensagem marcada com ela e `delrfig` remove.

## Avisos e reações no grupo (admins)

- `x9`: lista com botões para ligar ou desligar cada aviso (nome do grupo, link, promoção, rebaixamento, mensagem fixada e pedidos de entrada: criado, cancelado, recusado e aprovado). `x9 1` liga tudo e `x9 0` desliga tudo.
- Se o grupo estiver com `bangp` ativo, o bot ignora os eventos dele (avisos, reações e anti-invisível); libere com `unbangp`.
- `reagirmsg 1/0`: o bot reage aos avisos do sistema do grupo (entrada, saída, nome, admins...). `setemojireacao <emoji>` escolhe o emoji.
- `antiinvisivel 1/0`: bane quem manda mensagens invisíveis (travas) no grupo: apaga a mensagem, remove a pessoa, coloca na lista de autoban e avisa. O bot precisa ser admin. Como mensagens normais às vezes chegam vazias por um instante, ele espera cerca de 8 s pelo reenvio antes de agir (`antiInvisivelEsperaMs` no config ajusta).
- `modobn 1/0`: liga ou desliga as brincadeiras, ranks e comandos sociais do grupo.

## Atividade

O bot registra, por grupo e por pessoa, mensagens, comandos e figurinhas em `data/db/atividade/` (gravação agrupada a cada 5 s e ao desligar). Mensagens apagadas por mute, antis ou filtro de palavras não contam, e o comando digitado conta como comando.

- `minhaatividade` e `rankativos`: membros.
- `atividade` (resumo ou `@pessoa`), `checkativo`, `inativos`, `rankinativos`, `zeraratividade confirmar`: admins.
- `banghost`: só o dono. Mostra uma prévia; `banghost <n> confirmar` remove até 50 por execução, com pausa entre remoções (`banghostDelayMs`).
- `inativos 5` lista quem tem até 5 atividades (mensagens + comandos + figurinhas); `inativos 15d` lista quem está há 15 dias sem atividade. Admins, dono e bot nunca entram.
- Com menos de `atividadeMinDias` de contagem, `inativos` avisa e `banghost` se recusa, porque todos pareceriam inativos.

## Figurinhas e áudio

- `s` (`st`, `stk`, `sticker`): figurinha de imagem ou vídeo/gif de até 10 s; `scrop` recorta e `scircle` deixa redonda. Reduz a qualidade em passos até caber em 100 KB (estática) ou 500 KB (animada).
- `toimg`, `togif`, `roubar Pacote | Autor`, `stickerinfo`.
- Áudio (nota de voz em Opus): `bass`, `bass2`, `estourar`, `grave`, `grave2`, `esquilo`, `vozmenino`, `fast`, `audiolento`. Também `tomp3` e, para vídeo, `videocontrario`, `videolento`, `videorapido`.
- `rggemidao` e `antigemidao`: veja a seção Anti-gemidão abaixo.

## Level e economia

**Level (XP):** `leveling 1/0` liga por grupo. O bot dá 1 XP por mensagem (comandos e mídia contam; vazios e reações, não), com intervalo mínimo `xpCooldownMs` (2000 ms) para evitar flood. As 48 patentes (Bronze I até Veterano) definem o nível, e o nível é o número da patente. O XP é global (vale em todos os grupos do bot) e fica em 100 fragmentos em `data/db/xp/`. O bot avisa no grupo quando alguém sobe de patente.

- `patente` (`level`, `nivel`) e `rank` (`ranklevel`, `rankpatente`): membros.
- Dono: `addxp`, `tirarxp`, `addlevel`, `tirarlevel` (sobe ou desce patentes inteiras), `blocklevel`, `unblocklevel`, `blocklevel-list`, `rmlevel`.
- O ranking de brincadeiras passou a se chamar `rankbrincadeiras`, porque `rank` é o do level.

**Economia:** `modocoins 1/0` liga por grupo, e a carteira é por grupo (`data/db/economia/`). As chances diárias reiniciam sozinhas na virada do dia no fuso `timezone`.

- `coins` (`saldo`, `carteira`, `estatisticas`), `minerar` (6 por dia), `cassino` (5 por dia, mínimo de 30), `dadoapostado 4/100`.
- Dono: `sorteiocoins <valor>`.
- Config: `moeda`, `minerarMax`, `minerarChance`, `cassinoMax`, `cassinoMin`, `cassinoPremio`, `cassinoPerda`, `dadoMax`, `dadoMultiplicador`.
- Saldo e aposta são verificados e debitados no mesmo passo, então apostas simultâneas não passam do saldo.

## Jogos

Jogo e duelo guardam o estado em `data/db/jogos/`, e o bot cuida dos horários sozinho.

- `jogodavelha @pessoa` (`velha`): o desafiado responde `s` ou `n` (5 minutos), e as jogadas são números de 1 a 9 enviados como mensagem comum. Partidas paradas por 5 minutos são canceladas, e `resetarvelha` (admins) cancela na hora.
- `anagrama`, `gartic` e `whatmusic` (admins, `1` inicia e `0` encerra; exigem `modocoins`): o primeiro a acertar ganha `jogoPremio` moedas (padrão 5) e a próxima rodada começa sozinha. Acento, maiúsculas e pontuação não importam. Ficou de fora o trecho de letra de música do `whatmusic`: a pergunta usa só artista e dica. As imagens do `gartic` vêm de links antigos; se não carregarem, a pergunta sai em texto.
- `duelo @p1 @p2 [HH:MM [DD/MM]]` (admins): abre uma votação entre dois membros agora ou no horário (fuso `timezone`, até 30 dias). Membros votam com `votar 1|2` ou, no privado do bot, `voto_secreto <id> 1|2`; duelistas não votam e cada pessoa vota uma vez. Termina após 10 minutos e anuncia o resultado. `listarduelo` mostra o estado e `cancelarduelo` cancela.
- `setmsg CHAVE texto` (ou `padrao`), `settempo DURACAO minutos` e `configinfo` personalizam as mensagens e a duração do duelo.

## Utilidades de grupo e brincadeiras

**Moderação (admins):** `antiddd` (`add_ddd`, `delete_ddd`, `antiddd-list`), `addautoban`/`delautoban`/`listban` (lista de quem é removido ao entrar), `listaddi`, `listafake`, `banfake` (prévia, depois `banfake confirmar`), `limitecaracteres <n|0>`, `x9`, `anotar`/`rmnota` e `sorteionumero`. Os antis ganharam `antinotas` e `anticatalogo`.

**Entrada no grupo:** O bot aplica, nesta ordem, autoban, antiddd e antifake, remove uma pessoa uma única vez e avisa cada regra com a sua mensagem. Isso só funciona quando o evento traz o número de telefone; quem chega só como `@lid` passa.

**Dono:** `bangp`/`unbangp` (o bot ignora o grupo; vem ativo por padrão em grupos novos, use `unbangp` para liberar) e `iddogrupo`.

**Membros:** `calculadora` (parser próprio, sem `eval`), `anotacao`/`anotacoes`, `meuid`, `tagme`, `admins`.

**Brincadeiras, social e família (exigem `modobn`):** `afogar`, `abraco`, `carinho`, `morder`, `feio`, `vesgo`, `xingar`, `elogiar`, `devpiada` e outras (veja `menubrinks`), `beijo`, `tapa`, `chute`, `chance`, `quando`, `mencionar`, `dogolpe`, `shipo`, os rankings (agora com `bebado`) e as frases `conselhos`, `conselhobiblico`, `cantadas` e `fatos`. As listas ficam em `src/data/`.

**GIFs opcionais:** em `config.json`, `"gifs": { "beijo": ["https://..."], "tapa": [], "chute": [] }`. Só aceita https, até 8 MB e 10 s; GIF é convertido para MP4. Se a lista estiver vazia ou o download falhar, o bot responde só com texto.

## Comandos sem prefixo (por grupo)

Cada grupo tem a sua própria lista de atalhos que executam um comando sem precisar digitar o prefixo. A lista fica salva no cadastro do grupo (`data/db/`).

- `addcmdsprefix B/ban` (admins; aliases `addcmdsemprefixo`): cria o atalho `B` para o comando `ban`. Depois, uma mensagem que comece com `B` executa o `ban` com o restante do texto, por exemplo `B @alvo`, ou `B` respondendo a uma mensagem. O destino pode ser o nome ou um alias do comando, com ou sem prefixo (`B/!ban` também vale). Se o atalho já existir, é atualizado.
- `rmcmdsprefix b` (admins; aliases `delcmdsprefix` e `rmcmdsemprefixo`): remove o atalho e avisa qual comando ele executava.
- `listcmdsprefix` (todos; aliases `cmdsprefix` e `listcmdsemprefixo`): lista os atalhos do grupo. Também funciona digitado sem prefixo, em qualquer grupo.
- O atalho é a primeira palavra da mensagem, sem diferenciar maiúsculas de minúsculas. Ele só passa pelas mesmas regras do comando normal: permissão de admin, bloqueios, limite de comandos e modos do grupo continuam valendo, então um membro que digitar `B @alvo` recebe o mesmo aviso que receberia com `!ban`.
- Nome do atalho: de 1 a 20 letras, números, `_` ou `-`. Os nomes `ss`, `aceitaall`, `rejctall` e `listcmdsprefix` são reservados.
- O comando de destino precisa existir, e comandos exclusivos do dono não podem virar atalho. Cada grupo guarda até 50 atalhos.
- Os atalhos só valem em grupos. Se o comando de destino for removido do bot, o atalho deixa de responder até ser removido ou refeito.

## Anti-gemidão

Detecta figurinhas com áudio de gemidão por impressão digital acústica (Chromaprint) e apaga a mensagem.

- Requisitos: o binário `sonik` e o `fpcalc` em `bin/` (a pasta fica ao lado do `index.js`, ou em `/home/container/bin` no Docker) e o `ffmpeg`. O bot dá `chmod +x` neles sozinho. O `fpcalc` do sistema (`libchromaprint-tools`) tem prioridade sobre o da pasta `bin`.
- `rggemidao` (dono): responda a uma figurinha com áudio, a um áudio ou a um vídeo. O áudio é convertido e registrado no sonik com variações de tom (`-2,0,2`). O banco fica em `data/db/sonik.json`.
- `antigemidao 1/0` (admins, o bot precisa ser admin): apaga a figurinha e avisa quem enviou.
- O áudio da figurinha é guardado em memória quando ela chega (até 500), porque a citação do WhatsApp costuma vir sem ele. Responda a figurinhas recebidas depois de o bot ligar.
- Limiar de similaridade: `antigemidaoSimilaridade` no `config.json` (padrão 0,85).
- Se o registro falhar, a resposta do `rggemidao` mostra o que o sonik imprimiu.

## Personalização (dono)

Tudo é salvo em `config/config.json` e vale na hora, sem reiniciar.

- `setprefix # ` (ou vários: `setprefix ! . /`): prefixo principal, de 1 a 3 símbolos, sem letras ou números.
- `multiprefixo`, `add_prefixo`, `tirar_prefixo` (admins do grupo) e `prefixos`: prefixos extras só naquele grupo.
- `nome-bot` (também troca o nome exibido no WhatsApp), `nick-dono` e `numero-dono`. Ao trocar o número, o número antigo deixa de ser dono, a não ser que o `lid` do dono continue em `config.json`.
- `foto` (responda uma imagem; vira JPEG 640×640) ou `foto remover`, e `bio <texto>`.
- `privacidade` (lista) e `privacidade foto|status|visto|online|confirmacao|grupos|ligacoes todos|contatos|ninguem`; a sintaxe antiga `wprivacyph -all|-cntt|-noall` continua valendo. O WhatsApp valida os valores.
- `fotomenu` (responda uma imagem) ou `fotomenu remover`: o menu passa a sair com a imagem, salva em `config/menu.jpg`.
- `vdmenu` (responda um vídeo) ou `vdmenu remover`: vídeo do menu; junto com a imagem, o menu vira live photo.
- `configurar-bot`: resumo da configuração e dos comandos acima.

## Store, anti-apagar e anti-editar

O bot guarda em memória três coisas: o cache de metadados de grupo (`metaCacheSegundos`, padrão 300, limpo a cada evento de grupo e aquecido na conexão), as últimas mensagens dos grupos que usam `antideletar` ou `antiedit`, e o livro de contatos com o par número e LID, persistido em `db/contatos`.

- `antideletar 1/0` mostra de novo o texto (e a mídia, quando ainda dá para baixar) de mensagens apagadas, com o autor e quem apagou.
- `antiedit 1/0` mostra o texto de antes e de depois de uma edição.
- Só mensagens recebidas depois de ligar a opção são acompanhadas, e o histórico se perde ao reiniciar o bot.
- O livro de contatos aprende pelas mensagens e pelos participantes dos grupos. VIP, `servip`, família e Tinder passam a reconhecer a mesma pessoa pelo número ou pelo LID. O comando `lid` do dono mostra o par conhecido.

## Chamadas de música

O bot liga para quem pede (ou para o grupo) e toca a música. Precisa de `ffmpeg` e dos pacotes de chamada. Sem eles o bot sobe normalmente e só esses comandos ficam indisponíveis.

- `play <música|link>`: envia a capa e o áudio no chat.
- `play <música> --pv`: o bot liga para quem pediu.
- `play <música> --call`: pedido de chamada em grupo; um admin aceita com `play --call aceita` (ou recusa com `--call recusa`). Se já existe uma chamada no grupo, qualquer `play <música>` entra direto na fila, que alterna entre as pessoas (até 3 músicas por pessoa).
- `play --card`: mostra o que está tocando. Controles com botões: `callfila`, `callpausar`, `callretomar`, `callpular`, `callrepetir`, `callvoltar`, `callsair`.
- `playcallgp 1|0` (admin): com `1` o pedido toca na hora; com `0` (padrão) um admin precisa aceitar.
- O endereço e a chave da API de áudio vêm de `LUMINA_YT_API` e `LUMINA_YT_KEY` ou, na falta da primeira, de `raikken.key` no `config.json`.
- Limites em `config.voip`: `maxParticipantes`, `maxFila`, `maxDuracaoMin`, `maxPorUsuario`, `intervaloGrupoS` e `esperaMs`.

## Docker e painel

O egg e a imagem prontos ficam com quem hospeda o bot. No container, a pasta do cliente contém `config/`, `data/` e `.auth/`; faça backup dessas pastas.

## Agentes do WhatsApp Business (dono)

`agents` (alias `agentes`) gerencia a atribuição de conversas a agentes da conta Business. Só o dono usa, e sem subcomando ele roda `list`.

- `agents list`: agentes conhecidos, em JSON.
- `agents assign <número|jid> [agente]`: atribui o chat. Sem agente, usa `me` (o próprio dispositivo do bot).
- `agents unassign <número|jid>`: remove a atribuição.
- `agents get <número|jid>`: mostra quem atende o chat.
- `agents chats [agente]`: lista os chats atribuídos, de todos ou de um agente.
- O agente aceita nome, número do dispositivo, id ou `me`. Com `id:<id>` o id é usado direto, sem consultar a lista.
- O bot só conhece os agentes e atribuições que mudaram depois que ele ligou, e a lista recomeça vazia a cada reinício. Para atribuir antes disso, use `id:<id>`.

## Manutenção do dono

- `diagnostico`: testa texto, citação, menção, apagar mensagem, metadados do grupo, imagem, figurinha, nota de voz, download e leitura de privacidade. Não faz alterações reais (promover, remover, trocar perfil).
- `reiniciar` (`rr`): responde, espera 500 ms, grava os bancos e encerra o processo para o container subir de novo. `novoqr confirmar`: desconecta, apaga `.auth` e reinicia para um novo pareamento. `clearsession`: só limpa caches e temporários antigos.
- `logcvs 1|0`: liga ou desliga o log de conversas no console (`logConversas` no `config.json`; ligado por padrão). Cada mensagem recebida sai numa caixa com tipo, grupo, usuário, texto e horário.
- `antipv bloquear|avisar|desligar` e `antipvmsg`: ação para quem chama o bot no privado; o dono nunca é afetado.
- `blockuser`, `unblockuser`, `blocklist`: o bot ignora a pessoa em todos os chats.
- `fazertm`, `rgtm`, `listatm`, `tirardatm`: transmissão de texto para os chats registrados, com pausa entre envios (`transmissaoDelayMs`).
- `seradm` e `sermembro`: o bot muda o cargo do dono no grupo.
- Admins: `limitarcmd` (`limitarCmdMax` por `limitarCmdJanelaS`, padrão 5 por 60 s), `limpardb confirmar` (apaga a atividade de quem saiu), `limpar`.

VIP, aluguel e pagamentos (LivePix)

Tudo é configurado em config/config.json:

• livepix: clientId, clientSecret, webhookSecret (opcional: a LivePix não documenta assinatura, então o bot só confere o HMAC quando o cabeçalho x-livepix-signature ou x-signature vem na chamada; a segurança real é o bot reconsultar a LivePix antes de confirmar, e por isso uma chamada falsa não libera nada), webhookPort (número fixo; 0, o padrão, usa a porta do servidor no painel quando a LivePix está configurada; -1 desliga o webhook; o endpoint é POST /webhook/livepix, em HTTP, então a LivePix precisa chegar nele por um proxy com HTTPS), redirectUrl (página https para onde o cliente volta depois de pagar, por exemplo https://wa.me/<número do bot>; não é o webhook), pollSegundos e expiraMin.
• precos.vip e precos.aluguel: planos no formato "30d": 3000 (centavos). Só planos listados ficam à venda.
• aluguel.exigir: quando true, grupos sem aluguel ativo ficam bloqueados (bangp) e o aluguel libera e bloqueia o grupo automaticamente. aluguel.sairAoExpirar faz o bot sair do grupo ao vencer.
• raikken: baseUrl e key da Raikken API.

O webhook se cadastra na seção Webhooks do painel de desenvolvedor da LivePix (a seção Redirecionamentos é só para o login OAuth). Sem o webhook, a confirmação é feita por consulta periódica (polling) à LivePix. Um pagamento conta como pago quando a LivePix o devolve com status pago ou com comprovante (proof).

Comandos de membro: `servip`, `meuvip`, `alugarbot`, `validade`. Comandos do dono: `addvip`, `rmvip`, `listvip`, `aluguel`, `addaluguel`, `rmaluguel`, `listaluguel`, `pagamentos`, `simi*`, `listargrupos`, `entrar`, `totalcmd`.

## Comandos VIP

O dono pode tornar comandos de membro exclusivos para VIPs:

- `addcmdvip <comando> [outros]`: torna o comando exclusivo para VIPs. Aceita vários de uma vez, aliases e o prefixo digitado.
- `rmcmdvip <comando> [outros]`: libera o comando de novo. `rmcmdvip tudo` limpa a lista inteira.
- `listcmdvip`: mostra os comandos VIP agrupados por categoria, com data e autor.
- `menuvip`: menu aberto a todos, com os comandos VIP agrupados pela categoria original.

A lista fica em `data/cmdvip.json` e o bot relê o arquivo quando ele muda. Só comandos de membro podem virar VIP: ficam de fora os comandos da categoria VIP (`servip` e `meuvip`), os menus e os comandos com `semAluguel`. O comando VIP sai da categoria original e aparece na seção VIP do `menugeral` e do menu interativo.

## Raikken API (comandos de membro)

Configure `raikken.key` (e `raikken.baseUrl`, se precisar) no `config.json`. O cliente detecta JSON ou binário pelo Content-Type, trata os três formatos de erro da API e aplica timeouts por categoria.

- Downloads: `tiktok`, `instagram`, `twitter`, `facebook`, `spotify`, `mediafire`, `threads`, `baixar`, `soundcloud`.
- Imagem com IA (aceita imagem enviada, respondida ou link): `colorir`, `marcadagua`, `removerfundo`, `upscale`, `upscale4x`, `melhorar`, `ampliar`.
- Canvas: `brat`, `bratvideo`, `sstweet`, `carbon`. Texto e voz: `gpt`, `resumo`, `grammarly`, `tts`.
- Consultas: `imei`, `stalkig`, `stalktiktok`, `pinterest`, `buscargrupos`, `gerarnick`, `subaru`.
- Simi: `simichat`, `simiteach`, `simiforget`, `simicache`, `simicontext`, `simigreeting`, `simiinfo`, `similist`.
- Família: `namorar`, `casar` (o alvo responde sim ou não), `divorciar`, `filho`, `arvore`, `parceiro`, `amantes`.
- Tinder: `rgtinder`, `tinder`, `tinderlike`, `tinderdislike`, `tinderperfil`, `tinderrank`, `tinderconfig`, `tinderdelete`.

Opções de grupo novas: `soadm 1/0`, `autosticker 1/0` e os antis `antihidetag`, `antistatus` (status de grupo) e `antimencao` (menção do grupo no status).
