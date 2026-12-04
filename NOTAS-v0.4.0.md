# TaleCraft 0.4.0 - build de teste (Windows)

Build focada no **Sistema Planetário** dos Mapas do Mundo e no novo gênero
**Ficção Histórica**. O instalador publicado é de **Windows**; **Linux** e
**macOS** continuam em preparação.

## Novidades desta versão

- **Sistema Planetário:** nova escala dos Mapas do Mundo, com fundos **Negro**
  (padrão) e **Branco**, órbitas concêntricas, dez tipos de corpo celeste e
  quatro variantes fixas de desenho para estrelas, planetas, luas, asteroides,
  estações, anomalias, buracos negros e nuvens de poeira.
- **Sistema Estelar na árvore:** o mapa cria um nó interno **Sistema Estelar**
  filho do mundo e mantém os corpos como filhos. Um mundo pode ter vários
  sistemas, e corpos arrastados para o mapa são reparentados ao sistema.
- **Desenho e edição do Sistema:** nomes completos com quebra de linha,
  redimensionamento proporcional entre 40 e 400, painel de **Descrição** somente
  leitura, auto-save a cada 10 segundos e seleção de fundo Negro/Branco.
- **Ficção Histórica:** novo gênero principal do livro, com onze subgêneros:
  **Adulto**, **Gótico**, **Aventura**, **Fantasia**, **Gore**, **Sobrenatural**,
  **Noir**, **Comédia**, **Político**, **Militar** e **Distopia**.
- **Listbox de gêneros em ordem alfabética:** Aventura, Fantasia, Ficção
  Científica, Ficção Histórica, Suspense, Terror e Thriller.
- **Mapas por escala:** além do Sistema Planetário, continuam as escalas Mundo,
  Região, Cidade, Bairro e Prédio/Casa, com plantas, polígonos, ligações,
  cômodos e portas.
- **Escrita, livro e uso diário:** editor rico nos capítulos, livro com vários
  mundos, escala de leitura, menu retrátil e proteção contra alterações não
  salvas.

## Download

- Página: <https://alabvix.github.io/talecraft-site/download.html>
- Arquivo: `TaleCraft_0.4.0_x64-setup.exe`
- Tamanho: **2.730.672 bytes** (2,60 MiB)
- SHA-256:
  `1a471de13b6f5c453195fb88a007261cb3191ad142f2bfa73846dea64c5c5678`
- Checksum: `SHA256SUMS.txt` na mesma pasta do instalador.

| Arquivo | Plataforma | Observação |
| --- | --- | --- |
| `TaleCraft_0.4.0_x64-setup.exe` | Windows 10/11 64 bits | Recomendado; instalador NSIS, sem administrador. |
| `SHA256SUMS.txt` | Windows | Hash SHA-256 para conferir a integridade. |

## Instalação no Windows

1. Baixe o `TaleCraft_0.4.0_x64-setup.exe` na página de download.
2. Execute o arquivo.
3. Se o Windows mostrar **"O Windows protegeu o computador"**, clique em
   **Mais informações** e depois em **Executar assim mesmo**. A build ainda não
   tem assinatura digital.
4. Conclua a instalação e abra o **TaleCraft**.

Requisitos: **Windows 10 ou 11, 64 bits**. O instalador cuida do WebView2 quando
necessário.

## O que testar nesta versão

- **Sistema Planetário:** crie um mapa, escolha o fundo Negro ou Branco, crie
  corpos pela paleta, troque as quatro variantes de cada tipo, arraste corpos,
  redimensione, edite o nome e confira a árvore com o **Sistema Estelar**.
- **Ficção Histórica:** crie ou edite um livro, confira os sete gêneros em ordem
  alfabética, selecione **Ficção Histórica** e marque os onze subgêneros.
- **Mapas tradicionais:** as cinco escalas, polígonos, ligações, cômodos e
  portas continuam funcionando.
- **Livro e PDF:** abra a aba **Mapas** do Worldbuilding e confira o PDF do
  Mundo com os mapas que têm conteúdo.
- **Uso diário:** editor de capítulos, escala de leitura, menu retrátil e aviso
  de alterações não salvas.
- **Período da história:** **De** e **Até** só aceitam dígitos. Livros antigos
  com texto livre não são alterados sozinhos; abra **Dados do Livro**, use
  **Usar <dígitos>** ou **Limpar** quando puder. O valor antigo aparece
  sinalizado e o **Salvar** o preserva com um aviso.

## Notas técnicas

- Versão **0.4.0**; banco na migração **v31**.
- A migração **v31** recria `livro` e `livro_subgenero` para aceitar **Ficção
  Histórica**, **Aventura** e **Fantasia**, preservando `tipo_narrativa`,
  subgêneros, elenco, capítulos, humor e vínculos com mundos.
- O Sistema Planetário usa as migrações **v27 a v30**, com `localidade.variante`,
  tipo **Sistema Estelar** e fundos Negro/Branco.
- **201 testes Rust**, `cargo fmt` e Clippy limpos.
- `verificar-rf011` **44/44** e `verificar-rf025` **22/22**.
- Instalador NSIS gerado com `npm run tauri build -- --bundles nsis`.

## Limitações conhecidas

- O instalador não é assinado digitalmente; o SmartScreen pode exibir um aviso.
- Apenas Windows nesta build. Linux e macOS ainda não têm instalador publicado.
- A exportação em PDF depende do WebView2 e é exclusiva do Windows.
- A arte de mundo continua opcional; sem imagem, a ficha mostra o placeholder
  real.
