# Livro da Mesa

**Abrir:** https://hugocostax300.github.io/livro-da-mesa/

Livro de apoio para mesas presenciais de D&D 5e, para celular e tablet (PWA, Android primeiro): fichas de personagem com cálculos automáticos, grimório com as magias do SRD 5.2, diário de sessões, missões, NPCs, lugares, facções, lore e ideias da mesa.

Os dados ficam no aparelho (localStorage). Fichas podem ir para uma **mesa online**: login Google e o código de uma mesa do Arcana; ficam em `rooms/{mesa}/livroFichas` no Firestore do Arcana (projeto `arcana-mesa`), com sincronização em tempo real: o dono e o Mestre veem e editam. Para passar anotações a outra pessoa: Capa > Exportar livro (ou "Enviar só esta ficha" na ficha) e, no outro aparelho, Importar arquivo > Juntar.

## Estrutura

- `docs/index.html` — o app inteiro (HTML, CSS e JS)
- `docs/magias.json`, `docs/classes.json`, `docs/itens.json` — grimório, classes (habilidades até o nível 5) e itens (armas, armaduras, equipamento, mágicos comuns e incomuns), gerados do SRD do Arcana; textos que estavam em inglês traduzidos
- `docs/manifest.webmanifest`, `docs/sw.js`, ícones — PWA (instalável e funciona sem internet)

## Publicar

No GitHub: Settings > Pages > Deploy from a branch > `main`, pasta `/docs`.
No Chrome do Android: menu ⋮ > Instalar app.

Depois de mudar o app, troque a versão do cache em `docs/sw.js` (por exemplo `livro-v1` para `livro-v2`) para os celulares que já instalaram baixarem a atualização.

## Licença do conteúdo de magias

Magias do System Reference Document 5.2 © Wizards of the Coast, licença CC-BY-4.0 (https://creativecommons.org/licenses/by/4.0/). Tradução do projeto Arcana.

## Mesa online

- SDK do Firebase empacotado em `docs/fb.js` (firebase 13.5.1, esbuild), carregado só quando alguém usa a mesa online.
- Regras: bloco `livroFichas` no `firestore.rules` do Arcana.
- O domínio `hugocostax300.github.io` precisa estar em Firebase > Authentication > Settings > Authorized domains para o login Google funcionar.

### História da campanha na mesa
- O Mestre escreve diário, missões, lugares etc. e todos veem na hora.
- Jogador não edita direto: toca em **Sugerir mudança**, e o Mestre aprova ou recusa (aviso no topo).
- O Mestre pode marcar uma página como **secreta**: só ele vê.
- **Exportar história** não leva fichas. Ao importar, as fichas vêm desmarcadas para não criar cópias.
- Precisa das regras do Arcana com `livroPaginas`, `dmLivroPaginas` e `livroSugestoes`.

### Multiclasse
- Na ficha: **+ Multiclasse (2ª classe)** para quem já é multiclasse; o campo Nível vira **Nível total**.
- **Subir de nível** deixa escolher em qual classe subir, ou começar outra classe (mostra o requisito de 13 no atributo e as proficiências que ganha).
- Espaços de magia pela regra de multiclasse (2024): duas conjuradoras somam na tabela (meio-conjurador conta metade, arredondando para cima); a Magia de Pacto do Bruxo fica numa linha separada.
- Dados de vida das duas classes, habilidades das duas e importação de `classe2`/`nivel2` da Ficha 2.0.
