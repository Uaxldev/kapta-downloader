# Kapta — tutorial de uso

**Kapta** é um programa gratuito para Windows que baixa vídeos, áudios e legendas do YouTube e de muitos outros sites. Ele também comprime vídeos e extrai o áudio de arquivos que já estão no seu computador.

Feito por **Axl dev**.

---

## 1. O que você precisa

- Windows 10 ou 11 (64 bits).
- Internet.
- Uns 500 MB livres no disco, além do espaço dos vídeos que você baixar.

---

## 2. Instalar

Existem duas versões. Escolha uma:

| Arquivo | Para quem |
|---|---|
| **Kapta Setup X.X.X.exe** | Instala no PC e cria atalhos na Área de Trabalho e no Menu Iniciar. **Recomendado.** |
| **Kapta Portatil X.X.X.exe** | Não instala nada: é só abrir. Bom para usar em pendrive. |

1. Baixe o arquivo e dê dois cliques nele.
2. **Se o Windows mostrar "O Windows protegeu o computador"**: clique em **Mais informações** e depois em **Executar assim mesmo**. Esse aviso aparece com programas novos que ainda não têm assinatura digital paga. Não é vírus.
3. No instalador, escolha a pasta (ou deixe a padrão) e clique em **Instalar**. No fim, o Kapta abre sozinho.

---

## 3. Primeira vez: "Preparando o Kapta"

Na primeira vez que você abre o Kapta, aparece a janela **Preparando o Kapta**. Ela baixa, dos sites oficiais, os três componentes que fazem os downloads funcionarem:

- **yt-dlp**: o motor de download.
- **ffmpeg**: junta o vídeo com o áudio e converte formatos.
- **Deno**: o YouTube exige ele hoje em dia.

São cerca de **150 MB**, e isso acontece **só uma vez**. Quando aparecer "Pronto! O Kapta já pode baixar", está tudo certo.

> Se der erro (internet caiu, por exemplo), clique em **Tentar de novo**. Você também pode clicar em **Fazer depois** e, mais tarde, ir em **Configurações → Motor → Verificar e instalar**.

---

## 4. Baixar um vídeo

1. Copie o link do vídeo, por exemplo `https://www.youtube.com/watch?v=...`.
2. No Kapta, na tela **Baixar**, clique em **Colar** (ou cole com `Ctrl+V`) e depois em **Buscar**.
3. Aparecem a miniatura, o título e as opções. Escolha o tipo:
   - **Vídeo**: vídeo com som.
   - **Só áudio**: MP3, M4A e outros, com a qualidade do áudio que você escolher.
   - **Só legendas**: baixa só o arquivo de legenda.
4. Escolha a **Qualidade** (4K, 1080p, 720p…). Cada opção mostra o tamanho aproximado. Escolha também o **Formato** (MP4, MKV…).
5. Clique em **Baixar vídeo**. O download aparece na fila, com a porcentagem, a velocidade e o tempo que falta.
6. Quando terminar, clique no arquivo para abrir ou no ícone da pasta para ver onde ele foi salvo.

**Onde os arquivos ficam:** na pasta `Downloads\Kapta`. Para mudar, vá em **Configurações → Downloads → Pasta de destino → Alterar**.

> **Shorts** também funcionam: é só colar o link `youtube.com/shorts/...`.

---

## 5. Vários vídeos de uma vez e playlists

- **Vários links:** no canto de cima da tela Baixar, clique em **Vários links**. Cole um link por linha e clique em **Buscar todos**. Depois, marque quais vídeos baixar.
- **Playlist:** cole o link da playlist. O Kapta lista todos os vídeos, e você marca quais quer baixar (ou baixa todos).
- Os downloads entram numa **fila**. Por padrão, o Kapta baixa 2 de cada vez. Dá para mudar em **Configurações → Downloads ao mesmo tempo**.

---

## 6. Legendas (várias de uma vez)

Na parte **Legendas**, clique nos idiomas que você quer. Dá para marcar **vários ao mesmo tempo**.

- **PT + EN**, **Só PT** e **Limpar** são atalhos rápidos.
- As legendas com a etiqueta **auto** são as geradas automaticamente pelo YouTube.
- **+ idiomas (tradução automática)** mostra as traduções que o YouTube oferece.
- Marque **Embutir legendas dentro do vídeo** para que a legenda vá dentro do arquivo de vídeo, além do arquivo separado.
- Em **Mais opções**, você escolhe o formato da legenda: **SRT**, **VTT** ou **ASS**.

Os idiomas que já vêm marcados se ajustam em **Configurações → Legendas padrão** (ex.: `pt,en`).

---

## 7. Mais opções

Clique em **Mais opções**, logo acima do botão de baixar:

- **Baixar só um trecho**: informe o início e o fim (ex.: `1:30` até `2:45`).
- **Compatível com editores (Filmora/Premiere)**: baixa em H.264 + AAC, que abre em qualquer editor. Em alguns vídeos, isso limita a qualidade a 1080p.
- **Salvar a miniatura** do vídeo.
- **Fechar o app quando terminar**.

---

## 8. Pesquisar sem sair do app

Na tela **Pesquisar**, digite o que você procura e clique em **Pesquisar**. Escolha um resultado e ele abre direto nas opções de download.

---

## 9. Ferramentas: comprimir vídeo e extrair áudio

Na tela **Ferramentas**, arraste os arquivos para a área indicada (ou clique para escolher).

**Compressor de vídeo**: deixa o vídeo menor.
- **Por qualidade**: Alta, Média (recomendado) ou Baixa.
- **Por tamanho final**: você diz o tamanho máximo em MB (bom para mandar no WhatsApp ou no Discord).
- Também dá para reduzir a resolução (1080p, 720p…).
- Se o seu PC tem placa de vídeo NVIDIA, AMD ou Intel compatível, aparece a opção **Usar a placa de vídeo**, que fica muito mais rápido.
- O arquivo original **nunca é apagado**. Se o vídeo já estava bem comprimido e não ia ficar menor, o Kapta avisa e não cria uma cópia maior.

**Extrair áudio**: tira o som de um vídeo e salva em MP3, M4A, OPUS, WAV ou FLAC.

---

## 10. Histórico

A tela **Histórico** mostra tudo o que você já baixou. Dá para abrir o arquivo, abrir a pasta ou tirar itens da lista.

---

## 11. Conectar a sua conta do YouTube (pelo Firefox)

Muitos vídeos baixam sem conta nenhuma. Mas o YouTube **só libera alguns vídeos para quem está logado**, por exemplo:

- vídeos com **restrição de idade (18+)**;
- quando aparece o erro **"Sign in to confirm you're not a bot"** (confirme que você não é um robô);
- vídeos para **membros** de um canal de que você é membro.

Para esses casos, conecte a sua conta. O jeito mais garantido é pelo **Firefox**.

> **Por que o Firefox?** O Chrome e o Edge protegem a sessão com uma criptografia que bloqueia outros programas. O Firefox deixa o Kapta usar a sessão normalmente.

### 11.1. Instale o Firefox

1. Acesse **https://www.mozilla.org/pt-BR/firefox/** e clique em **Baixar o Firefox**.
2. Instale normalmente. Ele não precisa ser o seu navegador padrão: pode continuar usando o Chrome no dia a dia.

### 11.2. Entre no YouTube pelo Firefox

1. Abra o **Firefox** e acesse **https://www.youtube.com**.
2. Clique em **Fazer login**, no canto superior direito.
3. Entre com a sua conta Google (e-mail e senha). A senha é digitada **só no site do Google**, dentro do Firefox. O Kapta nunca vê a sua senha.
   - **Não tem conta Google?** Na mesma tela, clique em **Criar conta** e siga os passos. É grátis.
4. Confira se o seu nome ou foto aparece no canto do YouTube. Se tiver mais de uma conta, troque para a que você quer usar.

### 11.3. Conecte no Kapta

1. No Kapta, clique em **Entrar com o YouTube**, no canto inferior esquerdo.
2. Em **Escolha o navegador em que você usa o YouTube**, deixe **Firefox**.
3. Clique em **Abrir YouTube**. O Firefox abre no YouTube. Confira se está logado na conta certa.
4. Volte ao Kapta e clique em **Testar conexão**.
5. Quando aparecer **Conectado**, está pronto. O botão do canto fica verde: **Conectado ao YouTube**.

A partir daí, os downloads já usam a sua conta automaticamente.

### 11.4. Vídeos 18+: verificação de idade

Se, mesmo conectado, aparecer uma mensagem de que a conta **precisa fazer a verificação de idade**, a sua conta Google ainda não confirmou que você é maior de idade.

1. Clique em **Verificar idade** no Kapta. Ele abre a página oficial do Google, `myaccount.google.com/age-verification`.
2. Siga os passos do Google, no Firefox, logado na mesma conta.
3. Depois, volte ao Kapta e tente baixar de novo.

### 11.5. Desconectar

Vá em **Configurações → Conta do YouTube → Desconectar**. Se você sair da conta no Firefox, o Kapta também perde o acesso.

> **Privacidade:** o Kapta só lê a sessão do Firefox **no seu próprio computador**, para pedir os vídeos ao YouTube. Nada é enviado para nenhum outro lugar.

---

## 12. Problemas comuns

| Problema | O que fazer |
|---|---|
| Barra lateral mostra **"Falta yt-dlp / ffmpeg / Deno"** | **Configurações → Motor → Verificar e instalar**. |
| Um vídeo que baixava parou de funcionar ou dá erro 403 | O YouTube muda o tempo todo. Vá em **Configurações → Motor → yt-dlp → Atualizar**. |
| **"Sign in to confirm you're not a bot"** | Conecte a sua conta (seção 11). |
| **"Precisa fazer a verificação de idade"** | Seção 11.4. |
| O teste de conexão falha com o Chrome ou o Edge | Use o **Firefox** (seção 11). |
| O vídeo não abre no Filmora ou no Premiere | Baixe de novo com **Mais opções → Compatível com editores**. |
| O Windows ou o antivírus avisa ao instalar | Veja o passo 2 da seção 2. Se o antivírus bloquear, adicione o Kapta às exceções. |
| A primeira preparação travou ou deu erro | Confira a internet e clique em **Tentar de novo**. |

---

## 13. Uso responsável

Baixe apenas vídeos seus, conteúdos livres ou conteúdos para os quais você tem permissão. Respeite os direitos autorais dos criadores e os Termos de Serviço do YouTube e dos outros sites. O Kapta é uma ferramenta, e o uso é de responsabilidade de quem baixa.

---

## 14. Créditos

O Kapta usa estes projetos de código aberto, baixados dos sites oficiais na primeira execução:

- **yt-dlp**: https://github.com/yt-dlp/yt-dlp (Unlicense)
- **FFmpeg**: https://ffmpeg.org, build do yt-dlp em https://github.com/yt-dlp/FFmpeg-Builds (GPL)
- **Deno**: https://deno.com (MIT)
- Feito com **Electron**: https://www.electronjs.org (MIT)

**Kapta** · por **Axl dev**
