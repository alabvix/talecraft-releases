# TaleCraft — builds de teste

Este repositório guarda o histórico e as notas das builds de teste do
**TaleCraft**, um app desktop de planejamento de livros de ficção científica,
fantasia e terror. A partir da **0.3.0**, o instalador público fica no site
oficial; as releases antigas continuam aqui como histórico.

## Baixar

- **Página de download:** <https://alabvix.github.io/talecraft-site/download.html>
- **Arquivo:** `TaleCraft_0.4.0_x64-setup.exe` (Windows 10/11, 64 bits)
- **Checksum:** `SHA256SUMS.txt` na mesma pasta

A versão **0.4.0** traz o **Sistema Planetário** nos mapas, com fundos Negro e
Branco, corpos celestes e variantes, além do gênero **Ficção Histórica** com
onze subgêneros. Continuam presentes a escrita de capítulos com editor rico, os
mapas por escala (incluindo cômodos e portas), o livro com vários mundos, as
configurações de leitura, o menu retrátil e a proteção contra alterações não
salvas. Por enquanto, o instalador publicado é **somente para Windows**; Linux e
macOS entram nas próximas builds.

O histórico das builds, com a base dos posts do Substack, fica em
[CHANGELOG.md](CHANGELOG.md). As notas completas desta versão estão em
[NOTAS-v0.4.0.md](NOTAS-v0.4.0.md).

## Instalar no Windows

1. Baixe o `TaleCraft_0.4.0_x64-setup.exe`.
2. Execute o arquivo.
3. Se o Windows mostrar **“O Windows protegeu o computador”**, clique em
   **Mais informações** e depois em **Executar assim mesmo**. O aviso aparece
   porque a build de teste ainda não tem assinatura digital.
4. Conclua a instalação e abra o **TaleCraft**.

Requisitos: **Windows 10 ou 11, 64 bits**. O instalador cuida do WebView2
quando necessário.

## Onde ficam os dados

Tudo é local. O banco fica em:

```text
Windows: %APPDATA%\com.talecraft.desktop\talecraft.db
```

Para usar outra pasta, defina `TALECRAFT_DADOS` antes de abrir o aplicativo.
Nenhum dado é enviado para servidores.

## O que testar na 0.4.0

- **Sistema Planetário:** a sexta escala dos mapas, com fundos Negro/Branco,
  órbitas, dez tipos de corpo celeste, variantes de desenho e o Sistema Estelar
  na árvore.
- **Ficção Histórica:** o sétimo gênero, com onze subgêneros, e a ordem
  alfabética do listbox de gêneros.
- **Livros:** Meus Livros, dados gerais, abas Resumo, Sinopse, Tema, Conflito e
  Voz Narrativa/Tom/Tempo.
- **Personagens do livro:** elenco em cards ou lista paginada, com a quantidade
  e os números dos capítulos de cada personagem. O detalhe abre abaixo da grade
  em quatro abas: **Dados Globais do Personagem**, **Personagem no Livro**,
  **Gráfico de Evolução** e **Eventos**.
- **Ficha global:** vínculos com livros, contagem real de livros e a **Curva de
  arco em cada livro**.
- **Worldbuilding:** mundos associados, localidades em árvore, entradas, facções e
  a aba **Mapas**.
- **Mapas:** as seis escalas, polígonos, ligações, pan/zoom, desfazer/refazer,
  cômodos e portas.
- **Capítulos:** quadro de status, arrastar entre colunas, quatro abas, vários
  cenários e a aba **Escrita** com autosave e tela cheia.
- **Configurações, menu retrátil e alterações pendentes.**

## Limitações conhecidas

- **Assinatura:** o instalador não é assinado digitalmente; o SmartScreen pode
  exibir um aviso.
- **Plataformas:** somente Windows nesta build. Linux e macOS ainda não têm
  instalador publicado.
- **Exportação em PDF:** exclusiva do Windows (WebView2).
- **Arte de mundo:** não há arte própria; a ficha do mundo mostra o placeholder
  real quando não há imagem cadastrada.

## Enviar feedback

Anote a versão usada (aparece na barra superior), a plataforma, o que você fez,
o que esperava e o que aconteceu. Se possível, envie uma captura de tela.

Obrigado por testar!
