# alexa-neway-automacoes

Nó para o Node-RED que controla os Echos de uma conta Amazon: abrir uma skill, falar um texto, enviar um comando de texto e ajustar o volume. O login é feito uma vez no navegador e depois se renova sozinho.

Neway Automações.

Aviso: a Amazon não tem API oficial para isso. O login e os comandos usam endereços internos da Amazon, que podem mudar sem aviso. Se algo parar de funcionar depois de um tempo, o pacote precisa de atualização.

Base: biblioteca `alexa-remote2`, já embutida no pacote (a instalação não baixa nada).

## O que vem no pacote

Na paleta, no grupo **Alexa**, aparece um só nó, **Alexa**. O primeiro campo é o **Tipo**, que define o que ele faz; só os campos do tipo escolhido aparecem. Tipos:

- **Skill**: abre uma skill no Echo.
- **Falar**: faz a Alexa falar um texto.
- **Volume**: ajusta o volume do Echo.
- **Comando**: envia um comando de texto, como se você falasse com ela.

A conta Alexa (login e conexão com a Amazon) não aparece na paleta, porque é um nó de configuração. Ela é criada de dentro do nó Alexa (campo **Conta**, botão do lápis) e fica listada no menu, em **Configuration nodes**. Todo nó Alexa usa uma conta.

## Instalar

A instalação é feita dentro do próprio Node-RED.

1. Baixe o arquivo `.tgz` deste repositório.
2. No Node-RED, abra o menu (três barras), **Gerenciar paleta**, aba **Instalar**, e envie o arquivo `.tgz` (botão de enviar/upload).
3. Confirme a instalação. Na paleta aparece o grupo **Alexa**. Se não aparecer, reinicie o Node-RED.

Se você tinha a versão antiga `node-red-contrib-alexa-plex`, desinstale-a antes (veja Desinstalar).

## Conta (feita uma vez)

Ao adicionar o primeiro nó, clique no lápis do campo **Conta** e preencha:

| Campo | O que é |
|---|---|
| Nome | opcional |
| Região | EUA, Brasil, Reino Unido ou Alemanha; ao escolher, preenche sozinha os três campos abaixo |
| Service Host | endereço do servidor da Alexa da região (preenchido pela Região) |
| Page | página de login da Amazon da região (preenchida pela Região) |
| Idioma | idioma das respostas da Alexa (preenchido pela Região) |
| Este IP | o IP ou nome do servidor do Node-RED, o mesmo que você usa no navegador |
| Porta | porta do login (padrão 3456). Se o Node-RED roda em Docker, essa porta precisa estar publicada |
| Arquivo do token | **obrigatório.** Caminho completo onde o login fica salvo, para os próximos serem automáticos (ex.: `/data/chave`). Precisa ficar em disco que sobrevive ao reinício (no Docker, um volume) |
| Renovar (dias) | de quanto em quanto tempo renova o login (padrão 3, máximo 24) |
| User Agent | opcional |

### Primeiro login

1. Faça o **Deploy**.
2. O status do nó mostra `login: http://IP:PORTA`.
3. Abra esse endereço no navegador **em http (não https)**, entre na sua conta Amazon e espere o status ficar **pronto** (verde).

O login fica salvo no arquivo do token e se renova sozinho.

### Como a conta se mantém de pé

- Renova o token sem derrubar a sessão: o cookie atual segue em uso até o novo estar confirmado.
- Se a internet estiver fora (por exemplo, o container sobe antes da rede), o estado fica `OFFLINE` e ela tenta de novo sozinha, com espera crescente (10 s até 5 min), sem limite.
- Quem renova e decide é o nó: um token recusado nunca abre o login na hora.
- O único aviso no painel de depuração é quando é preciso fazer o login de novo (o endereço também aparece na etiqueta do nó).
- Só pede login (`WAIT_PROXY`) quando a Amazon recusa o token três vezes seguidas e não há sessão funcionando, ou se não existir token.
- Se a renovação for recusada com a sessão atual ainda funcionando, ela é mantida e o nó tenta de novo mais tarde.
- Um comando recusado pela Amazon aparece como erro.
- Grava o token com segurança e guarda a cópia anterior em `<arquivo>.bak`, usada se o principal estragar.
- Guarda em `<arquivo>.ok` o último token com o qual a conta de fato ficou pronta.
- Enquanto pede login, continua tentando sozinho os tokens salvos (5 minutos, 15 minutos e depois a cada hora). Se um funcionar, fecha o login e volta ao normal. Enquanto a página de login estiver em uso, as tentativas pausam (voltam depois de 10 minutos sem uso). Se a Amazon tiver revogado o acesso, o login continua sendo necessário.
- Confere a sessão a cada 5 minutos e renova ao detectar que caiu.
- Os comandos esperam até 30 s a conta voltar, e repetem uma vez se a Amazon responder erro de autenticação.
- Estados: `INIT`, `READY`, `OFFLINE`, `ERROR`, `WAIT_PROXY`.

## Usar o nó

Os campos aparecem nesta ordem; **Dispositivo** é sempre o último.

| Campo | O que faz |
|---|---|
| Tipo | Skill, Falar, Volume ou Comando; define os demais campos |
| Nome | só um rótulo para você reconhecer o nó no fluxo (opcional) |
| Conta | a conta Alexa usada pelo nó. O lápis cria ou edita uma conta. As listas de Echos (e de skills) carregam ao abrir o nó, com a conta implantada e pronta; se não carregarem, aparece um aviso logo abaixo |
| Skill, Texto, Volume ou Comando | o campo próprio do tipo escolhido (veja abaixo) |
| Dispositivo | o Echo que vai executar a ação, escolhido numa lista |

### Texto, Volume e Comando

Cada um desses campos tem um seletor de tipo de valor:

| Seletor | O que o campo vale |
|---|---|
| caracteres (a z) | só em Texto e Comando: o texto fixo digitado |
| números (0 9) | só no Volume: o número fixo digitado |
| msg. | o nome de uma propriedade da mensagem, como `payload` ou `payload.texto`; o valor vem só dela e, se ela não existir, o nó dá erro |
| modelo {{ }} | só em Texto e Comando: uma frase com dados da mensagem (veja abaixo) |

Com **caracteres** ou **números**, o valor é fixo e a mensagem só serve para disparar. Para receber o valor da mensagem, é preciso escolher **msg.** e informar a propriedade (por exemplo, `payload`). **Campo vazio dá erro.**

Em todos os tipos, `msg.device` (serial ou nome do Echo) sobrescreve o **Dispositivo** do nó. A skill, o texto, o volume e o comando vêm sempre do que está configurado no nó.

Todos os tipos devolvem em `msg.payload` um objeto com `ok: true` e os dados do que foi feito. Se algo falhar, o nó mostra o erro na etiqueta e dispara o erro do fluxo (dá para capturar com um nó *catch*).

### Modelo {{ }}

Monta uma frase com dados da mensagem, sem precisar de um nó *template* antes. Exemplo no Texto:

`Olá {{payload.nome}}, faz {{payload.temp}} graus`

Com `msg.payload = { nome: "Ana", temp: 28 }`, a Alexa fala "Olá Ana, faz 28 graus".

- Cada `{{propriedade}}` é trocada pelo valor da mensagem: `{{payload}}`, `{{payload.temp}}`, `{{topic}}`. Escrever `{{msg.payload}}` ou usar três chaves também funciona.
- O valor precisa ser texto, número ou booleano. Se a propriedade não existir (ou for um objeto), o nó dá erro e nada é enviado.
- Só faz a troca de valores: não tem condições nem repetições como o nó *template*.

### Tipo Skill

Abre uma skill da Alexa no Echo.

| Campo | O que faz |
|---|---|
| Skill | a skill a abrir, escolhida numa lista com as skills da conta (as em desenvolvimento aparecem com "(dev)") |
| Dispositivo | o Echo onde a skill abre |

- **Saída:** `{ ok, skill, device }`.

### Tipo Falar

Faz a Alexa **falar** um texto.

| Campo | O que faz |
|---|---|
| Volume (primeiro) | volume ajustado junto com a fala; 0 = não mexer |
| Texto | a frase que ela fala: valor fixo ou, com **msg.**, a propriedade da mensagem (texto, número ou booleano) |
| Esperar | segundos contados a partir do envio da fala |
| Volume (segundo) | volume ajustado no fim da contagem; 0 = não mexer |
| Dispositivo | o Echo que vai falar |

**Volume da fala.** Quando o nó é acionado:

1. Manda o Echo ajustar o primeiro **Volume** (se não for 0) e falar o texto, **num único pedido** à Amazon.
2. Ao mesmo tempo, começa a contar os segundos de **Esperar**.
3. Quando a contagem termina, se o segundo **Volume** não for 0, ajusta esse volume.

O nó não sabe quando a fala termina: a contagem corre **junto com a fala**. Por isso, **Esperar** deve cobrir a duração da frase; se o volume mudar antes do fim, aumente o número. Uma fala nova com volume, ou um ajuste de volume pelo nó, no mesmo Echo cancela o ajuste pendente. Fazer Deploy ou reiniciar antes do ajuste também o cancela.

| Valores | O que acontece |
|---|---|
| os dois volumes em 0 | só fala, no volume atual do Echo |
| segundo Volume em 0 | ajusta o primeiro volume e fala; não há ajuste no fim |
| primeiro Volume em 0 e segundo maior que 0 | só fala, conta ao mesmo tempo e ajusta o volume no fim da contagem |

Volumes de 0 a 100 (0 = não mexer); espera de 0 a 3600 segundos.

- **Saída:** `{ ok, device, text }`.

### Tipo Volume

Ajusta o volume do Echo, de 1 a 100.

| Campo | O que faz |
|---|---|
| Volume | número de 1 a 100: valor fixo ou, com **msg.**, a propriedade da mensagem (número ou texto numérico, arredondado) |
| Dispositivo | o Echo que muda de volume |

- **Erro:** valor fora de 1 a 100 (inclusive 0) ou que não seja número.
- **Saída:** `{ ok, device, volume }`.

### Tipo Comando

Envia um **comando de texto** à Alexa, como se você falasse com ela ("tocar música brasileira", "que horas são", "parar").

| Campo | O que faz |
|---|---|
| Comando | o texto do comando: valor fixo ou, com **msg.**, a propriedade da mensagem |
| Dispositivo | o Echo que recebe o comando |

- **Saída:** `{ ok, device, command }`.

## Exemplos

- **Parar a Alexa:** um *inject* com o texto `parar` ligado a um nó Alexa do tipo Comando com o campo em **msg.** `payload`.
- **Ajustar o volume:** um *inject* numérico `40` ligado a um nó Alexa do tipo Volume com o campo em **msg.** `payload`.
- **Avisar por voz:** uma *function* com `msg.payload = "A porta abriu"` ligada a um nó Alexa do tipo Falar com o Texto em **msg.** `payload`.
- **Abrir uma skill:** um nó Alexa do tipo Skill com a skill e o Echo escolhidos nas listas, ligado a um *inject*.

## Problemas comuns

| Mensagem | Causa |
|---|---|
| `conta nao pronta: WAIT_PROXY` | falta fazer o login (veja Primeiro login) |
| `conta nao pronta: OFFLINE` | sem internet; a conta tenta de novo sozinha |
| `dispositivo nao definido` | escolha o Echo no nó |
| `comando vazio` / `texto vazio` | preencha o nó, ou escolha **msg.** e confira se a mensagem tem a propriedade |
| `volume de 1 a 100` | valor inválido |
| `sem conta` | o nó não tem conta escolhida |
| Editor mostra o nó como era antes da atualização | reiniciar o Node-RED |

## Atualizar

Baixe o `.tgz` atual e instale do mesmo jeito (Gerenciar paleta, Instalar, enviar o arquivo). Reinicie o Node-RED depois. O login da conta é mantido no arquivo do token.

**Quem usa a versão antiga, com vários nós na paleta** (set skills, set text, set volume, set comando, set status): o nó único não reconhece os nós antigos. Antes de atualizar, faça uma cópia dos fluxos, apague os nós antigos e, depois de atualizar, recrie-os com o nó **Alexa** escolhendo o Tipo. O antigo "set status" não existe mais.

**Atalhos de mensagem retirados:** `msg.text`, `msg.volume` e `msg.skill` não são mais lidos. Para texto, volume ou comando vindos da mensagem, use o seletor **msg.** no campo.

**Campo vazio:** ele não lê mais o `msg.payload`. A opção números saiu de Texto e Comando; no Volume ficam só números e `msg.`. Em cada nó que usava o campo vazio, escolha **msg.** e informe `payload`.

## Desinstalar

Antes de remover o pacote, apague tudo que o usa:

1. Apague **todos os nós** Alexa de todos os fluxos.
2. Apague a **conta Alexa salva**: menu, **Configuration nodes**, escolha a conta e exclua.
3. Faça o **Deploy**.
4. Menu, **Gerenciar paleta**, aba **Nós**, ache `alexa-neway-automacoes` e clique em **Remover**.

## Segurança

O login (token) fica no arquivo que você indicou em **Arquivo do token** e nas cópias ao lado dele (`.bak` e `.ok`). Quem tem acesso a essa pasta ou ao editor do Node-RED consegue controlar seus Echos. Proteja o administrador do Node-RED com senha se ele estiver exposto na rede, e não publique esse arquivo.
