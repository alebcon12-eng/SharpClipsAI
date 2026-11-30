# 4.3.6 — 30 de novembro de 2026

## Legendas geradas com Qwen

- O Qwen faz uma segunda busca por falas baixas nos intervalos que a primeira detecção deixou vazios.
- Quando a primeira leitura fica inconclusiva, o Qwen tenta novamente com um pouco mais de áudio ao redor da fala.
- As falas recuperadas passam pelo filtro do idioma selecionado e são alinhadas ao áudio. Trechos com alinhamento parcial continuam sinalizados para revisão.
- Para aplicar a melhoria a um corte salvo, abra **Editar corte → Legendas → Transcrever o corte novamente**. A nova transcrição do Qwen usa a detecção atualizada.

# 4.3.5 — 30 de novembro de 2026

## Edição de vídeos e cortes

- **Meus vídeos → Editar vídeo** abre a gravação inteira com player e linha do tempo. Analise pausas no arquivo completo, ouça os intervalos, escolha quais encurtar, desfaça ajustes e exporte um MP4 no formato original, com legendas se estiverem ativadas.
- **Meus cortes → Editar corte** reúne trecho, enquadramento, edição de legendas e estilo, pausas, título, descrição, hashtags, revisão e capa em uma tela. Ao voltar à lista, a busca, os filtros e a posição são recuperados.
- **Renderizar novamente** aplica os ajustes ao corte aberto. A biblioteca passa a exibir sua revisão atual, com acesso das revisões anteriores à versão mais recente. As revisões que já existiam também são organizadas.
- A prévia dos ajustes é compartilhada ao alternar entre **Enquadramento**, **Legendas**, **Pausas entre falas**, **Texto do corte** e **Revisão**. A opção **Ampliar** abre o player em uma janela sobre o editor e permite voltar à posição anterior.

## Prévias, enquadramento e capa

- As prévias comuns têm cerca de sete segundos. Em **Vídeo original e ponto da prévia**, use os marcadores de início e fim para escolher o que conferir. O intervalo da prévia é independente da análise usada para gerar os cortes.
- Ajustes de visual reaproveitam a análise de fala e enquadramento quando possível. A composição da prévia é feita em resolução menor. A exportação usa a resolução escolhida.
- Selecione a **Facecam circular** diretamente sobre o quadro original. Mova e redimensione o círculo com mouse ou teclado e ajuste posição e tamanho no vídeo final. A tela dividida mantém as opções de composição e seleção manual.
- **Zoom automático nos destaques** usa picos de áudio e movimento na imagem. **Próximo destaque** percorre os momentos encontrados. Na composição circular, o zoom atua sobre o conteúdo principal e mantém a facecam no lugar.
- Em **Revisão → Capa do corte**, escolha uma imagem do PC ou gere uma capa a partir de um quadro do corte, com texto e fonte do Windows ou importada. Baixe ou substitua a capa. Em **Publicações**, use a capa salva ou selecione uma imagem para aquele envio. O aplicativo tenta enviar a capa depois que o YouTube processa o vídeo. A disponibilidade da miniatura depende do formato e do canal no YouTube.

## Legendas e pausas

- Selecionar um **Idioma falado** restringe as novas legendas às falas identificadas nesse idioma. O modo automático continua disponível. A escolha de tradução é aplicada às falas aceitas.
- **Personalizar legendas** fica acima da galeria. As amostras animam ao passar o mouse ou mover o foco com o teclado. Os seletores de cor são compactos e a posição inferior foi ajustada para comportar legendas de duas linhas.
- **Pausas entre falas** compara o nível de áudio de cada intervalo com a fala ao redor. O modo **Forte** aceita mais pausas com fundo contínuo e preserva regiões com fala ou picos de som. Ouça, selecione, confira a prévia e renderize apenas os intervalos que quer encurtar.

## Interface

- Controles de minimizar, maximizar, restaurar e fechar integrados ao tema do aplicativo, com navegação lateral recolhível e animação.
- Configurações organizadas em **Geral** e **Armazenamento local**. Os ajustes visuais ficam no fluxo de criação e edição. O menu de idiomas mantém as seis opções.
- Removido o brilho atrás da logo. Alinhados o seletor de quadro, os controles da facecam e as ações de capa em janelas grandes e estreitas.
- **Sobre** e o menu lateral dão acesso à página para dar uma estrela no GitHub. **Já dei uma estrela** oculta o atalho lateral neste computador.

# 4.3.4

- Novos estilos Cyberpunk, Ação Urbana, Rota de Viagem e Diário de Viagem.
- Quadrinhos destaca cada palavra com letras amarelas e uma animação curta.
- Ação Urbana reconhece a fonte Pricedown Black quando ela é adicionada ao acervo local.
- O estilo Podcast sai da seleção de novos cortes.

# 4.3.3

- A recomendação de perfil e os valores de RAM e VRAM na Central de IA usam o idioma da interface.
- Ajustes de tradução nos perfis de hardware e nas mensagens de preparação.

# 4.3.2

- Correções de tradução no fluxo de criação, no Editor Pro, no NEXUS e nas publicações.
- Mensagens de erro e de retorno do Google usam o idioma do aplicativo.
- Rascunhos de diagnóstico e mensagens de instalação e remoção localizados.
- O Editor Pro se ajusta a janelas estreitas.

# 4.3.1

- Seleção de idioma no instalador e preferência compartilhada com o programa.
- O desinstalador relê o idioma da biblioteca vinculada antes de abrir a interface.
- Janelas de instalação e remoção com painel lateral, etapas conectadas e controles redimensionados.
- Catálogos locais para mensagens do instalador, da interface e de operações em andamento.

# Histórico de versões do SharpClips AI

## 4.3.0 — Arte final animada e idioma do programa

- Escolha no PC a arte de encerramento, em PNG, JPG, WEBP, MP4 ou GIF. Personalize o título, os agradecimentos e a mensagem sobre a arte.
- A interface pode ser exibida em português, inglês, espanhol, francês, alemão ou italiano. O idioma do programa é independente das legendas.

## 4.2.23 — Linha do tempo, pausas e renderização

- O fundo desfocado reduz os quadros antes da escala e do desfoque quando a fonte tem pelo menos 25% mais quadros por segundo que a saída.
- A navegação interna continua na mesma janela ao clicar com Ctrl ou com o botão do meio.
- Estreiam na versão estável a seleção de trechos com o vídeo aberto, os cartões de formatos e a revisão de pausas antes de renderizar.

## 4.2.22 — Prévia de ajuste de cortes

- Ajuste o início, o fim e o formato de um corte com o vídeo aberto e a linha do tempo.
- A análise de pausas usa intervalos reais sem fala, adapta-se a ruído de fundo baixo e explica quando não encontra pausas que possa encurtar.
- Os modelos de tarja foram removidos da personalização de legendas.

## 4.2.21 — Prévia do seletor de trechos

- Seletor de formato em cartões para 9:16, 1:1 e 16:9.
- Galeria com 14 modelos de tarja, com miniaturas renderizadas e opções de personalização.
- Seleção de trecho com o vídeo original aberto, linha do tempo, marcas de entrada e saída e ajuste preciso dos tempos.

## 4.2.20 — Prévia de edição

- Tela dividida com regiões independentes, divisão ajustável e enquadramento por segmento em cortes existentes.
- Remoção seletiva de pausas em cortes prontos e restauração em nova revisão.
- Sugestões de transcrição local por trecho ou corte, com aplicação manual.
- Tarjas configuráveis e estilo padrão por canal. O assistente permite limitar o trecho de análise.

## 4.2.19 — Ativação alternativa do programa

- Quando o Windows bloqueia a renomeação da pasta preparada, o instalador tenta copiar os arquivos já verificados para ativar o programa. O registro distingue as duas operações.
- A instalação anterior continua disponível para recuperação se a cópia ou a gravação do inicializador falhar.

## 4.2.18 — Ativação do programa no instalador

- O instalador faz novas tentativas quando o Windows bloqueia temporariamente a troca da pasta do programa. O registro mantém o resultado e o código de cada tentativa.
- Pastas vazias deixadas por uma instalação interrompida são liberadas antes dos downloads. Se houver arquivos numa pasta incompleta, o instalador os preserva e indica que é preciso escolher outro destino.

## 4.2.17 — Título e descrição com o contexto do corte

- Ao renderizar uma correção, o SharpClips AI usa o conteúdo do corte inteiro para sugerir título, descrição e hashtags. A transcrição já inclui as correções feitas pelo usuário.

## 4.2.16 — Texto do corte atualizado após corrigir legendas

- Ao renderizar um corte com legendas corrigidas, o SharpClips AI gera novamente o título, a descrição e as hashtags com base no texto revisado.
- Os créditos e o link da fonte acompanham a versão corrigida, que fica disponível para revisão em **Meus cortes**.

## 4.2.15 — Correção de legendas por corte

- Em **Meus cortes**, corrija as legendas por trecho e renderize só o corte editado. A versão corrigida fica disponível para revisão e a versão anterior continua na biblioteca.
- Em **Publicações**, limpe os vídeos enviados do histórico local com confirmação. Os vídeos continuam no YouTube, e a fila e os agendamentos futuros ficam preservados.
- A **Central de IA** informa quando o perfil selecionado passou nos testes de preparação e oferece acesso direto a **Criar cortes**.

## 4.2.14 — Agenda de Shorts e diagnósticos

- Agendamento nativo do YouTube com data e hora, lista de agendamentos confirmados e horários de audiência registrados a partir do YouTube Studio.
- Limpeza da fila de cortes aguardando envio, com confirmação e preservação dos envios em andamento e dos agendamentos já aceitos.
- Diagnóstico revisável para erros do programa, preparação de modelos e instalação, com rascunho de e-mail para o suporte.
- Ícones de CPU, RAM e GPU na Central de IA e ícones transparentes na barra de tarefas e na Área de Trabalho.

## 4.2.13 — Publicações no YouTube Shorts

- Use **Conectar com Google** para autorizar o SharpClips AI no navegador.
- Selecione e revise vários cortes na mesma fila. A fila mantém os cortes pendentes ao atingir um limite do YouTube.

## 4.2.12 — Diagnóstico da instalação

- O registro do instalador identifica a etapa, a operação e o erro original. A tela de falha mostra o caminho do diagnóstico.
- O painel Publicações inclui envio para o YouTube Shorts quando o login do YouTube estiver configurado.
- O ícone do aplicativo na barra de tarefas tem fundo transparente e ocupa mais espaço.

## 4.2.11 — Atualizações pelo aplicativo

- O aplicativo verifica novas versões do Windows ao abrir e permite instalar a atualização em Sobre.
- O formulário de feedback tem espaçamento uniforme e validação no próprio painel.

## 4.2.10 — Feedback e sugestões

- A aba Sobre permite escrever uma mensagem e abrir um rascunho no Gmail com o destinatário e a versão já preenchidos.
- A mensagem também pode ser copiada para o aplicativo de e-mail de sua preferência.


## 3.8.1 — Assistentes e progresso por componente

- Composição contínua com painel de etapas e transições locais.
- Progresso real de downloads, retomada das tentativas existentes e registro dos tempos por fase.
- Confirmação explícita de remoção de dados gerenciados, com preservação de mídia e projetos pelo assistente.

## 3.8.0 — Instalador e desinstalador redesenhados

- Tema escuro em todas as etapas, com órbita contínua e controles nativos redesenhados.
- Confirmações de instalação e remoção com resumo das escolhas.
- Progresso e registro disponíveis durante a instalação e a desinstalação.

## 3.7.9 — Hotfix de abertura e instalação

- Splash com símbolo oficial transparente e animação da referência.
- O atalho de acessibilidade aparece ao usar Tab.
- A navegação mantém a mensagem de verificação da Central de IA.
- Instalador com identidade SharpClips, órbita na abertura e na conclusão e detalhes expansíveis.

## 3.7.8 — Tela de abertura

- A tela de abertura permanece visível por pelo menos 1,5 segundo após a logo carregar. A janela principal abre assim que ela e o tempo de exibição estiverem prontos.

## 3.7.7 — Central de IA e biblioteca

- Central de IA em cinco etapas com verificação real de fala, encoder e pastas e tradução opcional.
- Início compacto, abertura com logo oficial e créditos completos na aba Sobre.
- Encerramento com imagem própria, modelo pronto ou sem cartão. Limpeza opcional de recursos do antigo gerador de imagens em Armazenamento.
- Publicações com envio imediato e agendamentos, seleção em lote na biblioteca e associação de cortes a criadores.
- Instalação com limpeza de backups reconhecidos e desinstalação com escolha de quais dados gerenciados remover.

## 3.7.6 — Personalizador de encerramento

- Composição interativa com movimento, redimensionamento e edição por elemento.
- Arte importada com encaixe visual e reprodução renderizada sob demanda.

## 3.7.5 — Galeria e consolidação

- Demonstrações de legenda enquadradas no texto, com o mesmo movimento do vídeo completo. As amostras em movimento usam a fonte disponível no computador.
- Controles de composição e encerramento mostram os ajustes relevantes para o formato e a base selecionados.
- Diagnóstico, transcrição e seleção indicam a etapa atual. Áudio analisado e quadros codificados usam medidas reais.
- Padrões de painel, botões, foco e navegação reunidos no tema SharpClips.

## 3.7.4 — Assistente de IA e arte final

- Configuração guiada em quatro etapas com revisão dos downloads.
- Arte final com DreamShaper 8 e uma variante LCM rápida que reaproveita Stable Diffusion 1.5.
- NVENC testado separadamente da transcrição, com orientação pelo resultado do encoder.
- Preparação de IA com atividade de transferência, cancelamento e reutilização dos ambientes e modelos preparados.

## 3.7.3 — Recuperação do CUDA

- A Central de IA oferece o instalador oficial da NVIDIA quando detecta a GPU no Windows e os testes de CUDA falham.
- O botão Reiniciar aplicativo reabre o SharpClips AI com as variáveis atualizadas do Windows e executa um novo diagnóstico.
- A recomendação usa CPU quando a aceleração do motor não foi confirmada.

## 3.7.2 — Recuperação de bibliotecas no instalador Windows

- O instalador valida a pasta registrada e abre a recuperação quando ela está indisponível.
- É possível localizar o acervo, reconectar o disco e tentar novamente, criar uma biblioteca separada ou cancelar.
- A localização de um acervo movido oferece atualização confirmada das referências internas com cópia de segurança.
- As mensagens do instalador preservam acentos. Dependências compatíveis são validadas e os caches das marcas anteriores podem ser reutilizados.

## 3.7.1 — Legendas, Central de IA e renderização

- Explosão exibe uma palavra em caixa alta com entrada própria e usa os tempos reais de início e fim. Traduções com tempos por frase exigem outro estilo ou uma faixa alinhada.
- Demos usam o quadro inteiro nos três formatos. A prévia de criação usa fala transcrita quando disponível e aproveita o cache ao mudar a aparência.
- A Central agrupa transcrição, codificação de vídeo e arte. O plano informa pesos, reservas por unidade e alternativas de dispositivo. Qualidade de vídeo é independente do perfil de legendas.
- Chamadas de subprocessos de fundo usam a mesma configuração de console. O diagnóstico de processos por fase registra executável e identificadores.

## 3.7.0 — SharpClips AI

- Atualização da criação de cortes com galeria de legendas, ajustes por idioma e encerramentos com arte própria ou geração local opcional. A composição usada na prévia segue a mesma configuração do MP4.
- Nova identidade SharpClips AI no aplicativo, executável, instalador e atalhos. A biblioteca existente permanece no local validado, com opção de criar uma biblioteca vazia.
- Nova aba Início com primeira configuração, perfis e Central de IA. O perfil só é ativado depois de uma transcrição de teste. O assistente reutiliza os pesos disponíveis e exige autorização para novos downloads ou troca de motor Qwen.
- Preparação, reparo e inventário de modelos ficam em Início. Projetos e conteúdo criativo preservam as preferências do trabalho. A geração de imagens continua independente da transcrição.
- O diagnóstico distingue o Python 3.13 do aplicativo instalado e o Python 3.12 isolado do Qwen. A validação CUDA confirma operações nos adaptadores visíveis e exige que modelo e alinhador usem o mesmo dispositivo.

## 3.6.6 — Rebranding

- Identidade oficial no aplicativo, atalhos, instalador e executável Windows.
- Instalações novas usam os diretórios da SharpClips AI.
- O atualizador reconhece as bibliotecas anteriores por caminho e cria cópias consistentes dos bancos legados vinculados.

# Veytrona Studio 3.6.5

- Créditos finais priorizam arte própria e geração local de imagens. Os modelos prontos ficam numa seção recolhida.
- Componente opcional de geração de fundos com PyTorch e Diffusers, separado da transcrição.
- Assistente com confirmação de download, validação por inferência, progresso, cancelamento e reutilização das artes por canal.
- Seção Avançado em cartões compactos com ajuda no cabeçalho e identificação dos padrões da instalação.

# Veytrona Studio 3.6.4

- Galeria com amostras animadas dos 15 estilos de legenda no mesmo enquadramento comparativo.
- Seletores de idioma com ícones locais e navegação por teclado.
- Personalizador de encerramento com cinco modelos animados, arte própria e ajustes por elemento.
- Meus cortes exibe os status por plataforma e põe a seleção de ZIP em uma linha dedicada.
- Prévia do vídeo com reutilização de renders recentes e cancelamento de pedidos obsoletos.
- Os estilos de canal salvos em versões anteriores continuam disponíveis para os vínculos e as rotas legadas.

# Veytrona Studio 3.6.3

- Criação organizada por vídeo de origem, configuração, legenda, composição, opções avançadas e geração.
- Prévias renderizam na resolução do arquivo final e reduzem só o MP4 entregue à interface.
- Galeria recompilada com os 15 estilos. Marca-texto, Neon, Podcast, Gamer e Shorts receberam ajustes de legibilidade e distinção.

# Veytrona Studio 3.6.2

- Redesign da criação com importação em ondas vetoriais, cápsulas acessíveis, miniatura da origem e controles de identidade agrupados.
- Bibliotecas em cartões com miniaturas reais, seleção para download e exportação em destaque.
- Indicadores de diagnóstico, acompanhamento de geração e transições que respeitam movimento reduzido.

# Veytrona Studio 3.6.1

- Fluxo Criar, Cortes e exportação com prévia maior, galeria de legendas ampliada e indicação de arquivos aceitos na importação.
- Demonstrações pausam ao ocultar a tela ou ativar movimento reduzido. A criação mostra a prontidão da IA, a espera na fila e o percentual reportado pelo motor.
- Diagnóstico do FFmpeg e criação do ambiente Qwen pelo código-fonte reutilizam a flag de execução em segundo plano no Windows. A reprodução do relato Qwen + Ollama em Windows nativo segue pendente.

# Veytrona Studio 3.6.0

- Diagnóstico do NEXUS por categoria, versão do extrator e orientação para nova tentativa.
- Verificação antes da geração, perfis de IA por tarefa e ações que preservam as escolhas do corte.
- Facecam proporcional com preenchimento e zoom. Créditos editáveis com imagem local e prévia no renderizador do MP4.
- Legendas para Shorts, podcast e gamer, além de margem segura, cores, caixa e efeitos.
- Armazenamento local com inspeção, transferência verificada dos arquivos gerenciados e limpeza por lista.
- Novo executável do Windows e transição de instalação com verificação da biblioteca antes de ativar.

# Veytrona Studio 3.5.1

- Galeria de legendas com cartões maiores e demonstrações dos 12 estilos renderizadas com o motor do Studio.
- Prévia do corte em destaque, com modo ampliado, estado de carregamento e indicação de composição, encerramento ou posicionamento.
- Configurações com resumo da preparação do motor escolhido, evidência da transcrição Qwen e disponibilidade da aceleração. Preferências técnicas em opções avançadas.

# Veytrona Studio 3.5.0

- Exclusão individual e em lote de originais e cortes, com confirmação.
- Troca de vídeo disponível durante a geração, mantendo a tarefa consultável em Tarefas.
- Posicionamento manual da logo e das legendas pelo quadro de saída, com ponteiro ou teclado.
- Menus de configuração sem atalhos legados duplicados. Compatibilidade por endereços existentes.
- Instalador com escolha da pasta do programa e opção de biblioteca vazia separada.

# Veytrona Studio 3.4.0 · Gerador automático de cortes

- Abre diretamente em Criar cortes, com Meus vídeos e Meus cortes na navegação.
- Inclui os 12 estilos de legenda, os dois idiomas e os controles de facecam, logo e créditos na criação.
- Presets de canal e arquivos de logo são capturados por tarefa. O cartão de créditos usa a logo do canal.
- A galeria permite abrir um ajuste de trecho, salvar uma nova versão, baixar o MP4 ou baixar o lote em ZIP.
- Projetos de montagem anteriores continuam acessíveis em Configurações. Qwen3-ASR e seu ambiente permanecem compatíveis.

# Veytrona Studio 3.3.0 · UX Reset

- Início compacto, quatro destinos principais e Publicar opcional. Central de tarefas acessível pelo cabeçalho.
- Criar com origem por arquivo, biblioteca ou link, prévia do vídeo, cinco opções rápidas e revisão automática da rodada atual.
- Projetos reúne montagens, originais, cortes e MP4 exportados. Cortes podem ser baixados individualmente ou em ZIP.
- Editor Pro com controles separados de enquadramento, legendas, identidade e exportação.
- Estúdio de Legendas com galeria de 12 estilos renderizados, ajustes rápidos e presets aplicáveis por canal, projeto ou como padrão.
- Preferência de Qwen3-ASR, dispositivo e política de fallback preservadas por tarefa. Ambientes de modelos e dependências Windows reaproveitados.

# Veytrona Studio 3.2.0

- Nova área de trabalho, navegação por etapas de trabalho, controles redesenhados e transições que respeitam a preferência de movimento do sistema.
- Editor Pro restaurado para projetos existentes e novos, com linha do tempo, divisão, desfazer/refazer, seleção por trecho de fala e exportação.
- Criação com IA em um fluxo por vídeo. Trecho de busca, quantidade, tipo de conteúdo, proporção e opções de legenda acompanham cada trabalho.
- Estúdio de Legendas com doze estilos, prévias FFmpeg, presets e transcrição de vídeo inteiro. Idioma falado e idioma de saída são configurados separadamente.
- Enquadramento por rastreamento de um rosto ao longo do trecho, com retorno ao quadro inteiro quando a trajetória é inconclusiva.
- Assistente de Qwen3-ASR, preparo retomável, comparação das preferências e prova CUDA estrita. Homologação em Windows nativo pendente.

# Veytrona Studio 3.1.0 · Qwen3-ASR

- Qwen3-ASR inicia pelo motor escolhido. **Falhar sem substituir** interrompe o trabalho quando o ambiente, os pesos ou o dispositivo obrigatório falham.
- A autorização para usar Whisper e a autorização para usar CPU após escolher CUDA são independentes.
- **Sistema e IA** prepara um Python 3.12 x64 isolado, PyTorch e pesos verificados mediante confirmação. A validação usa até 12 segundos de um vídeo importado e mostra o modelo e o dispositivo efetivos.
- Tarefas em andamento mantêm a configuração de transcrição registrada ao entrar na fila ou começar o processamento.

# Veytrona Studio 3.0.0 · Cortes e legendas

- Produção centrada em importação, análise, legendas e revisão. O Editor de montagem saiu da navegação.
- Detector de facecam com verificação em quadros distintos, busca de bordas e conferência em um vídeo importado.
- Presets com ações distintas para salvar, carregar e aplicar. Encerramento com prévia MP4, paletas, textos e posição configuráveis.
- **Sistema e IA** reúne motor de legendas, Diretor, diagnóstico e desempenho. Nova paleta, transições discretas e suporte à preferência de movimento reduzido.
- NEXUS mostra quando o YouTube solicita sessão e oferece abertura no navegador padrão e importação de arquivo.
- Agendamento diferencia o envio do horário confirmado. A opção local indica quando o computador precisa ficar ligado.
