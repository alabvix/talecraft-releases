# TaleCraft 0.3.0 — build de teste (Windows)

Primeira build pública depois da 0.1.0 build 4. O foco desta versão é a
**escrita dentro do aplicativo**, os **mapas por escala** e o acabamento de uso
diário: configurações de leitura, menu retrátil e proteção contra alterações não
salvas. Por enquanto, o instalador publicado é de **Windows**; **Linux** e
**macOS** entram nas próximas builds.

## Novidades desta versão

- **Escrita de capítulos:** a aba **Escrita** traz um editor rico com negrito,
  itálico, sublinhado, parágrafo, títulos 1 e 2, listas, citação, alinhamento,
  desfazer/refazer e limpar formatação. Tem contador de palavras e caracteres,
  autosave e a opção **Maximizar** para escrever em tela cheia.
- **Mapas por escala:** Mundo, Região, Cidade, Bairro e Prédio/Casa, cada um com
  editor próprio. Posicione localidades, desenhe polígonos, crie ligações
  rotuladas, mova e redimensione formas, use pan/zoom e salve o documento inteiro.
- **Cômodos e portas:** no mapa de Prédio/Casa, cada localidade é um cômodo
  retangular e as portas ficam presas às paredes, com lado, posição e largura.
- **Mapas dentro do livro:** a aba **Mapas** do Worldbuilding consulta os mapas
  em modo somente leitura, com pan e zoom, e o PDF do Mundo inclui os mapas com
  conteúdo.
- **Livro com vários mundos:** associe um ou mais mundos ao livro, consulte as
  entradas na própria página e escolha vários cenários para o mesmo capítulo.
- **Configurações:** cinco níveis de escala de leitura (90% a 140%), aplicados na
  hora, salvos no computador e com opção de restaurar o padrão.
- **Menu retrátil:** recolha o menu lateral para uma faixa de ícones, com tooltips
  e o estado preservado entre a tela inicial e o livro.
- **Alterações protegidas:** o aplicativo avisa antes de sair de uma página,
  trocar de livro, fechar uma modal ou encerrar a janela com alterações pendentes.
- **Criação no livro:** **Novo personagem** e **Novo mundo** criam o registro
  global, associam ao livro e abrem o item criado.
- **Filtro de personagens por livro:** Todos os livros, Sem livro ou um livro
  específico, combinado com a busca.

## Download

O instalador fica no site oficial:

- Página: <https://alabvix.github.io/talecraft-site/download.html>
- Arquivo: `TaleCraft_0.3.0_x64-setup.exe`
- Checksum: `SHA256SUMS.txt` na mesma pasta

| Arquivo | Plataforma | Observação |
| --- | --- | --- |
| `TaleCraft_0.3.0_x64-setup.exe` | Windows 10/11 64 bits | Recomendado; instalador NSIS, sem administrador. |
| `SHA256SUMS.txt` | Windows | Hash SHA-256 para conferir a integridade. |

**Linux e macOS:** em preparação. O aplicativo é o mesmo; os instaladores entram
quando estiverem prontos.

## Instalação no Windows

1. Baixe o `TaleCraft_0.3.0_x64-setup.exe` na página de download.
2. Execute o arquivo.
3. Se o Windows mostrar **“O Windows protegeu o computador”**, clique em
   **Mais informações** e depois em **Executar assim mesmo**. A build ainda não
   tem assinatura digital.
4. Conclua a instalação e abra o **TaleCraft**.

Requisitos: **Windows 10 ou 11, 64 bits**. O instalador cuida do WebView2 quando
necessário.

## O que testar nesta versão

- **Meus Livros:** busca, métricas, cards com os mundos associados e os três temas.
- **Dados do Livro:** as seis abas, incluindo Resumo, Sinopse, Tema, Conflito e
  Voz Narrativa/Tom/Tempo.
- **Personagens do livro:** elenco em cards ou lista paginada, com quantidade e
  números dos capítulos; detalhe inline em quatro abas.
- **Ficha global:** vínculos com livros e a curva de arco por livro.
- **Worldbuilding:** mundos associados, localidades em árvore, entradas, facções e
  a aba **Mapas**.
- **Mapas:** crie mapas nas cinco escalas, arraste localidades, desenhe polígonos,
  edite arestas e nós, crie ligações, teste pan/zoom e o desfazer/refazer. Em
  Prédio/Casa, desenhe cômodos e portas.
- **Capítulos:** quadro de status, arrastar entre colunas, quatro abas do painel,
  vários cenários e a aba **Escrita** com autosave e tela cheia.
- **Configurações:** troque a escala de leitura, feche e reabra o aplicativo; a
  preferência deve continuar.
- **Menu retrátil:** recolha e expanda na tela inicial e no livro; o estado deve
  persistir.
- **Alterações pendentes:** edite um formulário e tente navegar ou fechar a
  janela; o aplicativo deve pedir confirmação.

## Limitações conhecidas

- **Assinatura:** o instalador não é assinado digitalmente; o SmartScreen pode
  exibir um aviso.
- **Plataformas:** somente Windows nesta build. Linux e macOS ainda não têm
  instalador publicado.
- **Exportação em PDF:** exclusiva do Windows (WebView2).
- **Arte de mundo:** não há arte própria; a ficha do mundo mostra o placeholder
  real quando não há imagem cadastrada.

## Onde ficam os dados

Tudo é local. No Windows, o banco fica em:

```text
%APPDATA%\com.talecraft.desktop\talecraft.db
```

Para usar outra pasta, defina `TALECRAFT_DADOS` antes de abrir o aplicativo.

Nenhum dado é enviado para servidores.

## Notas técnicas

- Versão 0.3.0; banco na migração **v26**.
- O texto do capítulo fica em `capitulo.texto` e é gravado por
  `salvar_texto_capitulo`; `salvar_capitulo` não altera o texto.
- O editor usa **Tiptap** com `StarterKit`, `TextAlign`, `CharacterCount` e
  `Placeholder`, carregado sob demanda.
- Mapas usam `mapa`, `mapa_localidade`, `mapa_forma`, `mapa_ligacao` e
  `mapa_porta` (migrações v20 e v21), com validação no domínio.
- 188 testes Rust, `cargo fmt` e Clippy limpos; verificadores RF019, RF020, RF022,
  RF023 e RF024 aprovados.
- Build gerada com `npm run tauri build -- --bundles nsis`.

## Enviar feedback

Anote a versão usada (aparece na barra superior), a plataforma, o que você fez,
o que esperava e o que aconteceu. Se possível, envie uma captura de tela.

Obrigado por testar!
