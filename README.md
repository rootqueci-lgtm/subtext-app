Subtext

Subtext é um assistente inteligente de análise de conversas em tempo real, projetado para identificar nuances, intenções ocultas, tom emocional e sugerir respostas estratégicas a partir de entradas de voz ou texto.

O aplicativo utiliza uma arquitetura híbrida unificada (www/) empacotada nativamente para Android (APK) e Windows (EXE).

Principais Funcionalidades

1. Captura Inteligente de Voz e Texto

Transcrição em Tempo Real: Captação de áudio pelo microfone com integração nativa no Android (@capgo/capacitor-speech-recognition) e fallback automático para Web Speech API no navegador e desktop.

Gestão Clara de Permissões: Verificação explícita de permissão de microfone antes da gravação, diferenciando estados de aguardando permissão, acesso negado pelo sistema ou indisponibilidade de hardware.

Entrada Manual: Suporte para digitar ou colar trechos de diálogos diretamente na área de análise.

2. Análise de Subtexto e Sugestão de Respostas

Processa o contexto da conversa para detectar intenções implícitas, possíveis contradições e o tom real da comunicação.

Gera resumos objetivos e sugestões práticas de resposta prontas para uso ou envio rápido.

3. Integrações Externas (Discord & Telegram)

Discord (via Webhook): Envie análises, resumos e respostas sugeridas diretamente para um canal configurado no seu servidor Discord com um clique.

Telegram (via Bot API):

Envio Direto (sendMessage): Dispare resultados e respostas do Subtext diretamente para um chat específico do Telegram.

Leitura de Mensagens (getUpdates): Sincronize e visualize mensagens enviadas ou encaminhadas ao seu bot no Telegram, carregando-as imediatamente na tela de análise do aplicativo.

4. Menu de Preferências e Personalização

Temas da Interface: Alternância instantânea entre Modo Escuro, Modo Claro e Padrão do Dispositivo (acompanhando automaticamente o tema do sistema operacional).

Suporte Multilíngue (i18n): Interface e reconhecimento de voz adaptáveis para Português (Brasil - ABNT2), Inglês (en) e Espanhol (es).

Ajuste de Tipografia: Controle dinâmico do tamanho da fonte para maior conforto visual tanto em telas de celular quanto em monitores desktop.

Persistência Local: Todas as preferências visuais e chaves de integração ficam salvas localmente (localStorage) no dispositivo.

Versões Disponíveis e Instalação

Versão Android (APK via Capacitor)

Otimizada para uso mobile, com layout responsivo, área segura superior (padding-top adaptado para barra de status/notch) e bloqueio de seleção acidental de elementos de interface.

Permissões Utilizadas: RECORD_AUDIO e MODIFY_AUDIO_SETTINGS. Caso a permissão do microfone seja negada inicialmente, habilite-a em Configurações > Apps > Subtext > Permissões > Microfone.

Como Instalar:

Acesse a aba Actions do repositório no GitHub e baixe o artefato subtext-android-apk.

Extraia o arquivo .zip e transfira o .apk para o seu aparelho Android.

Toque no arquivo para instalar (autorize a instalação de fontes desconhecidas nas configurações do aparelho, se solicitado).

Versão Windows (EXE via Tauri 2)

Compilada com Tauri 2 (Rust + WebView2), oferecendo uma janela leve e de baixíssimo consumo de memória RAM para acompanhar chamadas, reuniões ou chats no computador.

Requisitos: Windows 10 (1803+) ou Windows 11 (64 bits) com WebView2 Runtime.

Como Executar:

Acesse a aba Actions do repositório no GitHub e baixe o artefato subtext-windows-exe.

Extraia o conteúdo do .zip em uma pasta de sua preferência.

Execute subtext.exe (caso o Windows SmartScreen exiba um aviso por ser um build de teste sem assinatura digital, clique em Mais informações > Executar assim mesmo).

Configuração Rápida das Integrações

Discord: No canal desejado do seu servidor, acesse Editar Canal > Integrações > Webhooks > Novo Webhook, copie a URL gerada e cole nas configurações de integração do Subtext.

Telegram: Crie um bot pelo @BotFather para obter o Token HTTP API, envie uma mensagem inicial para o bot e consulte https://api.telegram.org/bot<SEU_TOKEN>/getUpdates para obter o seu Chat ID. Insira ambos no painel de integrações do aplicativo.

Estrutura do Repositório

subtext-app/
├── .github/workflows/
│   └── build.yml           # Pipeline automatizado de build (APK Android e EXE Windows)
├── src-tauri/              # Configurações e código Rust do Tauri 2 (Windows)
│   ├── icons/icon.ico      # Ícone oficial do executável Windows
│   ├── src/main.rs         # Ponto de entrada da aplicação desktop
│   ├── Cargo.toml          # Dependências Rust
│   └── tauri.conf.json     # Configurações da janela e empacotamento Windows
├── www/                    # Núcleo web compartilhado entre Android e Windows
│   └── index.html          # Interface, temas, i18n, lógica de voz, análise e integrações
├── capacitor.config.json   # Configurações do empacotamento Android (com.subtext.app)
├── package.json            # Dependências e plugin @capgo/capacitor-speech-recognition
├── README.md               # Documentação geral do projeto
├── README_ANDROID.md       # Guia dedicado à versão Android
└── README_WINDOWS.md       # Guia dedicado à versão Windows


Como Gerar Novas Compilações (CI/CD)

Atualize o arquivo www/index.html na branch main.

Acesse a aba Actions no GitHub e selecione Build Subtext (APK & EXE).

Clique em Run workflow para compilar simultaneamente os novos pacotes para Android e Windows.
