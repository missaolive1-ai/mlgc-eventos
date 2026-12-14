<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="imagens/missao-live-branca.png">
    <img src="imagens/missao-live-escura.png" width="160" alt="Missão Live">
  </picture>
</p>

<h1 align="center">MLGC Igrejas e Eventos</h1>

<p align="center">
  <b>Gerador de caracteres grátis para igrejas e eventos, no OBS Studio.</b><br>
  Nome e função de quem fala, roteiro, cronômetro, letra e Bíblia do Holyrics, contagem para começar, QR code de oferta, avisos e redes sociais.<br>
  Feito para cultos, conferências, palestras e eventos ao vivo. Sem site, sem mensalidade e sem internet.
</p>

<p align="center">
  <a href="../../releases/latest"><b>⬇ BAIXAR (WINDOWS E MAC)</b></a> &nbsp;·&nbsp;
  <a href="https://livepix.gg/missaolive"><b>♥ APOIAR PELO LIVEPIX</b></a>
</p>

---

![MLGC Igrejas e Eventos na transmissão: roteiro, tarja com foto, cronômetro e avisos](imagens/capa.jpg)

## O que ele faz

- **Painel dentro do OBS**: o instalador cria o painel "MLGC Igrejas e Eventos" e configura o OBS sozinho. Um botão coloca o grafismo na cena.
- **Tarja com nome, função, foto e logo**: busque pelo nome e tecle Enter. Escolha também se ela sai sozinha depois de alguns segundos.
- **Roteiro (agora / a seguir)**: monte a programação antes do evento e avance com **Próximo**.
- **Cronômetro**: para pregação, palestra ou apresentação. Fica amarelo perto do fim e vermelho no zero.
- **Letra e Bíblia do Holyrics**: acompanham o slide do telão, com o visual do MLGC. A letra e a Bíblia têm visuais separados (posição, fundo, tamanho, caixa com a referência). Sem outra fonte no OBS.
- **Contagem para começar** e **telas de pausa** (Já voltamos, Intervalo, Obrigado por assistir), em tela cheia.
- **QR code na tela**: dízimo, oferta, inscrição ou qualquer link.
- **Avisos rolando**, **redes sociais** (uma de cada vez), **apoiadores** com logos que se revezam e **logo fixo com relógio**.
- **Página de outro programa**: mostra dentro do grafismo a página de navegador de outro programa (ProPresenter, vMix…).
- **Visual ajustável**: estilos, efeitos de entrada, cores, fonte e tamanho; peças arrastadas na prévia; modelos salvos por igreja ou evento.
- **Camadas**: cada peça pode ir numa fonte separada do OBS, em cenas diferentes.
- **Cadastro rápido**: lista colada do Excel, fotos em lote pelo nome do arquivo e backup completo num arquivo.

<p align="center">
  <img src="imagens/biblia.jpg" width="640" alt="Versículo da Bíblia vindo do Holyrics, em caixa com a referência">
</p>

<p align="center">
  <img src="imagens/letra.jpg" width="640" alt="Letra da música vinda do Holyrics">
</p>

<p align="center">
  <img src="imagens/contagem.jpg" width="640" alt="Contagem regressiva em tela cheia para o começo do evento">
</p>

![QR code de dízimo e oferta na tela](imagens/qr.jpg)

## Como instalar (Windows)

1. Vá em **[Releases](../../releases/latest)** e baixe `MLGC-Eventos-Setup.exe`.
2. **Feche o OBS** e execute o instalador. Não precisa ser administrador.
   - Se aparecer **"O Windows protegeu o computador"**, clique em **Mais informações → Executar assim mesmo**. O aviso aparece porque o instalador não tem assinatura digital paga.
3. Abra o OBS: o painel **MLGC Igrejas e Eventos** já aparece. Na aba **Conexão**, clique em **Adicionar grafismo à cena atual**.

**Requisitos:** Windows 10 ou 11 · OBS Studio 28 ou mais novo.

**Atualizar:** quando sair versão nova, o próprio painel mostra um aviso no topo. Feche o OBS e rode o instalador novo por cima.

**Junto com o MLGC Plenário:** os dois podem ficar instalados no mesmo PC e no mesmo OBS, sem conflito.

### Mac

Baixe `MLGC-Eventos-Mac.zip` em **[Releases](../../releases/latest)** e siga o arquivo **LEIA-ME PRIMEIRO** que vem dentro. A instalação é manual e não tem o controle pelo celular nem o Stream Deck.

## Letra e Bíblia do Holyrics

1. Abra o **Holyrics Plugin** e deixe o servidor ligado.
2. No Holyrics, em **Configurações de exibição**, marque só **Letras** no HTML 1 e só **Bíblia** no HTML 2.
3. No MLGC, aba **Letra → Conectar ao Holyrics**: IP e porta do plugin, saída da letra (HTML 1) e da Bíblia (HTML 2) → **Salvar e testar**.

O operador continua passando os slides no Holyrics; a transmissão acompanha com o visual do MLGC.

## Controle pelo celular, outro PC e Stream Deck

1. No PC: **Menu Iniciar → MLGC Igrejas e Eventos → MLGC Remoto (celular, outro PC e Stream Deck)**. Na primeira vez, permita no Firewall do Windows (redes privadas).
2. No OBS, aba **Conexão** do painel: o QR code aparece sozinho.
3. Leia o QR com a câmera do celular. O celular precisa estar no **mesmo Wi-Fi** do PC.

**Outro computador:** a aba **Conexão** mostra o endereço do painel completo para abrir no Chrome ou Edge de outro PC da mesma rede. Um painel controla por vez: o do OBS fica em espera, com o botão **Assumir aqui**.

**Stream Deck / Bitfocus Companion:** com o MLGC Remoto aberto, cada botão chama um endereço como `http://127.0.0.1:8785/api/cmd?c=proximo`. A lista completa de comandos está na aba **Conexão**.

## Guia completo

O guia vem junto na instalação: abre pelo botão **?** no topo do painel.

## Apoie o projeto

O MLGC Igrejas e Eventos é **gratuito**. Se ele ajuda nas suas transmissões, apoie com qualquer valor:

### ♥ [livepix.gg/missaolive](https://livepix.gg/missaolive)

---

<sub>MLGC Igrejas e Eventos · Missão Live. Uso gratuito; veja [LICENCA.md](LICENCA.md). OBS Studio e Holyrics são projetos independentes; o MLGC não é afiliado a eles.</sub>
