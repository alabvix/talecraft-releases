# Changelog — TaleCraft

Histórico das builds de teste do TaleCraft, uma seção por versão/build.

> **Como usar:** a seção da build mais recente é a base do **post do Substack** e
> das **notas da release**. Ela está escrita em linguagem de produto (o que o
> escritor ganha), com uma lista curta de destaques para abrir o post e uma seção
> técnica para as notas. Ao publicar a build, troque **não publicado** por
> **publicado em \<data\>** e acrescente os links dos instaladores.
>
> As builds 1 a 3 foram resumidas a partir de `NOTAS-v0.1.0-build.3.md`, do
> `README.md` e do post da build 2; os detalhes completos estão nesses arquivos.

---

## 0.5.0 - publicado em 30/12/2026 (Windows; Linux permanece na 0.4.0)

**Foco:** a **exportação do livro** em HTML, Markdown, DOCX e PDF e melhorias no
Worldbuilding, na seleção de cenários e no quadro de capítulos. O instalador
continua no site:
<https://alabvix.github.io/talecraft-site/download.html>.

### Destaques para o post

1. **O livro saiu do aplicativo.** Exporte o **Planejamento** (dados do livro e
   de cada capítulo, sem a escrita) ou o **Livro** (título e capítulos escritos)
   em HTML, Markdown, DOCX e PDF.
2. **Worldbuilding do livro mais completo.** A aba **Mapas** agora lista todos os
   mapas em cards, com **Novo mapa** e editor, e a aba **Facções** apareceu no
   mundo do livro.
3. **Escolher cenário ficou mais fácil.** Uma modal responsiva com busca e
   seleção múltipla substituiu o listbox; as localidades já adicionadas continuam
   visíveis com o selo **Já adicionado**.
4. **Capítulos mais fluidos.** Arraste os capítulos livremente entre Esboço,
   Rascunho, Revisão e Finalizado; o status é atualizado ao soltar.

### Exportação do livro

- **Planejamento:** Dados do Livro, Dados do Capítulo, Dados Complementares e
  Personagens do Capítulo — sem o texto da aba Escrita.
- **Livro:** título e capítulos escritos, em ordem numérica, com parágrafos,
  títulos, listas, citações e formatação inline.
- Formatos: **HTML**, **Markdown (.md)**, **Word (.docx)** e **PDF**.
- DOCX em Office Open XML real, empacotado em ZIP; PDF pelo WebView2 no Windows.
- Campos vazios omitidos e capítulos sem escrita ignorados no Livro.

### Worldbuilding, cenários e capítulos

- **Mapas no livro:** cards com todos os mapas, **Novo mapa**, editor e exclusão,
  com guarda de alterações pendentes ao trocar de categoria ou mundo.
- **Facções no livro:** listagem, **Nova Facção** e **Editar** no mundo da aba.
- **Seleção de cenários:** modal com busca por nome, caminho, tipo ou mundo,
  seleção múltipla e ordem de inclusão; localidades já adicionadas ficam
  desabilitadas e visíveis.
- **Ordem das localidades:** hierarquia e grandeza do tipo (Mundo, Região,
  Cidade, Bairro, Prédio/Casa e cômodos), com ordem alfabética entre irmãos.
- **Arraste de capítulos:** por ponteiro, com fantasma visual, destaque da coluna
  e cancelamento por `Esc`.

### Notas técnicas

- Versão **0.5.0**; banco na **v31**, sem migração nova.
- **206 testes Rust**; `verificar-rf026` **7/7**, `verificar-rf015` **32/32**,
  `verificar-rf017` **32/32**, `verificar-rf018` **18/18**,
  `verificar-rf019` **47/47** e `openspec validate --all` **24/24**.
- Instalador Windows NSIS: `TaleCraft_0.5.0_x64-setup.exe` (2.800.400 bytes).
- O pacote Linux disponível continua sendo `TaleCraft_0.4.0_amd64.deb`; a build
  0.5.0 para Linux será publicada em seguida.

---

## 0.4.0 - publicado em 03/12/2026 (Windows e Linux; macOS em preparação)

**Foco:** o **Sistema Planetário** dos Mapas do Mundo e o novo gênero
**Ficção Histórica**. O instalador continua no site:
<https://alabvix.github.io/talecraft-site/download.html>.

### Destaques para o post

1. **O mundo agora chega ao espaço.** O Sistema Planetário é a sexta escala dos
   mapas, com fundos Negro e Branco, órbitas, dez tipos de corpo celeste e
   variantes de desenho.
2. **As estrelas e os planetas entram na árvore.** Cada mapa cria um **Sistema
   Estelar**, e os corpos ficam organizados como filhos dele.
3. **O livro ganhou Ficção Histórica.** O sétimo gênero chega com onze
   subgêneros, e o listbox de gêneros fica em ordem alfabética.
4. **A cartografia continua completa.** As escalas Mundo, Região, Cidade,
   Bairro e Prédio/Casa seguem com plantas, polígonos, ligações, cômodos e portas.

### Sistema Planetário

- Fundos **Negro** (padrão) e **Branco**, com órbitas concêntricas centralizadas
  na estrela.
- Dez tipos de corpo celeste: **Estrela**, **Planeta Habitável**, **Planeta
  Inóspito**, **Lua**, **Asteroide**, **Agrupamento de Asteroides**, **Estação
  Espacial**, **Anomalia Cósmica**, **Buraco Negro** e **Nuvem de Poeira**.
- Quatro variantes fixas de desenho para cada tipo, escolhidas numa grade visual.
- O mapa cria um nó **Sistema Estelar** filho do mundo e ancora os corpos nele;
  um mundo pode ter vários sistemas.
- Nome completo com quebra de linha, redimensionamento proporcional (40 a 400),
  painel de **Descrição** somente leitura e auto-save a cada 10 segundos.

### Ficção Histórica

- Novo gênero principal com onze subgêneros: **Adulto**, **Gótico**,
  **Aventura**, **Fantasia**, **Gore**, **Sobrenatural**, **Noir**, **Comédia**,
  **Político**, **Militar** e **Distopia**.
- Listbox de gêneros em ordem alfabética: Aventura, Fantasia, Ficção Científica,
  Ficção Histórica, Suspense, Terror e Thriller.
- A migração **v31** preserva `tipo_narrativa`, subgêneros, elenco, capítulos,
  humor e vínculos com mundos.

### Notas técnicas

- Versão **0.4.0**; banco na migração **v31**.
- Sistema Planetário nas migrações **v27 a v30**; gênero Ficção Histórica na
  **v31**.
- **201 testes Rust**, `cargo fmt` e Clippy limpos.
- `verificar-rf011` **44/44** e `verificar-rf025` **22/22**.
- Instalador Windows NSIS com **2.730.672 bytes** (2,60 MiB).
  SHA-256: `1a471de13b6f5c453195fb88a007261cb3191ad142f2bfa73846dea64c5c5678`.
- Pacote Linux DEB `amd64` com **3.292.640 bytes** (3,14 MiB).
  SHA-256: `1ef5f22c8b407217cea296750e66f92d2d3fad25d58e63afa8715f6317eb0152`.

### Download

- Windows: `TaleCraft_0.4.0_x64-setup.exe`.
- Linux: `TaleCraft_0.4.0_amd64.deb`.
- Página: <https://alabvix.github.io/talecraft-site/download.html>.
- `SHA256SUMS.txt` na mesma pasta.
- macOS: em preparação.

---

## 0.3.0 - publicado em 29/11/2026 (Windows; Linux e macOS em preparação)

**Foco:** a **escrita dentro do aplicativo**, os **mapas por escala** e o
acabamento de uso diário. Esta build reúne tudo o que veio depois da 0.1.0
build 4. O instalador fica no site:
<https://alabvix.github.io/talecraft-site/download.html>.

### Destaques para o post

1. **O capítulo agora é escrito no TaleCraft.** A aba **Escrita** tem editor
   rico, contador de palavras, autosave e uma tela cheia para focar.
2. **O mundo ganhou mapas de verdade.** Mundo, Região, Cidade, Bairro e
   Prédio/Casa, com plantas, polígonos, ligações, cômodos e portas.
3. **Cada livro pode ter vários mundos.** As localidades entram no cenário dos
   capítulos e o mesmo capítulo aceita mais de um cenário.
4. **O aplicativo ficou mais confortável.** Escala de leitura, menu retrátil e
   aviso antes de sair com alterações não salvas.

### Escrita de capítulos

- Editor rico com negrito, itálico, sublinhado, parágrafo, títulos 1 e 2,
  listas, citação, alinhamento, desfazer/refazer e limpar formatação.
- Contador de palavras e caracteres, estado **Salvando… / Salvo / Falha ao
  salvar** e autosave.
- **Maximizar** abre o editor em tela cheia; o botão de sair ou `Esc` retornam.
- O texto é gravado separadamente dos metadados do capítulo.

### Mapas

- Cinco escalas com editor próprio e cinco fundos.
- Localidades arrastáveis, criação pelo canvas, polígonos com edição de arestas
  e nós, ligações rotuladas, apagar, desfazer/refazer, pan e zoom.
- Em **Cidade** e **Bairro**, plantas de ruas e quadras; em **Prédio/Casa**,
  cômodos retangulares e portas presas às paredes.
- A aba **Mapas** do livro consulta os mapas em modo somente leitura; o PDF do
  Mundo inclui os mapas com conteúdo.

### Livro, personagens e uso diário

- Um ou mais mundos por livro, com entradas e localidades na página do livro.
- Vários cenários por capítulo, com caminho completo e ordem de inclusão.
- **Novo personagem** e **Novo mundo** criam e associam direto no livro.
- Filtro de personagens por livro, **Sem livro** ou **Todos**.
- **Configurações** com cinco níveis de escala de leitura.
- **Menu lateral retrátil**, com o estado preservado.
- Guarda de alterações pendentes em formulários, modais, navegação e fechamento.

### Notas técnicas

- Versão **0.3.0**; banco na migração **v26**.
- `capitulo.texto` (HTML) e `salvar_texto_capitulo`; o editor Tiptap é carregado
  sob demanda.
- Mapas em `mapa`, `mapa_localidade`, `mapa_forma`, `mapa_ligacao` e
  `mapa_porta`.
- **188 testes Rust**, `cargo fmt` e Clippy limpos; verificadores RF019, RF020,
  RF022, RF023 e RF024 aprovados.
- Instalador NSIS gerado com `npm run tauri build -- --bundles nsis`.

### Download

- Windows: `TaleCraft_0.3.0_x64-setup.exe` em
  <https://alabvix.github.io/talecraft-site/download.html>.
- `SHA256SUMS.txt` na mesma pasta.
- Linux e macOS: em preparação.

---

## 0.1.0 build 4 — publicado em 24/11/2026 (Windows; Linux e macOS em preparação)

**Foco:** o **mundo do livro**, as **localidades**, os **mapas do mundo** e o
**painel de capítulos**. Por enquanto, os instaladores publicados são de
**Windows**; **Linux** e **macOS** entram nesta mesma release quando estiverem
prontos.

### Destaques para o post

1. **Cada livro agora tem um ou mais mundos.** O escritor associa os mundos
   globais ao livro e consulta as entradas na própria página do livro.
2. **As localidades viraram um mapa do cenário.** Cada uma tem imagem, tipo e
   pode ficar dentro de outra, formando árvores como Cidade › Bairro › Casa ›
   Quarto.
3. **O mundo ganhou mapas por escala.** Mundo, Região, Cidade, Bairro e
   Prédio/Casa têm editor próprio, com cômodos, portas e plantas.
4. **O capítulo ficou mais organizado.** A nova aba **Dados Complementares**
   separa Foreshadowing, Plot Twist, Cliffhanger, Punch e K.O, e o cenário aceita
   vários lugares no mesmo capítulo.

### Livro e mundo

- **Worldbuilding do livro:** a seção deixa de ser uma tela informativa e passa a
  ter uma aba por mundo associado, na ordem de associação, com o resumo do mundo
  e as seis categorias de entradas (Localidades, Raças e Povos, Artefatos, Armas,
  Eventos e Sistemas).
- **Um ou mais mundos por livro:** antes o produto previa um único mundo;
  agora o livro pode se passar em vários, e o mesmo mundo pode servir a vários
  livros.
- **Associar mundos:** grade paginada com busca, seleção múltipla e selo **Já
  associado**; remover um mundo do livro limpa, com aviso, os cenários dos
  capítulos que usavam localidades dele.
- **Criar entradas pelo livro:** a categoria do mundo aceita **Nova entrada**
  direto na seção do livro, sem sair para o nível raiz.
- **Cenário dos capítulos:** o campo **Cenário Worldbuilding** lista as
  localidades de todos os mundos do livro, agrupadas por mundo, com **caminho
  completo** e **vários cenários** por capítulo.
- **Métricas reais:** **Entradas de worldbuilding** no Painel do Livro e nos
  cards de Meus Livros refletem os mundos associados.
- **Mundos no nível raiz:** os cards e a lista mostram os livros que usam cada
  mundo; o painel **Vínculos com livros** mostra a contagem e leva à aba
  **Livros**, com os títulos clicáveis.

### Localidades

- **Imagem da localidade:** JPG, PNG ou WEBP até **4 MB**, com miniatura na
  árvore e prévia na janela de edição.
- **Tipo da Localidade:** lista fechada com **49 tipos**, em ordem alfabética,
  além de **Não definido**.
- **Hierarquia:** uma localidade pode ficar dentro de outra e conter várias, em
  qualquer nível (Cidade → Bairro → Casa → Quarto; Taverna dentro de Cidade;
  Cômodo dentro de Casa), sem ciclos.
- **Árvore navegável:** a aba **Localidades** mostra a árvore com miniatura,
  nome, tipo, contador de sublocalidades e expandir/recolher, paginada de **20
  em 20** sem cortar uma subárvore entre páginas.
- **Raiz do mundo:** cada mundo tem uma localidade raiz do tipo **Mundo**, fixa
  no topo e fora dos mapas, do cenário e do PDF.
- **Ícone sem imagem:** quando a localidade não tem imagem, a árvore mostra o
  ícone do Tipo no estilo do Tipo do Mundo.
- **No PDF do mundo:** o documento mostra o **Tipo** de cada localidade.

### Mapas do Mundo

- **Mapas por escala:** vários mapas por mundo em **Mundo**, **Região**,
  **Cidade**, **Bairro** e **Prédio/Casa**, com âncora opcional e cinco fundos
  (Papel, Grade, Hex, Blueprint e Topográfico).
- **Editor:** posiciona localidades (arrastar ou criar pelo canvas), desenha
  polígonos, cria ligações rotuladas, apaga, desfaz/refaz e navega com pan/zoom.
- **Edição de polígono:** move a forma pelo interior, redimensiona pelas
  arestas e ajusta um vértice pelo nó.
- **Prédio/Casa:** a localidade vira um **cômodo retangular** movido e
  redimensionado por oito alças; a ferramenta **Porta** substitui
  Polígono/Ligação e as portas acompanham as paredes.
- **Plantas e filtros:** Cidade e Bairro usam plantas; todas as escalas filtram
  os tipos de localidade permitidos.
- **Localidade presa ao mapa:** só **Mundo** e **Região** compartilham
  localidades entre si; as demais ficam exclusivas do mapa.
- **No livro e no PDF:** a aba **Mapas** da seção Worldbuilding do livro lê os
  mapas e o **PDF do Mundo** ganha a seção **Mapas**.

### Capítulos

- **Dados Complementares:** a segunda aba reúne Foreshadowing, Plot Twist,
  Cliffhanger, Punch e K.O, com o K.O ao lado do Punch e o mesmo **Salvar**.
- **Vários cenários:** o campo **Cenário Worldbuilding** permite adicionar e
  remover localidades, mantendo a lista na ordem de inclusão.
- **Remoção de mundo:** ao desassociar um mundo, todos os cenários dele saem dos
  capítulos e os cenários dos outros mundos permanecem.
- **Correção do cenário:** a migração **v23** corrigiu a FK do capítulo que
  apontava para `localidade_antiga` e causava o erro `no such table` ao gravar
  o capítulo.

### Correções e polimento

- O Tab Panel da seção Worldbuilding do livro recuperou o fundo e a borda das
  outras abas do aplicativo.
- A árvore de localidades mantém os controles de página visíveis mesmo quando há
  uma única página.
- Ajustes de contagem, vínculos e carregamento nas telas de mundos e do livro.

### Por dentro (notas técnicas)

- Migrações **v17** (`livro_mundo`), **v18** (tipo, imagem e pai), **v19**
  (CHECK dos 49 tipos), **v20** (`mapa`, `mapa_localidade`, `mapa_forma` e
  `mapa_ligacao`), **v21** (`largura`/`altura` e `mapa_porta`), **v22** (raiz do
  mundo), **v23** (correção da FK do cenário) e **v24**
  (`capitulo_cenario`).
- **70 comandos Tauri**, **183 testes Rust**, `cargo fmt` e Clippy limpos.
- Verificadores: RF015 **31/31**, RF017 **28/28**, RF018 **17/17** e RF019
  **43/43**, com regressão dos requisitos anteriores.
- Commits finais: `558b17e` (app, dados complementares e cenários) e `0443f89`
  (specs, arquivamento). A rodada anterior de mapas ficou em `4224fa3` (app) e
  `d36e3f3` (specs).

### O que testar nesta build

- Associar dois mundos ao mesmo livro e alternar entre as abas.
- Criar uma cidade, um bairro dentro dela, uma casa dentro do bairro e um quarto
  dentro da casa; conferir a árvore, as miniaturas e as páginas.
- Criar mapas de **Mundo**, **Região**, **Cidade**, **Bairro** e **Prédio/Casa**;
  arrastar localidades, desenhar polígonos, mover/redimensionar e criar portas.
- Conferir os mapas na aba **Mapas** do livro e no PDF do Mundo.
- Abrir um capítulo, usar a aba **Dados Complementares** e salvar/reabrir.
- Adicionar dois cenários ao mesmo capítulo, remover um e conferir a ordem.
- Remover um mundo do livro e verificar que só os cenários dele saem.

**Download:** [release v0.1.0-build.4](../../releases/tag/v0.1.0-build.4).
Nesta primeira publicação, somente os instaladores de **Windows**.

Detalhes em `NOTAS-v0.1.0-build.4.md`.

---

## 0.1.0 build 3 — publicado em 02/11/2026

**Foco:** elenco do livro, painel de capítulos e gráficos.

- **Personagens do livro:** cards/lista paginada com **Qtd Capítulos** e os
  números dos capítulos de cada personagem.
- **Detalhe inline do personagem:** abaixo da grade, com quatro abas — **Dados
  Globais do Personagem**, **Personagem no Livro**, **Gráfico de Evolução** e
  **Eventos**.
- **Aba Eventos:** capítulo, tipo de evento e motivo, com paginação e sem os
  eventos neutros.
- **Ficha global:** vínculos com livros, contagem real e a **Curva de arco em
  cada livro**.
- **Capítulos:** painel em **Dados do Capítulo** e **Personagens do Capítulo**,
  com **Motivo do Tipo**, **Meta**, **Cenário Descritivo**, miniatura do
  retrato, **Nome - Papel** e as ajudas de Evento/Tipo de Evento.
- **Gráficos no Painel do Livro:** a **Curva de Progressão por Capítulo** abaixo
  dos módulos.
- Correções de vínculo, contagens do painel e cálculo dos gráficos.

Detalhes em `NOTAS-v0.1.0-build.3.md`.

---

## 0.1.0 build 2 — publicado

**Foco:** Linux e macOS.

- **Linux (amd64):** AppImage portátil e pacote `.deb`.
- **macOS:** `.dmg` universal (Intel e Apple Silicon).
- **Windows:** os mesmos instaladores da build 1.
- Conteúdo funcional igual ao da build 1: Meus Livros com as abas Resumo,
  Sinopse, Tema, Conflito e Voz Narrativa; elenco de personagens com papéis e
  vínculos; quadro de capítulos; gráficos de progressão e evolução.

---

## 0.1.0 build 1 — publicado

Primeira build de teste, para **Windows**.

- Meus Livros com as abas **Resumo**, **Sinopse**, **Tema**, **Conflito** e
  **Voz Narrativa/Tom/Tempo**.
- Elenco de personagens do livro, com papéis e vínculos.
- Quadro de capítulos com **Esboço**, **Rascunho**, **Revisão** e **Finalizado**.
- Gráficos de **Curva de Progressão por Capítulo** e **Evolução de Personagem**.
- Temas, splash, biblioteca de personagens, mundos, entradas e facções.
