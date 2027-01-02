# Órbita Browser

Navegador Android pessoal, feito sob medida para assistir a vídeos online com conforto e navegar sem propaganda empurrada. Este repositório guarda apenas os APKs oficiais para download e atualização automática. O código-fonte não fica aqui.

## Baixar e instalar

A versão mais recente fica sempre na página de lançamentos:

**[Baixar a versão mais recente](https://github.com/edu1456/orbita-browser/releases/latest)**

1. Abra o link acima e baixe o arquivo `orbita-browser-*.apk` da versão mais recente.
2. Abra o arquivo baixado e confirme a instalação. Na primeira vez, o Android pode pedir autorização para instalar aplicativos vindos do navegador ou do gerenciador de arquivos.
3. Depois de instalado, o próprio Órbita verifica se há versão nova neste repositório, baixa em segundo plano no Wi-Fi e avisa para instalar com um toque. Em rede móvel, ele só avisa, para não gastar a franquia.

Cada atualização instala por cima da anterior, mantendo favoritos, configurações e dados. O aplicativo só aceita atualização assinada com a mesma chave da versão instalada.

## Player de vídeo próprio

O coração do Órbita é o player. Em vez de depender do player de cada site, ele assume o vídeo com um player nativo próprio:

- Player nativo Media3, com imagem e som juntos e busca precisa arrastando o dedo
- Dois botões discretos sobre o vídeo da página: expandir e janela flutuante
- Janela flutuante (PiP) e reprodução em segundo plano com notificação
- Baixar o vídeo para assistir depois, com escolha de qualidade, pausa e retomada
- Gestos de brilho e volume deslizando na tela, toque duplo para avançar ou voltar no passo que você escolher
- Legendas com ligar e desligar de verdade, escolha de qualidade e de velocidade
- A posição continua de onde parou ao entrar no player e volta para a página ao sair, sem os dois tocando ao mesmo tempo

## Bloqueador de anúncios extenso

Bloqueador turbinado embutido no núcleo do navegador, sem precisar de extensão, no estilo do uBlock Origin:

- Catálogo com 34 listas de filtros (EasyList, EasyPrivacy, AdGuard, uBlock, listas brasileiras e contra malware, entre outras), 24 ligadas por padrão somando 337.772 regras ativas, atualizáveis pelo próprio aplicativo
- Listas personalizadas por endereço, além dos seus próprios filtros escritos à mão
- Regras dinâmicas e interruptores por site, como desligar os scripts de um site específico, esconder avisos de cookies ou barrar fontes remotas
- Scriptlets contra anti-bloqueio, pop-up e redirecionamento de anúncio
- Contador de bloqueios no topo, junto à barra de endereço, com selo numérico igual ao dos navegadores grandes
- Nenhuma página abre sem a sua permissão: pop-up, popunder e redirecionamento de anúncio sem o seu toque são barrados, e página que só existe para propaganda nem carrega
- Bloqueio por site, com ligar e desligar honesto, e diagnóstico do que foi bloqueado

## Tema preto AMOLED

Somente preto AMOLED, no aplicativo inteiro: barras, página inicial, menus, configurações, diálogos e painel do bloqueador. Sem tema branco. As boas-vindas são coloridas, com o símbolo do Órbita em destaque sobre o preto. Os controles sobre o vídeo continuam claros para não sumirem na imagem, e os sites podem ser escurecidos automaticamente.

## Tradução de páginas

- Páginas em inglês são traduzidas no próprio aparelho, sem enviar o texto para fora
- Outros idiomas são traduzidos online, de forma automática, com aviso claro
- Botão para ver o original a qualquer momento

## Segurança e privacidade

- HTTPS primeiro, com aviso claro quando um site só funciona sem criptografia
- Modo Secreto com sessão isolada, apagada ao encerrar
- Permissões por site (câmera, microfone, localização e notificações), sempre perguntando antes
- Proteção contra rastreamento e cookies de terceiros
- Sem telemetria, sem conta, sem sincronização com nuvem de terceiros

## Aviso

Este é um projeto pessoal, feito para uso próprio. Não é um produto comercial, não tem suporte oficial e pode mudar ou parar a qualquer momento. Use por sua conta e risco.

Conteúdo protegido por DRM, paywall ou login não é desbloqueado: o Órbita respeita as regras de cada site e apenas melhora a experiência de navegação e de vídeo.
