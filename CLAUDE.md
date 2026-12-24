# Guerra Sideral — guia para o Claude Code

Este arquivo é o ponto de partida para quem continuar o projeto. Leia-o inteiro antes de mudar código.
Responda ao dono do projeto **em português do Brasil**, em linguagem simples: ele explica a visão do jogo, não
programa. Antes de decisões grandes de design, pergunte; quando ele disser "siga", siga.

## O que é

Jogo de estratégia espacial no navegador, **inspirado em Rise of Kingdoms (RoK)**, construído na blockchain **Ronin**
e desenhado para pontuar no **Proof of Distribution (POD)**, o programa da Ronin que paga RON todo mês a projetos que
geram atividade on-chain (gás, usuários ativos e novos com mais de 10 RON, volume de NFT, volume de DEX, volume de
contrato). Requisito do POD: ter contratos deployados na Ronin e registrá-los com a carteira deployer em
https://docs.roninchain.com/proof-of-distribution/

**Fonte da verdade do design: `docs/GDD.md`.** Ele registra, sistema por sistema, como o RoK faz e como adaptamos.
A seção 2.1 lista as capturas de tela do RoK que o dono mandou como referência visual do mapa.

## Decisões do dono que não devem ser revertidas

- O mapa do RoK é o **vazio escuro da Via Láctea**. A cidade do jogador é uma **Nave-Cidade**, que é um **NFT ERC-721**.
- **Comandantes são semi-NFTs (ERC-1155)**: cada unidade é um fragmento, como as esculturas do RoK.
- Coleta é feita por **naves menores de extração** (Naves de Extração); exércitos de **drones** e outros tipos de nave.
- Alianças disputam território marcado por uma **rocha: o Monólito de Domínio** (equivale à bandeira do RoK).
- **Nave dentro do território da própria aliança não pode ser atacada.** A guerra acontece atacando os Monólitos.
- **Nunca é possível roubar a Nave-Cidade NFT de outro jogador.** O saque é só de recursos de mineração, e só do que
  passa do cofre do Armazém; quem sabe jogar (cofre, caixas no inventário, escudo, território) praticamente não perde.
- Para acessar **novos mapas e mais loot**: zonas internas liberadas por Portais (já existe) e, na fase 3,
  Setores Perdidos / Guerra de Setores (como Lost Kingdom e KvK do RoK).

## Como rodar e testar

```bash
npm install
npm start               # http://localhost:8080 (servor)
npm test                # tudo: regras do jogo + contratos
npm run test:jogo       # node --test (test/engine.test.js) — 27 testes
npm run test:contratos  # Hardhat, rede local em memória — 11 testes
npm run compilar        # compila os contratos
```

- O Hardhat usa o **solc-js do npm (0.8.28)** via override em `hardhat.config.cjs`, porque o download de
  `binaries.soliditylang.org` pode ser bloqueado. Mantenha a versão `solc` fixa em `package.json`.
- Rode `npm test` antes de todo commit. Mudou regra de jogo: adicione teste em `test/engine.test.js`.

## Arquitetura

JavaScript puro com módulos ES, sem bundler e sem framework. O estado do jogo é um objeto JSON salvo no
`localStorage`, uma partida por Nave-Cidade (chave `guerra-sideral:v2:nave:<id>` ou `:local`).

| Arquivo | Papel |
|---|---|
| `src/data.js` | Conteúdo estático: recursos, 16 módulos da nave, 5 naves, 6 comandantes, sinais, itens, pesquisas, zonas, regiões, alianças rivais, missões |
| `src/engine.js` | **Todas as regras.** Funções puras sobre o estado, recebem `now` (ms) e devolvem `{ ok }` ou `{ ok: false, motivo }`. Sem DOM. `tick(s, now)` avança o tempo |
| `src/combate.js` | Batalha determinística em rodadas; triângulo Drone > Interceptor > Artilharia > Drone; cerco ×2 em estruturas |
| `src/territorio.js` | Zonas concêntricas, regiões, território (Estação + Monólitos conectados) com memo |
| `src/mapa.js` | Desenho do mapa e do minimapa em canvas |
| `src/ui.js` | Templates HTML (strings) de cada aba, HUD do mapa e modal de marcha |
| `src/main.js` | Loop (100 ms), salvamento, ações (`data-acao` → objeto `ACOES`), carteira |
| `src/wallet.js` | Ronin Wallet (`window.ronin.provider`, EIP-1193) + contratos via ethers (CDN jsdelivr, import dinâmico) |
| `src/config.js` | Redes e endereços dos contratos (preenchido pelo script de deploy) |
| `contracts/*.sol` | `NaveCidade` (ERC-721), `Comandantes` (ERC-1155), `Setor` (check-in diário, Monólitos) |
| `contracts/specs/` | Testes dos contratos (mocha/chai do Hardhat) |
| `scripts/deploy.cjs` | Deploy na Saigon ou mainnet; grava `deployments/<rede>.json` e atualiza `src/config.js` |

### Convenções

- Código, nomes e textos **em português**, como o resto do projeto.
- Regras novas vão em `engine.js` (puras e testáveis); a interface só chama o engine e mostra `motivo` em caso de erro.
- Campo novo no estado: crie-o em `novoEstado` **e** complete saves antigos em `migrar()` (o `main.js` chama ao carregar).
- A interface re-renderiza por diff de HTML (`definirHtml`). Contagens regressivas usam `<span data-fim="ms">`,
  atualizadas sem re-render. Depois de recriar a tela da galáxia, invalide o cache dos painéis do HUD (já feito).
- **Não use `prompt()`, `confirm()` nem `alert()`**: a versão publicada roda num iframe que os bloqueia. Faça a
  confirmação dentro da página (veja o fluxo de "Reiniciar jogo").
- Escape todo texto vindo do jogador com `esc()` em `ui.js`.

## Estado atual (fase 1 concluída)

- **Jogável no navegador**: Nave-Cidade com módulos e filas, frota, coleta, piratas, Fortalezas Xeno, 3 zonas com
  Portais, 17 regiões nomeadas, aliança com Estação Central e Monólitos, território como zona segura, duas alianças
  rivais controladas pelo jogo (expandem, atacam Monólitos, têm Naves-Cidade saqueáveis fora do território),
  comandantes com fragmentos e estrelas, Cantina com Sinais, Sondas que exploram cavernas e destroços, pesquisa,
  missões, invasões piratas, itens (caixas, escudo, salto warp), progresso offline.
- **HUD do mapa no estilo do RoK**: coordenadas, busca, marcadores, filtros, minimapa, painel de marchas, zoom.
- **Contratos prontos e testados, mas ainda NÃO deployados.** `src/config.js` está com endereços vazios.
- **Versão publicada** (artifact privado do dono): https://claude.ai/artifact/YVrWCQCrYHgpaMrLgUNLtE — nela a Ronin
  Wallet não funciona (iframe isolado); para on-chain, rode localmente ou hospede o site.
- Testes on-chain foram feitos contra um nó Hardhat local com uma carteira simulada; nunca na rede real.

## Próximos passos (em ordem de prioridade)

1. **Deploy na testnet Saigon** (chain ID **202601**, é um L2 da Ethereum desde 2026; mainnet continua 2020).
   O dono precisa de RON de teste (https://faucet.roninchain.com) e da chave da carteira:
   `PRIVATE_KEY=0x... npm run deploy:saigon`. **Nunca peça a chave no chat e nunca a escreva em arquivo
   versionado**; ela vai só como variável de ambiente no terminal dele (`.env` está no `.gitignore`).
2. **Hospedar o jogo** num domínio público (GitHub Pages ou Vercel), para a Ronin Wallet funcionar.
3. **Registrar no POD** com a carteira deployer e a carteira de tesouraria (passo manual do dono; o README explica).
4. **Vista visual da Nave-Cidade** no lugar da grade de cartões (a captura 4 do GDD mostra a cidade do RoK).
5. **Fase 2 — multiplayer**: servidor autoritativo (estado do setor, batalhas, alianças reais, chat, névoa de
   guerra). O servidor recebe o papel `OPERADOR` nos contratos para atualizar o nível da nave e cunhar recompensas.
   Até lá, **nada calculado no navegador deve cunhar valor on-chain** (o jogador pode editar o próprio save).
6. **Antes da mainnet**: trocar a aleatoriedade de `Comandantes.abrirSinal` pelo **Ronin VRF** e auditar os contratos.
7. Fase 3: Guerra de Setores, Arena Orbital, eventos, token QSR na Katana (volume de DEX para o POD).

## Cuidados

- O site de docs da Ronin pode estar bloqueado em ambientes de nuvem; confirme requisitos do POD na página oficial.
- Contratos usam OpenZeppelin 5; `evmVersion: 'cancun'` (Ronin L2 é OP Stack).
- O balanceamento do combate foi ajustado por simulação; se mexer em `FATOR_DANO`, `RODADAS` ou em
  `gerarExercito`, rode os testes e simule batalhas por nível antes de commitar.
