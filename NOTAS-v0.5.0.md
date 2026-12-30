# TaleCraft 0.5.0 - build de teste (Windows)

Build focada na **exportação do livro** e em melhorias do Worldbuilding, da
seleção de cenários e do quadro de capítulos. O instalador desta versão é de
**Windows**; o pacote **Linux** disponível no site continua sendo a **0.4.0**.
**macOS** segue em preparação.

## Novidades desta versão

- **Exportação do livro:** a seção **Exportar** gera **Planejamento** ou
  **Livro** em **HTML**, **Markdown (.md)**, **Word (.docx)** e **PDF**.
  - **Planejamento:** Dados do Livro e, para cada capítulo, Dados do Capítulo,
    Dados Complementares e Personagens do Capítulo — sem o texto da aba Escrita.
  - **Livro:** título e os capítulos com texto escrito, em ordem numérica, com
    parágrafos, títulos, listas, citações e formatação inline.
- **Mapas e Facções no Worldbuilding do livro:** a aba **Mapas** do livro agora
  lista todos os mapas em cards, com **Novo mapa**, editor e exclusão. A aba
  **Facções** também aparece no mundo do livro, com listagem, **Nova Facção** e
  **Editar**.
- **Nova seleção de cenários:** o listbox virou uma modal responsiva com busca
  por nome, caminho, tipo ou mundo e seleção múltipla. As localidades já
  adicionadas continuam visíveis, marcadas como **Já adicionado**, e os cômodos
  seguem disponíveis.
- **Ordem das localidades:** o seletor de cenário ordena por hierarquia e
  grandeza do tipo — Mundo, Região, Cidade, Bairro, Prédio/Casa e cômodos —,
  com ordem alfabética sem diferenciar caixa ou acentos entre irmãos.
- **Arraste de capítulos:** os capítulos podem ser arrastados livremente entre
  **Esboço**, **Rascunho**, **Revisão** e **Finalizado**, com atualização do
  status ao soltar, fantasma visual, cancelamento por `Esc` e sem perder o
  clique para abrir o painel.
- **Base completa:** continuam os mapas por escala, o Sistema Planetário, a
  escrita de capítulos, os gráficos, os vários mundos por livro, os temas e o
  aviso de alterações não salvas.

## Download

- Página: <https://alabvix.github.io/talecraft-site/download.html>
- **Windows:** `TaleCraft_0.5.0_x64-setup.exe`
  - Tamanho: **2.800.400 bytes** (2,67 MiB)
  - SHA-256:
    `0451f91dddfc1d7a238f4fb0b321ee6e5b41cb8417ad5b55f47f53c2545badbe`
- **Linux:** `TaleCraft_0.4.0_amd64.deb` (build 0.4.0, disponível no site)
  - Tamanho: **3.292.640 bytes** (3,14 MiB)
  - SHA-256:
    `1ef5f22c8b407217cea296750e66f92d2d3fad25d58e63afa8715f6317eb0152`
- Checksum: `SHA256SUMS.txt` na mesma pasta dos instaladores.

| Arquivo | Plataforma | Observação |
| --- | --- | --- |
| `TaleCraft_0.5.0_x64-setup.exe` | Windows 10/11 64 bits | Instalador NSIS, sem administrador. |
| `TaleCraft_0.4.0_amd64.deb` | Linux amd64 | Pacote DEB para Debian/Ubuntu; build 0.4.0. |
| `SHA256SUMS.txt` | Windows/Linux | Hashes SHA-256 para conferir a integridade. |

## Instalação no Windows

1. Baixe o `TaleCraft_0.5.0_x64-setup.exe` na página de download.
2. Execute o arquivo.
3. Se o Windows mostrar **"O Windows protegeu o computador"**, clique em
   **Mais informações** e depois em **Executar assim mesmo**. A build ainda não
   tem assinatura digital.
4. Conclua a instalação e abra o **TaleCraft**.

Requisitos: **Windows 10 ou 11, 64 bits**. O instalador cuida do WebView2 quando
necessário.

## Instalação no Linux

O pacote Linux disponível é a build **0.4.0**:

```bash
sudo apt install ./TaleCraft_0.4.0_amd64.deb
```

A build **0.5.0 para Linux** será publicada em seguida. O pacote é **amd64**,
para distribuições baseadas em **Debian/Ubuntu**. Para conferir a integridade,
rode `sha256sum TaleCraft_0.4.0_amd64.deb`.

## O que testar nesta versão

- **Exportação:** abra um livro, vá em **Exportar**, escolha **Planejamento** e
  **Livro** em HTML, Markdown, DOCX e PDF. Confira que o Planejamento não traz o
  texto escrito e que o Livro traz apenas os capítulos escritos, em ordem.
- **Worldbuilding do livro:** confira os cards de todos os mapas, crie um mapa
  pelo livro, abra o editor e veja a aba **Facções**.
- **Cenários:** abra **Adicionar cenários**, teste a busca, marque mais de uma
  localidade, confira as já adicionadas com o selo **Já adicionado** e a ordem
  por hierarquia/grandeza.
- **Capítulos:** arraste um capítulo entre as quatro colunas, teste cancelar com
  `Esc` e confirme que o status persiste ao reabrir.
- **Regressão:** mapas, Sistema Planetário, escrita, gráficos e alterações não
  salvas continuam funcionando.

## Notas técnicas

- Versão **0.5.0**; banco na migração **v31** (sem migração nova).
- **206 testes Rust**, `cargo fmt` e Clippy limpos.
- `verificar-rf026` **7/7**, `verificar-rf015` **32/32**,
  `verificar-rf017` **32/32**, `verificar-rf018` **18/18**,
  `verificar-rf019` **47/47** e `openspec validate --all` **24/24**.
- DOCX gerado em Office Open XML real, empacotado em ZIP com a crate `zip`.
- PDF gerado pelo WebView2 (`PrintToPdf`), exclusivo do Windows.
- Instalador Windows NSIS gerado com `npm run tauri build -- --bundles nsis`.

## Limitações conhecidas

- Os instaladores não são assinados digitalmente; o SmartScreen pode exibir um
  aviso no Windows.
- A build 0.5.0 publicada é para Windows; Linux permanece na 0.4.0 até a próxima
  publicação.
- macOS ainda não tem instalador publicado.
- A exportação em PDF depende do WebView2 e é exclusiva do Windows; HTML,
  Markdown e DOCX funcionam nas demais plataformas.
- A arte de mundo continua opcional; sem imagem, a ficha mostra o placeholder
  real.
