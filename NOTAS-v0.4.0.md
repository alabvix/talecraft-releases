# TaleCraft 0.4.0 - build de teste (Windows e Linux)

Build focada no **Sistema Planetário** dos Mapas do Mundo e no novo gênero
**Ficção Histórica**. Os instaladores publicados são de **Windows** e **Linux**;
**macOS** continua em preparação.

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
- **Windows:** `TaleCraft_0.4.0_x64-setup.exe`
  - Tamanho: **2.730.672 bytes** (2,60 MiB)
  - SHA-256:
    `1a471de13b6f5c453195fb88a007261cb3191ad142f2bfa73846dea64c5c5678`
- **Linux:** `TaleCraft_0.4.0_amd64.deb`
  - Tamanho: **3.292.640 bytes** (3,14 MiB)
  - SHA-256:
    `1ef5f22c8b407217cea296750e66f92d2d3fad25d58e63afa8715f6317eb0152`
- Checksum: `SHA256SUMS.txt` na mesma pasta dos instaladores.

| Arquivo | Plataforma | Observação |
| --- | --- | --- |
| `TaleCraft_0.4.0_x64-setup.exe` | Windows 10/11 64 bits | Instalador NSIS, sem administrador. |
| `TaleCraft_0.4.0_amd64.deb` | Linux amd64 | Pacote DEB para Debian/Ubuntu. |
| `SHA256SUMS.txt` | Windows/Linux | Hashes SHA-256 para conferir a integridade. |

## Instalação no Windows

1. Baixe o `TaleCraft_0.4.0_x64-setup.exe` na página de download.
2. Execute o arquivo.
3. Se o Windows mostrar **"O Windows protegeu o computador"**, clique em
   **Mais informações** e depois em **Executar assim mesmo**. A build ainda não
   tem assinatura digital.
4. Conclua a instalação e abra o **TaleCraft**.

Requisitos: **Windows 10 ou 11, 64 bits**. O instalador cuida do WebView2 quando
necessário.

## Instalação no Linux

1. Baixe o `TaleCraft_0.4.0_amd64.deb` na página de download.
2. Instale pelo gerenciador de pacotes ou pelo terminal:

   ```bash
   sudo apt install ./TaleCraft_0.4.0_amd64.deb
   ```

3. Abra o **TaleCraft** pelo menu de aplicativos.

O pacote é **amd64**, para distribuições baseadas em **Debian/Ubuntu**. O `apt`
resolve as dependências do WebKitGTK quando necessário. Para conferir a
integridade, rode `sha256sum TaleCraft_0.4.0_amd64.deb`.

## O que testar nesta versão

- **Sistema Planetário:** crie um mapa, escolha o fundo Negro ou Branco, crie
  corpos pela paleta, troque as quatro variantes de cada tipo, arraste corpos,
  redimensione, edite o nome e confira a árvore com o **Sistema Estelar**.
- **Ficção Histórica:** crie ou edite um livro, confira os sete gêneros em ordem
  alfabética, selecione **Ficção Histórica** e marque os onze subgêneros.
- **Linux:** instale o `.deb` em uma máquina Debian/Ubuntu, abra pelo menu de
  aplicativos e confira se o banco local e os mapas funcionam como no Windows.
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
- Instalador Windows NSIS gerado com `npm run tauri build -- --bundles nsis`.
- Pacote Linux DEB `amd64` (`TaleCraft_0.4.0_amd64.deb`).

## Limitações conhecidas

- Os instaladores não são assinados digitalmente; o SmartScreen pode exibir um
  aviso no Windows.
- Windows e Linux nesta build. macOS ainda não tem instalador publicado.
- A exportação em PDF depende do WebView2 e é exclusiva do Windows.
- A arte de mundo continua opcional; sem imagem, a ficha mostra o placeholder
  real.
