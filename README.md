# TaleCraft — builds de teste

Este repositório guarda o histórico e as notas das builds de teste do
**TaleCraft**, um app desktop de planejamento de livros de ficção científica,
fantasia e terror. A partir da **0.3.0**, o instalador público fica no site
oficial; as releases antigas continuam aqui como histórico.

## Baixar

- **Página de download:** <https://alabvix.github.io/talecraft-site/download.html>
- **Windows:** `TaleCraft_0.5.0_x64-setup.exe` (Windows 10/11, 64 bits)
- **Linux:** `TaleCraft_0.4.0_amd64.deb` (amd64, Debian/Ubuntu; build 0.4.0)
- **Checksum:** `SHA256SUMS.txt` na mesma pasta

A versão **0.5.0** traz a **exportação do livro** em HTML, Markdown, DOCX e PDF:
**Planejamento** (dados do livro e de cada capítulo, sem a escrita) ou **Livro**
(título e capítulos escritos). O Worldbuilding do livro ganhou **Mapas** em
cards com editor e a aba **Facções**; a seleção de cenários virou uma modal com
busca e múltipla escolha; e os capítulos podem ser arrastados entre as colunas
de planejamento. Continuam presentes os mapas por escala, o Sistema Planetário,
a escrita de capítulos, os gráficos, os vários mundos por livro, as
configurações de leitura, o menu retrátil e a proteção contra alterações não
salvas. O instalador 0.5.0 é de **Windows**; o pacote **Linux** disponível é a
**0.4.0**, e **macOS** entra numa próxima build.

O histórico das builds, com a base dos posts do Substack, fica em
[CHANGELOG.md](CHANGELOG.md). As notas completas desta versão estão em
[NOTAS-v0.5.0.md](NOTAS-v0.5.0.md).

## Instalar no Windows

1. Baixe o `TaleCraft_0.5.0_x64-setup.exe`.
2. Execute o arquivo.
3. Se o Windows mostrar **“O Windows protegeu o computador”**, clique em
   **Mais informações** e depois em **Executar assim mesmo**. O aviso aparece
   porque a build de teste ainda não tem assinatura digital.
4. Conclua a instalação e abra o **TaleCraft**.

Requisitos: **Windows 10 ou 11, 64 bits**. O instalador cuida do WebView2
quando necessário.

## Instalar no Linux

O pacote Linux disponível é a build **0.4.0**; a 0.5.0 para Linux será
publicada em seguida.

1. Baixe o `TaleCraft_0.4.0_amd64.deb`.
2. Instale pelo gerenciador de pacotes ou pelo terminal:

   ```bash
   sudo apt install ./TaleCraft_0.4.0_amd64.deb
   ```

3. Abra o **TaleCraft** pelo menu de aplicativos.

O pacote é **amd64** e foi preparado para distribuições baseadas em
**Debian/Ubuntu**; o `apt` resolve as dependências do WebKitGTK quando
necessário. Confira a integridade com
`sha256sum TaleCraft_0.4.0_amd64.deb`.

## Onde ficam os dados

Tudo é local. O banco fica em:

```text
Windows: %APPDATA%\com.talecraft.desktop\talecraft.db
```

Para usar outra pasta, defina `TALECRAFT_DADOS` antes de abrir o aplicativo.
Nenhum dado é enviado para servidores.

## O que testar na 0.5.0

- **Exportação do livro:** a seção **Exportar** gera **Planejamento** (dados do
  livro e de cada capítulo, sem a escrita) e **Livro** (título e capítulos
  escritos) em HTML, Markdown, DOCX e PDF.
- **Worldbuilding do livro:** a aba **Mapas** lista todos os mapas em cards, com
  **Novo mapa** e editor; a aba **Facções** aparece no mundo do livro.
- **Cenários:** seleção múltipla em modal com busca; localidades já adicionadas
  ficam visíveis como **Já adicionado** e a ordem segue hierarquia e grandeza.
- **Capítulos:** arraste entre Esboço, Rascunho, Revisão e Finalizado, com
  atualização do status e cancelamento por `Esc`.
- **Regressão:** mapas por escala, Sistema Planetário, escrita, gráficos,
  vários mundos por livro, configurações, menu retrátil e alterações pendentes.

## Limitações conhecidas

- **Assinatura:** os instaladores não são assinados digitalmente; o SmartScreen
  pode exibir um aviso no Windows.
- **Plataformas:** Windows na 0.5.0; Linux permanece na 0.4.0 até a próxima
  publicação. macOS ainda não tem instalador publicado.
- **Exportação em PDF:** exclusiva do Windows (WebView2); HTML, Markdown e DOCX
  funcionam nas demais plataformas.
- **Arte de mundo:** não há arte própria; a ficha do mundo mostra o placeholder
  real quando não há imagem cadastrada.

## Enviar feedback

Anote a versão usada (aparece na barra superior), a plataforma, o que você fez,
o que esperava e o que aconteceu. Se possível, envie uma captura de tela.

Obrigado por testar!
