# Pecha

[English](README.md) · **Português** · [繁體中文](README.zh-Hant.md)

[![Baixar pecha.skill](docs/images/badge-download-pt.svg)](https://github.com/eltonmelo21/pecha/releases/download/v2026.12.14c/pecha-2026.12.14c.skill) [![Para Claude](docs/images/badge-claude-pt.svg)](docs/como-usar.md) [![Licença do código: MIT](docs/images/badge-code-licence-pt.svg)](LICENSE.txt) [![Pechas de exemplo: CC BY-NC 4.0](docs/images/badge-examples-licence-pt.svg)](library/LICENSE) [![Versão 2026.12.14c](docs/images/badge-version-pt.svg)](CHANGELOG.md)

![Uma folha de pecha com a escrita tibetana, numa cena do início de O Pequeno Buda](docs/images/little-buddha-opening-scene.jpg)

*Cena do início do filme O Pequeno Buda, de Bernardo Bertolucci (1993). Veja a cena no YouTube: [dublada em português](https://youtu.be/cAbgJ4YUvE4?t=15s) ou [original em inglês](https://youtu.be/qG78yS0sScA).*

Meu primeiro contato visual com a escrita tibetana foi nas cenas iniciais do filme *O Pequeno Buda*, de Bernardo Bertolucci, lançado em 1993. Nessas cenas, uma pecha conta uma narrativa dos Jātakas, os contos das vidas passadas do Buddha. Aparecem tanto as folhas no formato tradicional quanto as letras flutuando na tela.

Depois, me conectei com o Dharma, em particular com as tradições Vajrayāna do Himalaia, e com o tempo estudei um pouco de tibetano e me interessei pelo estilo tradicional das pechas. No começo, fazer pechas no computador dava muito trabalho. Hoje, com os avanços da tecnologia e da tipografia tibetana, há recursos que ajudam a preservar o estilo tradicional dos sūtras, das preces e das sādhanas.

Espero que a skill ajude quem quer ter os textos num formato mais próximo do tradicional e que, a longo prazo, contribua para a preservação dos textos e da cultura tibetana. Ela também pode apoiar iniciativas ainda mais importantes, como a digitalização e a tradução de textos tibetanos para o inglês e outras línguas. Que isso possa ser de benefício para os praticantes, não necessariamente pela curiosidade acadêmica, mas pela genuína prática do Dharma.

— Jamyang Zopa

## Por Onde Começar

- [Como Gerar a Sua](#como-gerar-a-sua): baixe a skill e faça a sua primeira pecha
- [Como usar a skill pecha](docs/como-usar.md): cada passo, com o que ligar no Claude
- [Como Imprimir as Pechas](docs/impressao.md): em uma face ou em frente e verso
- [Biblioteca de Pechas](library/README.pt-BR.md): pechas prontas para baixar e imprimir
- [A Internet, os Textos e as Transmissões no Budismo Tibetano](docs/internet-e-transmissoes.md): quais textos são abertos
- [Como a skill funciona por dentro](docs/como-funciona.md): como ela lê a página e monta a pecha
- [A escrita tibetana](docs/escrita-tibetana.md): origem e alfabeto

## A Skill

![Pecha 1 do Sūtra do Coração, a capa, gerada por esta skill: o título tibetano e a tradução em inglês dentro de uma moldura dupla](docs/images/heart-sutra-cover.png)<br>
![Pecha 2 do Sūtra do Coração, só em tibetano, gerada por esta skill: texto tibetano corrido dentro de uma moldura dupla, com o título curto na margem esquerda e o número da pecha na margem direita](docs/images/heart-sutra-pecha-2-tibetan.png)<br>
![Pecha 6 do Sūtra do Coração, gerada por esta skill: cada verso tibetano com a pronúncia fonética e tradução logo abaixo, dentro de uma moldura dupla](docs/images/heart-sutra-pecha-6-three-layers.png)

*A capa, a pecha 2 só em tibetano e a pecha 6 em tibetano, pronúncia fonética e tradução do Sūtra do Coração, geradas por esta skill a partir da página da Lotsawa House [Heart Sūtra (with Extras)](https://www.lotsawahouse.org/words-of-the-buddha/heart-sutra-with-extras), traduzida por Adam Pearcey. Texto sob CC BY-NC 4.0, só para estudo e prática.*

Uma skill para o Claude que diagrama textos litúrgicos tibetanos como pecha para imprimir: duas pechas de 297 × 105 mm em cada folha A4 paisagem, com moldura dupla, numeração em algarismos tibetanos, capa e página de créditos. O texto vem de uma página da [Lotsawa House](https://www.lotsawahouse.org). A pecha pode sair só em tibetano, no formato mais tradicional, ou com pronúncia fonética e tradução, o que é útil para quem está estudando tibetano.

> [!IMPORTANT]
> Só entram textos que a Lotsawa House apresenta **sem exigência** de iniciação ou transmissão. Como toda pecha é preparada com apoio de inteligência artificial, revise cada uma antes de imprimir para o estudo e a prática.

A skill lê as camadas como cada página da Lotsawa House as marca e copia o tibetano exatamente. Ela não redigita nem retraduz nada. A última pecha de cada PDF traz os créditos que a página informa: fonte, tradutor, versão, endereço e licença. Para ver como a skill lê a página e monta a pecha, e por que ela foi desenhada assim, leia [Como a skill funciona por dentro](docs/como-funciona.md).

## Pechas de Exemplo

Três pechas geradas por esta skill, uma para cada forma de montar o texto, prontas para baixar e conhecer.

- [Sūtra do Coração (com Complementos)](library/single-sided/heart-sutra-with-extras.pdf) (*Heart Sūtra (with Extras)*): três camadas, duas linhas finas. Tradução de Adam Pearcey, da [Lotsawa House](https://www.lotsawahouse.org/words-of-the-buddha/heart-sutra-with-extras). Recitação: [vídeo 1](https://youtu.be/-TWtQu79mkk), [vídeo 2](https://youtu.be/gR3aiyZVKWc)
- [Tesouro de Bênçãos](library/single-sided/treasury-blessings-practice-buddha-shakyamuni.pdf) (*Treasury of Blessings*): dois blocos, linha grossa por dentro. Tradução de Rigpa Translations (com referência a versões existentes), da [Lotsawa House](https://www.lotsawahouse.org/tibetan-masters/mipham/treasury-blessings-practice-buddha-shakyamuni). Recitação: [vídeo 1](https://youtu.be/SbU3WiSdFSQ), [vídeo 2](https://youtu.be/z8Kvsq1Wwrk)
- [Sūtra da Vida Ilimitada](library/single-sided/sutra-boundless-life.pdf) (*The Sūtra of Boundless Life*): só tibetano, linha grossa por dentro. Tradução de Adam Pearcey, da [Lotsawa House](https://www.lotsawahouse.org/words-of-the-buddha/sutra-boundless-life). Recitação: [vídeo](https://youtu.be/fiy8z-pr9EY)

Os textos e as traduções estão sob CC BY-NC 4.0, compartilhados aqui sem fins lucrativos, para o estudo e a prática do Dharma.

## Biblioteca de Pechas

A [Biblioteca de Pechas](library/README.pt-BR.md) reúne 108 textos e segue crescendo, sempre com textos que a Lotsawa House publica abertos, sem exigência de iniciação ou transmissão, sob a licença Creative Commons CC BY-NC 4.0.

- **Sūtras**: 6 pechas
- **Dhāraṇīs e Mantras**: 13 pechas
- **Preces aos Mestres**: 10 pechas
- **Leu Dünma**: 8 pechas
- **Preces de Verdade**: 8 pechas
- **Aspirações**: 34 pechas
- **Louvores e Dedicação**: 24 pechas
- **Práticas**: 5 pechas

Como os acervos e os professores tratam os textos e as transmissões na internet está em [A Internet, os Textos e as Transmissões no Budismo Tibetano](docs/internet-e-transmissoes.md).

## Como Gerar a Sua

1. Baixe a skill: [pecha-2026.12.14c.skill](https://github.com/eltonmelo21/pecha/releases/download/v2026.12.14c/pecha-2026.12.14c.skill), a versão atual.
2. No Claude, clique nas suas iniciais e no seu nome, depois em **Settings**. Em **Customize**, clique em **Skills**, depois em **+**, **+ Create skill** e **Upload a skill**, e escolha o arquivo.
3. Peça ao Claude: `Faça uma pecha desta página da Lotsawa House: https://www.lotsawahouse.org/...`

> [!TIP]
> Use o Claude Sonnet ou um modelo maior. Nos testes feitos até agora, o esforço baixo bastou. Em casos mais complexos, um modelo maior, como o Opus, ou um esforço mais alto podem ser necessários. Para falar em vez de digitar, use o ditado: o microfone 🎙️ na caixa de mensagem.

Primeira vez? O guia [Como usar a skill pecha](docs/como-usar.md) mostra cada passo, com o que ligar nas configurações do Claude. Funciona do mesmo jeito no claude.ai e no aplicativo para computador; no celular, instale pelo computador e ela aparece lá também.

Para imprimir em uma face ou em frente e verso, veja [Como Imprimir as Pechas](docs/impressao.md).

## A Escrita Tibetana e a Fonte Google Noto

[![Creating Noto for Google, imagem do Google sobre a criação das fontes Noto](https://www.gstatic.com/images/icons/material/apps/fonts/1x/catalog/v5/noto/creating_noto_for_google_720.png)](https://youtu.be/16_NYHUZ1kM)

*Imagem: Google.*

O texto tibetano sai em Noto Serif Tibetan, da família de fontes [Noto](https://fonts.google.com/noto), do Google, feita para cobrir os sistemas de escrita do mundo. O nome vem de "no tofu", os quadradinhos vazios que aparecem quando falta um caractere.

> [!TIP]
> [Assista ao vídeo do Google](https://youtu.be/16_NYHUZ1kM) sobre a criação da Noto. No tibetano, o designer japonês Toshi Omagari estudou a caligrafia tradicional, e monges revisaram o desenho das letras. Conheça a [Noto Serif Tibetan](https://fonts.google.com/noto/specimen/Noto+Serif+Tibetan) no Google Fonts.

As fontes são abertas: qualquer pessoa pode usá-las, e os arquivos estão no [projeto Noto no GitHub](https://github.com/notofonts/tibetan). Para conhecer mais a própria escrita, leia [A escrita tibetana](docs/escrita-tibetana.md), com a origem e o alfabeto, ou veja [Tibetan script](https://en.wikipedia.org/wiki/Tibetan_script) na Wikipedia.

## Para Tradutores e Instituições

Os ensinamentos budistas dizem que aqueles que traduziram as palavras do Dharma há séculos continuam acumulando grandes méritos até hoje. Foi o trabalho deles que tornou esses ensinamentos acessíveis a outros povos. O mesmo vale para os tradutores de hoje: eles digitalizam e traduzem esses ensinamentos para outros idiomas e os tornam mais acessíveis pelos meios hábeis que a internet permite.

> [!NOTE]
> Pecha é uma iniciativa sem fins lucrativos, e as portas estão abertas para que uma fundação, uma universidade ou outra instituição, com mais recursos de inteligência artificial e mais tempo, continue o trabalho e o leve a mais pessoas.

Espero que esta skill possa apoiar esse trabalho e ajudar a preservar e a transmitir os ensinamentos, principalmente da tradição tibetana, para as gerações futuras. Se você traduz e quer conversar sobre o projeto, as [Discussões](https://github.com/eltonmelo21/pecha/discussions) deste repositório estão abertas. Como essa continuidade poderia acontecer está em [Governança](GOVERNANCE.pt-BR.md). As ideias para as próximas etapas estão em [Ideias para o Futuro](docs/futuro.md). Para conversar, é só abrir uma conversa na categoria [Partnerships](https://github.com/eltonmelo21/pecha/discussions/categories/partnerships) das Discussões deste repositório.

## Licenças e Créditos

| Parte | Licença |
|---|---|
| Código (`SKILL.md`, `scripts/`, `assets/pecha-engine.html`, `references/`) | MIT, veja [`LICENSE.txt`](LICENSE.txt) |
| Fontes Noto (`assets/fonts/`) | SIL Open Font License 1.1 (OFL), veja [`OFL.txt`](assets/fonts/OFL.txt) |
| Pechas de exemplo (`library/`) e a imagem do topo | CC BY-NC 4.0, para uso sem fins comerciais, com atribuição |

A licença CC BY-NC 4.0, que a Lotsawa House usa, permite adaptar os textos para uso sem fins comerciais, com atribuição. É ela que torna estas pechas possíveis.

- Textos e traduções: [Lotsawa House](https://www.lotsawahouse.org) e seus tradutores.
- Fontes: [The Noto Project Authors](https://fonts.google.com/noto).

---

Feito com 🙏 em Osasco, São Paulo, Brasil 🙂
