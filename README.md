<div align="center">

<img src="./screenshots/logo.png" alt="AirSpace Browser Logo" width="120" />

# AirSpace Browser

### Leveza, privacidade e perfis isolados.

[![Latest Release](https://img.shields.io/github/v/release/Luc0BR/AirSpace-Browser-Releases?label=vers%C3%A3o&color=58D8FF&style=for-the-badge)](https://github.com/Luc0BR/AirSpace-Browser-Releases/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/Luc0BR/AirSpace-Browser-Releases/total?label=downloads&color=success&style=for-the-badge)](https://github.com/Luc0BR/AirSpace-Browser-Releases/releases)
[![Platform](https://img.shields.io/badge/plataforma-Windows%2010%20%7C%2011-0078D6?style=for-the-badge&logo=windows11&logoColor=white)](#requisitos)

[⬇ Baixar AirBrowser.exe](https://github.com/Luc0BR/AirSpace-Browser-Releases/releases/latest/download/AirBrowser.exe) · [Funcionalidades](#funcionalidades) · [Capturas](#capturas-de-tela) · [Instalação](#instalação)

</div>

---

## Sobre

**AirSpace Browser** é um navegador desktop para Windows com foco em leveza, privacidade, perfis isolados e uma interface moderna baseada em HTML/CSS/JavaScript para suas páginas internas.

O nome completo do produto continua **AirSpace Browser**. O nome visível no aplicativo e nos atalhos é **Air Browser**. A partir da versão `1.0.12`, o arquivo executável é distribuído como **`AirBrowser.exe`**.

## Funcionalidades

- Navegação WebView2 real no Windows.
- Perfis com dados, cookies e sessões isolados.
- Sistema de abas e atalhos rápidos.
- Barra de endereço com navegação interna.
- Home personalizada com busca e perfis fixados.
- Histórico persistente com limpeza por período.
- Favoritos persistentes com renomeação e organização.
- Configurações persistentes, temas claro/escuro e personalização.
- uBlock Origin instalado por perfil.
- Perfil anônimo temporário com detecção de Tor nas portas locais `9050` e `9150`.
- Cofre local protegido por DPAPI/PIN.
- Atualização automática por Velopack.
- Interface baseada em transparência, vidro e controles compactos.

## Novidades da versão 1.0.28

- Cabeçalho do navegador mais fino.
- Barra de pesquisa fixa expande até 100 px para cada lado e 1 px para cima/baixo.

## Novidades da versão 1.0.27

- Falhas de navegação de rede agora mostram uma tela local responsiva com tentar novamente, início e voltar; respostas HTTP 404 e páginas internas não são substituídas.
- Indicadores de carregamento na busca da Home e nas barras de endereço, com overlay separado no conteúdo Anônimo.
- Moldura RGB animada exclusiva da janela Anônima, botão acessível para limpar o histórico e expansão vertical mais compacta da Barra Fixa.
- O hover inferior só abre a barra no modo Flutuante.

## Novidades da versão 1.0.26

- A Barra Fixa e os controles de navegação ganharam mais espaço vertical e melhor alinhamento nos estados recolhido e hover.
- A janela Anônima remove a faixa de título clara e integra minimizar, maximizar/restaurar e fechar na barra escura.
- Voltar e Avançar têm visual consistente e estados habilitados/desabilitados sincronizados com a navegação.
## Novidades da versão 1.0.25

- O atualizador consulta o feed da versão mais recente sem depender da API do GitHub, evitando bloqueios por limite de requisições e descobrindo a versão 1.0.24 a partir de instalações anteriores.

## Novidades da versão 1.0.24

- Barra Fixa compacta no topo e alinhada aos controles da janela, com expansão animada ao passar o mouse ou usar `Ctrl+L`.
- Fixo e Flutuante são exclusivos; selecionar Fixo fecha qualquer barra flutuante.
- O Perfil Anônimo nunca usa o perfil principal como alternativa. A janela oferece iniciar/instalar e tentar novamente o Tor.
- Destinos fora de HTTP/HTTPS são bloqueados e falhas de navegação mostram recuperação em vez da página de erro Chromium.

## Novidades da versão 1.0.23

- Verifica e aplica atualizacoes antes de abrir o navegador.
- Atualizacoes encontradas durante o uso ficam pendentes para a proxima inicializacao.
- Se a verificacao falhar, abre a versao instalada e registra o erro.

## Novidades da versão 1.0.22

- Ctrl+L volta a abrir temporariamente a barra flutuante quando ela está oculta.
- A barra fixa permanece exclusiva e não abre uma barra flutuante.
## Novidades da versão 1.0.21

- A barra fixa permanece visível e utilizável na página inicial, nas páginas internas e nos sites.
- Os modos fixo e flutuante substituem um ao outro, sem barras duplicadas.
- Sugestões locais de favoritos e histórico por título ou endereço; dados pessoais não aparecem como sugestões no perfil Anônimo.
## Novidades da versão 1.0.20

- A primeira instalação do Tor abre o perfil Anônimo após validar o proxy SOCKS5.
- Janela Anônima agora inclui barra de endereço, pesquisa, voltar, avançar e recarregar.
- Navegação anônima permanece bloqueada sem proxy Tor validado.

## Novidades da versão 1.0.19

- Barra fixa redesenhada como uma única barra de navegação inspirada no Safari.
- Status do Tor em Ajustes é atualizado na inicialização sem depender da aba ativa.

## Novidades da versão 1.0.18

- Ajustes abre sem travar enquanto verifica o status do Tor.
- O status do Tor é atualizado sem bloquear a interface e sem sobrescrever páginas mais recentes.

## Novidades da versão 1.0.17

- Perfil Anônimo fixo no canto inferior esquerdo.
- Primeira seleção abre Ajustes para instalar/iniciar Tor.
- Tor ativo abre uma nova janela dedicada e cyberpunk.
- Dados temporários isolados por janela.
- Instalação e inicialização do Tor pelo navegador.

## Novidades da versão 1.0.15

- Painel de Downloads com progresso e abrir arquivo/pasta.
- Importação de favoritos Chromium e HTML.
- Exportação de favoritos em JSON.
- Instalação local de extensões.
- Página interna de Permissões.
- Encontrar, zoom, impressão e PDF.
- Atualização Velopack completa.

## Novidades da versão 1.0.14

- Layout moderno inspirado em Safari e Zen Browser.
- Barra superior fixa em formato pill.
- Abas verticais compactas.
- Navegação rápida para **Home**, **Abas**, **Histórico** e **Configurações**.
- Páginas internas organizadas pelo protocolo `airspace://`.
- Melhor separação visual entre perfil, aba ativa e controles.
- Melhorias no bloqueio de anúncios e rastreadores.
- Perfil anônimo temporário com dados removidos ao fechar as abas.
- Detecção segura de Tor/SOCKS sem anunciar anonimato sem validação.
- Perfil Anônimo fixo no canto inferior esquerdo e protegido contra exclusão.
- Barra flutuante ou fixa estilo Safari configurável em Ajustes.
- Atalho Ctrl+Shift+L para travar, ocultar e mostrar a barra.
- Nome visível atualizado para **Air Browser**.
- Painel de Downloads com progresso e abertura de arquivo/pasta.
- Permissões sensíveis com bloqueio seguro por origem.
- Encontrar na página, zoom, impressão e salvar como PDF.
- Atualização automática Velopack preparada com pacote completo.

## Instalação

1. Baixe o arquivo **`AirBrowser.exe`**.
2. Execute o arquivo no Windows.
3. Caso o SmartScreen seja exibido, selecione **Mais informações → Executar assim mesmo**.
4. O navegador criará automaticamente perfis, configurações e dados locais na pasta do usuário.

Esta versão inclui `AirBrowser.exe` e os assets Velopack necessários para o atualizador integrado: `AirBrowser-1.0.28-full.nupkg`, `assets.win.json`, `RELEASES` e `releases.win.json`.

Para instalar o navegador, baixe e execute apenas `AirBrowser.exe`; não baixe arquivos de código-fonte ou arquivos compactados de código como assets do produto.

## Requisitos

- Windows 10 ou Windows 11 64-bit.
- Microsoft Edge WebView2.
- .NET Runtime integrado na distribuição Velopack.
- Internet para navegação normal e atualização.

## Integridade

$14D88C875BF1D15235AE929F29C090E0EDA64E13148D3F65E79895F9B69270D27
```

## Atalhos

| Atalho | Ação |
|---|---|
| `Ctrl + T` | Nova aba |
| `Ctrl + W` | Fechar aba |
| `Ctrl + Tab` | Alternar entre abas |
| `Ctrl + L` | Focar barra de endereço |
| `Ctrl + B` | Favoritos |
| `Ctrl + H` | Histórico |

## Roadmap

- Perfil Tor/VPN com validação de vazamentos.
- Sincronização opcional entre dispositivos.
- Instalador assinado digitalmente.
- Suporte a mais idiomas.
- Testes prolongados de estabilidade e memória.

## Capturas de tela

<div align="center">

<img src="./screenshots/home-dark.png" width="45%" />
<img src="./screenshots/home-multiprofile-dark.png" width="45%" />

<img src="./screenshots/tabs-grid-dark.png" width="90%" />

<img src="./screenshots/menu-dark.png" width="30%" />
<img src="./screenshots/shortcuts-light.png" width="30%" />
<img src="./screenshots/home-light.png" width="30%" />

</div>

---

<div align="center">

Feito com 💙 por **LUC0ti**

</div>
