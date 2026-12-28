<div align="center">

<img src="AutoTyper_logo.png" width="96" alt="Logo do AutoTyper" />

# AutoTyper

### Suíte desktop para criadores de vídeo e produtividade no Windows

Aplicativo desktop construído com **Python + pywebview** (interface HTML/CSS/JS) que reúne download de mídia com `yt-dlp`/`ffmpeg`, organização de projetos, digitação automática humanizada, screenshots e gravação de tela, otimização de RAM e backup do Adobe Premiere Pro — tudo rodando com bandeja do sistema.

![Python](https://img.shields.io/badge/Python-3.12-3776AB?style=flat-square&logo=python&logoColor=white)
![pywebview](https://img.shields.io/badge/UI-pywebview_HTML%2FCSS%2FJS-1F6FEB?style=flat-square)
![Windows](https://img.shields.io/badge/Plataforma-Windows-0078D6?style=flat-square&logo=windows&logoColor=white)
![yt-dlp](https://img.shields.io/badge/Motor-yt--dlp_%2B_ffmpeg-27272A?style=flat-square)
![PyInstaller](https://img.shields.io/badge/Build-PyInstaller-16161A?style=flat-square)

</div>

---

![Tela principal de Downloads do AutoTyper](docs/screenshots/01-downloads.png)

## O que o AutoTyper faz

O projeto começou como um digitador automático e evoluiu para um **hub pessoal de produtividade para edição de vídeo** (`hi_kaleb edition`):

- **Downloads de mídia** — baixa vídeos, áudios, thumbnails, playlists e links de outros sites com fila de downloads, seleção de qualidade (incluindo `1080p Premiere seguro` e `4K MP4 H.264`), captura de cookies (ex.: Epidemic Sound) e log detalhado.
- **Gerenciador de projetos** — cria, renomeia, alterna e exclui projetos locais, com navegador de pastas e pré-visualização integrada de vídeo e áudio.
- **Digitação automática humanizada** — digita textos longos com intervalo aleatório configurável (`30–90 ms` por padrão) e simulação de erros reais de digitação (remover, adicionar e trocar letras).
- **Screenshots e gravação de tela** — captura tela inteira (`F8`) ou área selecionada (`Shift + F8`), além de gravação em **MP4** com presets de qualidade e seleção de áudio via `ffmpeg`.
- **Memória RAM e limpeza rápida** — exibe uso de RAM em tempo real (`psutil`), libera memória (manual ou agendado) e oferece atalhos para limpar temporários, esvaziar lixeira e limpar área de transferência.
- **Motor e Adobe Premiere Pro** — atualiza o `yt-dlp`, recaptura ou reseta cookies e faz **backup/restauração** de atalhos (`.kys`) e workspaces (`.xml`) do Premiere.
- **Bandeja do sistema (System Tray)** — ao fechar a janela, o app minimiza para a bandeja via `pystray`, continuando ativo para atalhos globais em segundo plano.

---

## Prévia das telas

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/screenshots/02-projetos.png" alt="Aba Projetos com navegador de mídia" />
      <p align="center"><sub><strong>Projetos</strong> — organização por projeto ativo e player interno.</sub></p>
    </td>
    <td width="50%" valign="top">
      <img src="docs/screenshots/03-extensoes.png" alt="Hub de extensões do AutoTyper" />
      <p align="center"><sub><strong>Extensões</strong> — central modular de ferramentas extras.</sub></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/screenshots/04-digitacao.png" alt="Extensão de digitação automática" />
      <p align="center"><sub><strong>Digitação automática</strong> — velocidade e taxa de erro configuráveis.</sub></p>
    </td>
    <td width="50%" valign="top">
      <img src="docs/screenshots/05-screenshots.png" alt="Screenshots e gravação de tela" />
      <p align="center"><sub><strong>Screenshots &amp; gravação</strong> — captura de área e MP4 com ffmpeg.</sub></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/screenshots/06-memoria.png" alt="Painel de otimização de memória RAM" />
      <p align="center"><sub><strong>Memória RAM</strong> — leitura ao vivo, liberação e limpeza do sistema.</sub></p>
    </td>
    <td width="50%" valign="top">
      <img src="docs/screenshots/07-motor.png" alt="Configurações do motor e backup do Premiere" />
      <p align="center"><sub><strong>Motor &amp; Premiere</strong> — yt-dlp, cookies e backup de perfil.</sub></p>
    </td>
  </tr>
</table>

---

## Atalhos padrão

Todos os atalhos globais podem ser alterados em **Configurações**:

| Atalho | Ação |
| --- | --- |
| `Ctrl + Alt + Print Screen` | Iniciar ou parar a digitação automática |
| `F8` | Capturar screenshot da tela inteira |
| `Shift + F8` | Selecionar área da tela para screenshot (`ESC` cancela) |

Na **bandeja do sistema**, clique com o botão direito no ícone para: *Mostrar*, *Iniciar/Parar*, *Screenshot*, *Screenshot de área* ou *Sair*.

---

## Arquitetura do projeto

O aplicativo é intencionalmente enxuto e fácil de estender (veja [`EXTENDING.md`](EXTENDING.md) para adicionar novas extensões):

```text
Autotyper/
├── main.py                  # Back-end Python + classe Api exposta via pywebview
├── index.html               # Estrutura visual das abas e views
├── script.js                # Lógica de interface e chamadas window.pywebview.api.*
├── style.css                # Tema escuro e variáveis CSS
├── config.json              # Atalhos, atrasos, bandeja e preferências
├── requirements.txt         # Dependências Python
├── build_improved.bat       # Script para gerar o executável via PyInstaller
├── run.bat                  # Execução rápida em desenvolvimento
├── AutoTyper.spec           # Configuração do PyInstaller (sem UPX)
├── AutoTyper_logo.png       # Ícone/logo principal do app
├── engine/                  # Scripts e binários auxiliares
│   ├── farejador_universal.py
│   ├── capturar_cookies.py
│   ├── loopback_capture.ps1
│   ├── yt-dlp.exe
│   ├── ffmpeg.exe / ffprobe.exe
│   └── deno.exe
└── docs/screenshots/        # Capturas usadas neste README
```

---

## Tecnologias e dependências

- **Python** com `pywebview`, `pyautogui`, `keyboard`, `pyperclip`, `Pillow`, `pystray` e `psutil`
- **Front-end embutido** em HTML5, CSS3 e JavaScript puro
- **Motor multimídia** com `yt-dlp`, `ffmpeg`, `ffprobe`, `deno` e scripts auxiliares em Python/PowerShell
- **Empacotamento** via **PyInstaller** (`--onedir`, mantendo os recursos em `_internal/`)

---

## Como executar em desenvolvimento

```bash
# 1. Instale as dependências
pip install -r requirements.txt

# 2. Execute o app
python main.py
```

Ou dê dois cliques em `run.bat` no Windows.

## Como gerar o executável (`.exe`)

Execute no terminal dentro da pasta do projeto:

```bat
build_improved.bat
```

O script limpa builds anteriores, instala as dependências e gera:

```text
dist\AutoTyper\AutoTyper.exe
```

> **Importante:** mantenha a pasta `dist\AutoTyper` inteira (junto com `_internal/`). O `main.py` separa automaticamente `resource_dir()` (HTML/CSS/JS/ícone empacotados) de `data_dir()` (`config.json` e pasta `screenshots/`).

### Sobre avisos de antivírus (falso positivo)

Por usar hooks globais de teclado (`keyboard`) e simular digitação (`pyautogui`), alguns antivírus podem sinalizar o `.exe` por heurística. O `AutoTyper.spec` já desativa a compressão UPX para reduzir esse efeito. Se necessário, adicione a pasta do projeto e `dist\` às exclusões do Windows Defender antes de rodar o build.

---

<p align="center">
  <sub>Desenvolvido por <strong>hi_kaleb</strong> · Documentação detalhada para criar novas abas em <a href="EXTENDING.md">EXTENDING.md</a>.</sub>
</p>
