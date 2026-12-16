<div align="center">

<img src="./assets/ft.png" alt="Lumina" width="420"/>

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&duration=3200&pause=900&color=A78BFA&center=true&vCenter=true&width=780&lines=Modera%C3%A7%C3%A3o+que+funciona+sozinha;Personaliza%C3%A7%C3%A3o+quase+total;Figurinhas%2C+%C3%A1udios+e+downloads+em+segundos;Economia%2C+RPG%2C+jogos+e+fam%C3%ADlia;M%C3%BAsica+em+chamadas+de+voz+no+grupo;Tema+com+bot%C3%B5es+e+papel+de+parede+do+grupo;Comandos+sem+prefixo+por+grupo;Anti-gemid%C3%A3o+com+impress%C3%A3o+digital+ac%C3%BAstica" alt="Recursos da Lumina"/>

<br/>

![Versão](https://img.shields.io/badge/vers%C3%A3o-1.2.0-8b5cf6?style=for-the-badge)
![Node](https://img.shields.io/badge/node-%E2%89%A5%2020.9-3c873a?style=for-the-badge&logo=node.js&logoColor=white)
![ESM](https://img.shields.io/badge/m%C3%B3dulos-ESM-f7df1e?style=for-the-badge&logo=javascript&logoColor=black)
![zapo-js](https://img.shields.io/badge/motor-zapo--js-25d366?style=for-the-badge&logo=whatsapp&logoColor=white)
![Testes](https://img.shields.io/badge/testes-325%20passando-22c55e?style=for-the-badge)
![Docker](https://img.shields.io/badge/docker-pronto-2496ed?style=for-the-badge&logo=docker&logoColor=white)

<br/>

[Começar](#começar-em-três-passos) &nbsp;|&nbsp; [Recursos](#o-que-a-lumina-faz) &nbsp;|&nbsp; [Personalização](#personalização-quase-total) &nbsp;|&nbsp; [Tema](#tema-do-grupo) &nbsp;|&nbsp; [Sem prefixo](#comandos-sem-prefixo-por-grupo) &nbsp;|&nbsp; [Música em chamadas](#música-em-chamadas) &nbsp;|&nbsp; [Anti-gemidão](#anti-gemidão) &nbsp;|&nbsp; [Configuração](#configuração) &nbsp;|&nbsp; [Hospedagem](#hospedagem) &nbsp;|&nbsp; [Referência](assets/docs/REFERENCIA.md)

</div>

<br/>

```text
  _      _   _ __  __ ___ _   _    _
 | |    | | | |  \/  |_ _| \ | |  / \
 | |    | | | | |\/| || ||  \| | / _ \
 | |___ | |_| | |  | || || |\  |/ ___ \
 |_____| \___/|_|  |_|___|_| \_/_/   \_\

   227 plugins de comando  |  moderação completa  |  personalização quase total
```

## Por que a Lumina

A Lumina nasceu para quem administra grupos grandes e quer um bot que seja, ao mesmo tempo, **seguro para o grupo**, **bonito para quem usa** e **simples para quem hospeda**. Ela reúne moderação pesada, diversão, economia, jogos, mídia e chamadas de música em um único projeto, com arquitetura de plugins limpa e uma suíte de testes que protege cada recurso.

<table>
<tr>
<td width="33%" valign="top">

### Moderação de verdade

Antis, antifake, autoban, advertências, palavras proibidas, mute, atividade por pessoa, limpeza de inativos e um **anti-gemidão** com reconhecimento acústico.

</td>
<td width="33%" valign="top">

### Visual de assinatura

Fonte estilizada em tudo, respostas em 7 estilos, tema do grupo com botões, papel de parede, música em chamadas de voz e quase tudo editável pelo dono.

</td>
<td width="33%" valign="top">

### Pronta para produção

Cache de metadados dos grupos, livro de contatos (número e LID) e store de mensagens mantêm o bot rápido e sustentam o anti-apagar e o anti-editar. As mídias de visualização única ficam guardadas por uma hora para o revelar.

A maioria dos ajustes vale na hora, sem reiniciar, e o diagnostico testa texto, mídia, download e privacidade sem alterar nada, para o dono saber que está tudo no lugar

</td>
</tr>
</table>

## Começar em três passos

1. **Configure o dono.** Preencha `dono.numero` em `config/config.json`. Sem dono configurado, a Lumina avisa no console e não responde ninguém, de propósito.
2. **Pareie.** Inicie o servidor pelo painel da Raikken. O console pede o número do WhatsApp (com DDI) e mostra um código de pareamento. Prefere QR code? Troque `pareamento` para `qr` no `config.json`.
3. **Use.** Mande `!menu` em qualquer conversa.

Para detalhes de cada recurso, consulte a [referência completa](assets/docs/REFERENCIA.md).

## O que a Lumina faz

<details open>
<summary><b>Moderação e proteção de grupo</b></summary>

<br/>

| Recurso | O que entrega |
| --- | --- |
| Antis | Links, hidetag, status de grupo, menção no status, notas, catálogo e mais, cada um ligado por grupo |
| Antifake e antiddd | Bloqueia entrada por DDI, com lista própria por grupo, avisando cada regra |
| Autoban | Lista de quem é removido assim que entra |
| Anti-invisível | Detecta mensagens com caracteres invisíveis (travas), apaga, remove e bane |
| Anti-gemidão | Apaga figurinhas com áudio de gemidão por impressão digital acústica |
| Anti-apagar e anti-editar | Mostra de novo o que foi apagado e o texto antes e depois de uma edição |
| Advertências e mute | Limite configurável de advertências e mutados salvos por grupo |
| Palavras proibidas | Filtro por grupo, com boas-vindas personalizáveis |
| Limite de comandos | Freia flood de comandos por janela de tempo |
| Atividade | Mensagens, comandos e figurinhas por pessoa, com ranking, inativos e limpeza de fantasmas |
| X9 | Avisos de nome, link, promoção, rebaixamento, mensagem fixada e pedidos de entrada |
| Bangp | O bot ignora o grupo inteiro quando você precisa |
| stickeraudio | O bot cria figurinhas com áudios a partir de vídeos |

</details>

<details>
<summary><b>Figurinhas, áudio e vídeo</b></summary>

<br/>

- Figurinhas de imagem, vídeo e GIF, com recorte (`scrop`) e formato redondo (`scircle`), com compressão automática para caber nos limites do WhatsApp.
- **Figurinha com som** (`stickeraudio`): figurinha de até 20 segundos com áudio embutido.
- Conversores `toimg`, `togif` e `tomp3`, além de `roubar` e `stickerinfo`.
- Efeitos de áudio em nota de voz: `bass`, `bass2`, `estourar`, `grave`, `grave2`, `esquilo`, `vozmenino`, `fast` e `audiolento`.
- Efeitos de vídeo: `videocontrario`, `videolento` e `videorapido`.
- `autosticker` transforma imagens e vídeos curtos em figurinha automaticamente, por grupo.
- Figurinha de reação do dono (`rfig`, `setrfig`, `delrfig`).

</details>

<details>
<summary><b>Downloads, inteligência artificial e utilidades da Raikken API</b></summary>

<br/>

| Categoria | Comandos |
| --- | --- |
| Downloads | `tiktok`, `instagram`, `twitter`, `facebook`, `spotify`, `mediafire`, `threads`, `soundcloud`, `baixar` |
| Imagem com IA | `colorir`, `marcadagua`, `removerfundo`, `upscale`, `upscale4x`, `melhorar`, `ampliar` |
| Canvas | `brat`, `bratvideo`, `sstweet`, `carbon` |
| Texto e voz | `gpt`, `resumo`, `grammarly`, `tts` |
| Consultas | `imei`, `stalkig`, `stalktiktok`, `pinterest`, `buscargrupos`, `gerarnick`, `subaru` |
| Conversa | Família Simi: `simichat`, `simiteach`, `simiforget` e companhia |

</details>

<details>
<summary><b>Economia, level e jogos</b></summary>

<br/>

- **Level:** 48 patentes de Bronze I a Veterano, XP global, aviso de subida no grupo e ranking.
- **Economia por grupo:** `coins`, `minerar`, `cassino` e `dadoapostado`, com limites diários e saldo protegido contra apostas simultâneas.
- **Jogos:** `jogodavelha`, `anagrama`, `gartic`, `whatmusic`, `quiz` e **duelos** com votação agendada entre dois membros.
- **Sorteios:** de números, de membros e de coins.

</details>

<details>
<summary><b>RPG, clã, família e Tinder</b></summary>

<br/>

- **RPG:** crie seu personagem, explore, lute, compre na loja, equipe itens, conquiste e enfrente o dragão. Admins controlam eventos.
- **Clãs:** criar, entrar, doar, atacar, listar e consultar.
- **Família:** namoro, casamento, filhos, árvore genealógica, parceiro e amantes, com confirmação do outro lado.
- **Tinder:** perfil, likes, dislikes, ranking e configuração.
- **Brincadeiras:** ações, medidores, frases, rankings e comandos sociais, todos com um interruptor por grupo (`modobn`).

</details>

<details>
<summary><b>Comercial: VIP, aluguel e pagamentos</b></summary>

<br/>

- Venda de planos **VIP** e **aluguel do bot** por pagamentos LivePix, com webhook assinado ou consulta periódica.
- O aluguel pode bloquear grupos sem plano ativo e sair do grupo ao vencer.
- Comandos do dono para adicionar, remover e listar planos e acompanhar pagamentos.

</details>

<details>
<summary><b>Ferramentas do dono</b></summary>

<br/>

- `configurar-bot` mostra a configuração e todos os comandos de personalização.
- Nome, prefixos, foto, bio, privacidade e número do dono pelo próprio WhatsApp.
- `diagnostico` testa texto, citação, menção, mídia, download e privacidade sem alterar nada.
- `reiniciar`, `novoqr`, `antipv`, bloqueios, transmissão para chats registrados e `banghost` com prévia antes de remover.

</details>

<details>
<summary><b>Agentes do WhatsApp Business</b></summary>

<br/>

- `agents` (só o dono) gerencia a atribuição de conversas a agentes: `agents list`, `agents assign <número|jid> [agente]`, `agents unassign <número|jid>`, `agents get <número|jid>` e `agents chats [agente]`.
- O agente pode ser indicado por nome, número do dispositivo, id ou `me`. Use `id:<id>` para informar o id direto.
- A lista de agentes e de atribuições vem dos eventos que o bot recebe, então mostra só o que foi criado ou alterado depois que ele ligou, e recomeça vazia a cada reinício.

</details>

## Personalização quase total

Na Lumina, quase tudo que o seu grupo enxerga pode ser mudado, sem tocar em código e, na maioria dos casos, sem reiniciar o bot.

| O que você muda | Como |
| --- | --- |
| Visual dos menus | `config/menus.json` controla topo, margens, linhas, rodapé, cada seção, cada item e a lista do menu com botões, com marcadores como `{bot}`, `{prefixo}`, `{cargo}`, `{data}` e `{hora}` |
| Imagem e vídeo do menu | `fotomenu` e `vdmenu`; com os dois, o menu sai como live photo |
| Fonte | Fonte estilizada em todo texto enviado, ou texto normal com `"fonte": "normal"` |
| Estilo das respostas | 7 estilos prontos (`listreply` mostra todos, `setreply` troca na hora) |
| Identidade do bot | Nome, nome do dono, número do dono, foto, bio e privacidade, tudo pelo WhatsApp |
| Prefixos | Prefixos globais (`setprefix`) e prefixos extras só para um grupo (`multiprefixo`) |
| Comandos sem prefixo | Atalhos criados pelos admins de cada grupo (`addcmdsprefix B/ban`), veja a seção abaixo |
| Figurinhas | Pacote e autor com `{bot}`, `{usuario}` e `{grupo}`, duração e limites de mídia |
| Boas-vindas e avisos | Mensagens por grupo, avisos do X9 e reações do sistema com o emoji que você escolher |
| Economia e jogos | Moeda, prêmios, limites diários, apostas, mensagens e duração dos duelos |
| Comportamento por grupo | Antis, brincadeiras, botões, autosticker, level, coins e muito mais, ligados e desligados grupo a grupo |
| Mensagens e GIFs | Respostas e GIFs de brincadeiras configuráveis |
| Tema do grupo | Painel de botões, cores, presets e papel de parede, veja a próxima seção |

O comando `configurar-bot` reúne tudo isso num resumo para o dono.

### Fonte estilizada

Todo texto enviado sai na fonte da casa. Links, menções, comandos e trechos entre três crases ficam intactos para continuar clicáveis e copiáveis.

## Tema do grupo

Aproveite a função de **tema e papel de parede de conversa** do WhatsApp sem sair do chat. Com o comando `tema`, admins e o dono mudam o visual do grupo para todos os participantes de uma vez.

- **Painel de botões:** mande só `tema` e a Lumina responde com botões: uma lista de **cores Hex** para o papel de parede, uma lista de **presets para o balão de texto** e o botão **Limpar**. Com os botões desligados no grupo (`botoes 0`), ela responde em texto.
- **Cor sólida:** `tema #FF2400` ou por nome, como `tema azul`, `rosa`, `verde` e outros.
- **Atalhos de preset:** `tema laranja` aplica `Sunset-Orange@Minimal`, `tema roxo` aplica `Tyrian-Purple` e `tema vermelho` aplica `Red@Tonal`.
- **Presets do WhatsApp:** `tema preset pink`, `tema bubble royal-blue` ou os dois juntos, como `tema preset pink bubble emerald`. `tema lista` mostra os 55 disponíveis.
- **Variantes:** todas as cores aceitam `@Tonal` (por exemplo `Royal-Blue@Tonal`), e há as versões `@Minimal` de `WhatsApp-Green`, `Default`, `Default-Blue` e `Sunset-Orange`.
- **Papel de parede com a sua mídia:** responda a uma foto, GIF ou vídeo com `tema`, ou passe um link público. Use `--dim=0.5` para escurecer a imagem e manter o texto legível.
- **Voltar ao padrão:** `tema limpar`.

Se o grupo restringe quem edita as informações, o bot precisa ser admin.

## Comandos sem prefixo por grupo

Cada grupo pode ter os seus próprios atalhos, que funcionam sem digitar o prefixo. Os admins criam, o bot executa o comando de verdade, com as mesmas checagens de permissão de sempre.

| Comando | Quem usa | O que faz |
| --- | --- | --- |
| `addcmdsprefix B/ban` | Admins | Cria o atalho `B` para o comando `ban` neste grupo. Depois, `B @alvo` executa o ban |
| `rmcmdsprefix b` | Admins | Remove o atalho e avisa |
| `listcmdsprefix` | Todos | Lista os atalhos do grupo, com ou sem prefixo na frente |

- Cada grupo guarda os seus atalhos, e um atalho de um grupo não vale em outro.
- O comando de destino precisa existir. Comandos do dono não podem virar atalho, e os nomes `ss`, `aceitaall` e `rejctall` são reservados.
- Limite de 50 atalhos por grupo.

## Música em chamadas

A Lumina **liga para você** (ou para o grupo) e toca a música em uma chamada de voz de verdade, em vez de só mandar um arquivo de áudio.

| Comando | O que faz |
| --- | --- |
| `play <música ou link>` | Envia a capa e o áudio no chat |
| `play <música> --pv` | O bot liga para quem pediu |
| `play <música> --call` | Abre um pedido de chamada no grupo, que um admin aceita ou recusa |
| `play --card` | Mostra o que está tocando agora |
| `callfila`, `callpausar`, `callretomar`, `callpular`, `callrepetir`, `callvoltar`, `callsair` | Controles da chamada, também por botões |
| `playcallgp 1/0` | Admin escolhe se os pedidos tocam na hora ou precisam de aceite |

- Quando já existe uma chamada no grupo, qualquer `play <música>` entra direto na fila, que alterna entre as pessoas (até 3 músicas por pessoa).
- Limites ajustáveis em `config.voip`: participantes, tamanho da fila, duração máxima e intervalo entre chamadas no grupo.
- Precisa de `ffmpeg` e dos pacotes de chamada. Sem eles, o bot sobe normalmente e só esses comandos ficam indisponíveis.

## Anti-gemidão

Figurinhas com áudio viraram moda, e alguns grupos viraram vitrine de gemidões. A Lumina resolve com reconhecimento acústico: ela compara o áudio embutido na figurinha com as referências que você registrou, inclusive versões com o tom alterado.

```mermaid
flowchart LR
    A[Figurinha chega no grupo] --> B[Extrai o áudio embutido]
    B --> C[Impressão digital Chromaprint]
    C --> D{Parecido com o gemidão registrado?}
    D -- sim --> E[Apaga a mensagem e avisa o grupo]
    D -- não --> F[Segue normalmente]
```

| Comando | Quem usa | O que faz |
| --- | --- | --- |
| `rggemidao` | Dono | Responda a uma figurinha com áudio, a um áudio ou a um vídeo para registrar a referência |
| `antigemidao 1/0` | Admins | Liga ou desliga a proteção no grupo (o bot precisa ser admin) |

Precisa do binário `sonik` e do `fpcalc` na pasta `bin/` (ou `libchromaprint-tools` no sistema) e do `ffmpeg`. O limiar de similaridade é ajustável em `antigemidaoSimilaridade`.

## Configuração

Tudo vive em `config/config.json`, e a maioria dos ajustes vale na hora, sem reiniciar.

```json
{
  "botName": "Lumina",
  "prefix": ["!", "/", "."],
  "dono": { "nome": "", "numero": "5511999999999", "lid": "" },
  "pareamento": "codigo",
  "fonte": "estilizada",
  "tipo_reply": 1,
  "figurinha": { "pack": "{bot}", "author": "Usuário: {usuario}\nGrupo: {grupo}" },
  "antigemidaoSimilaridade": 0.85
}
```

| Chave | Para que serve |
| --- | --- |
| `dono.numero` | Define quem manda no bot. Obrigatório: sem dono, a Lumina não responde ninguém |
| `prefix` | Um ou vários prefixos, com extras por grupo |
| `tipo_reply` | Um dos 7 estilos de resposta (`listreply` mostra todos) |
| `midiaMaxMB`, `midiaMaxSegundos` | Limites de mídia aceita |
| `ffmpegConcorrencia` | Processamentos de mídia simultâneos |
| `livepix`, `precos`, `aluguel` | Pagamentos, planos e regras de aluguel |
| `raikken` | Endereço e chave da API usada por downloads e IA |

A lista completa de chaves está na [referência](assets/docs/REFERENCIA.md).

## Requisitos

| Item | Para quê |
| --- | --- |
| Node.js 20.9 ou superior | Execução do bot |
| `ffmpeg` e `ffprobe` | Figurinhas, áudio, vídeo e chamadas |
| ImageMagick | Somente o `togif` |
| `sonik` e `fpcalc` | Somente o anti-gemidão |

## Hospedagem

Não se preocupe, a gente resolve isso também! Esse bot completo está disponível `exclusivamente` na [Raikken-Host](https://painel.raikken.com.br).

## Qualidade

```bash
npm test
```

Mais de 300 testes automatizados cobrem comandos, antis, economia, jogos, menus, mídia, pagamentos e o ciclo de conexão.

## Créditos
- [Raikken-Host](https://painel.raikken.com.br)
- [Raikken-Api](https://api.raikken.com.br)
- [Sonik](https://github.com/Irithell/sonik)
- [Sz](https://wa.me/559292678251)

<div align="center">

<br/>

**Lumina 1.0.0**

Feita para deixar o seu grupo mais seguro, mais vivo e mais bonito.

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=12,14,18,20&height=120&section=footer" alt="" width="100%"/>

</div>
