## Tagmar 3ER Oficial — 2.7.0-v14.1-official.61

- O nível comprado de cada Grupo de Armas fica limitado ao Estágio do personagem, por pontos e por sorteio.

- Compêndio pesquisável de Caracterizações com 203 traços em 19 grupos e a regra de aquisição. Na aba Biografia, use Escolher Caracterizações para registrar traços, variantes e custos nas fichas por pontos e por sorteio.

- Grupos de Armas na aba Combate, entre a busca e os ataques, em fichas por pontos e por sorteio. Cada sigla abre a lista de armas do Compêndio.

- As descrições das fichas de itens agora acompanham a altura da janela, aproveitando o espaço abaixo. Textos longos continuam com rolagem.
- Ajuste aplicado às fichas equivalentes de magias, habilidades, técnicas, armas, defesas, pertences, raças, profissões e transportes, incluindo o tema de livro.
- Corrigida a posição dos controles dos desenhos e textos no mapa.
- Compêndios e mídias preservados, incluindo todos os arquivos de Terras Selvagens.

**Atualizar:** na configuração inicial do Foundry, feche o mundo, abra **Sistemas de jogo** e use **Verificar atualizações / Atualizar** no sistema instalado. Depois abra o mundo e recarregue o navegador dos participantes.

Foundry VTT 14.370. O [Gerador de Personagens, PNJs e Criaturas 0.3.1](https://github.com/piratabarba-blip/modulos_foundry/tree/v14/tagmar-personagens) já está disponível como módulo opcional; atualize-o separadamente em **Módulos adicionais**.

---

<!-- tagmar-beta-migration-notice -->

### Gerador de Personagens, PNJs e Criaturas 0.3.0 — módulo sugerido

Na versão 0.3.0: criação pelo Livro de Criaturas 3.02, habilidades agrupadas nas quatro abas, estágio até 50, VB direta, componentes compactos e buscas sem cópias repetidas.

Além de personagens e PNJs profissionais, o gerador permite **adaptar criaturas do compêndio** e **criar uma criatura do zero**. Configure estágio, porte, grupo, inteligência, magia, anatomia e afinidade. Escolha armas, armaduras, ataques naturais, habilidades, técnicas, magias e pertences; complete aleatoriamente apenas os blocos desejados e preserve as escolhas com cadeados.

As sugestões de criaturas são **extraoficiais e revisáveis pelo mestre**. Os totais usam a ficha PNJ do sistema instalado. O módulo cria uma cópia nova somente após confirmar; os compêndios e as fichas originais são preservados. No Oficial, utiliza apenas o catálogo e as imagens dessa edição.

Instale ou atualize em **Configuração → Módulos adicionais**, usando o [manifesto permanente](https://raw.githubusercontent.com/piratabarba-blip/modulos_foundry/v14/tagmar-personagens/module.json). Ative o módulo em **Gerenciamento de Módulos** e abra o atalho dourado do gerador na barra esquerda. Consulte o [guia completo](https://github.com/piratabarba-blip/modulos_foundry/tree/v14/tagmar-personagens).

Esta versão do sistema atualiza a recomendação para o Gerador 0.3.0 e mostra um aviso exclusivo do mestre se ele estiver ausente, antigo ou inativo. O aviso tem Lembrar depois e Não lembrar desta versão. O módulo continua opcional; não é instalado automaticamente. As regras, mídias e compêndios do sistema permanecem iguais.

### Gerador de Personagens e PNJs — instalação sugerida

O [Tagmar — Gerador de Personagens e PNJs](https://github.com/piratabarba-blip/modulos_foundry/tree/v14/tagmar-personagens) é um módulo **opcional para o mestre**, compatível com o XXX e o 3ER Oficial. Escolha raça, profissão, estágio e especialização; confira atributos, habilidades, técnicas, magias e kits de pertences em uma prévia. Cadeados preservam as escolhas ao sortear novamente. O botão **Criar ficha no mundo** conclui a criação após sua revisão.

Na tela de configuração do Foundry, vá a **Módulos → Instalar módulo** e cole o [manifesto de instalação do gerador](https://raw.githubusercontent.com/piratabarba-blip/modulos_foundry/v14/tagmar-personagens/module.json):

```text
https://raw.githubusercontent.com/piratabarba-blip/modulos_foundry/v14/tagmar-personagens/module.json
```

Depois, ative o módulo em **Gerenciamento de Módulos** e abra o atalho dourado de pessoa com + na barra esquerda. Também pode abrir pelas configurações do módulo. Não exige módulos adicionais; usa os compêndios e cálculos do sistema ativo. A versão 0.3.0 também adapta criaturas e permite construir uma nova ficha com ataques e proteções naturais.

### Versão 2.7.0-v14.1-official.56

## Gerador de personagens e ferramentas Tagmar

- Gerador de Personagens e PNJs como instalação **opcional recomendada**, com link no README e no manifesto.
- 50 técnicas e 10 pastas de listas de aquisição ATS: Berserker, Feiticeiro, Trapaceiros, Caçadores de Recompensa, Duelistas e Guardas. Acréscimo com origem e custos identificados; registros existentes preservados. Técnicas exclusivas usam resolução manual.
- Tesouros no padrão escuro/dourado do Viagens: cabeçalho, título, ações lado a lado e alça de redimensionamento dourada.
- Viagens 1.1.1 recomendado, incluindo o minimapa de consulta dos jogadores e reposicionamento sem avançar o relógio.

Foundry VTT 14.370. Oficial mantém seus próprios ícones e restrições; Tagmar FX continua exclusivo do XXX. Os compêndios permanecem dentro dos sistemas. Nenhum mundo ou arquivo pessoal é distribuído.


### Versão 2.7.0-v14.1-official.55

## Tesouros: mais opções para o sorteio

- **Adicionar tipo:** combine categorias de objetos para sortear entre elas; cada linha pode ser removida.
- **Adicionar família:** combine famílias, repertórios e escolas/origens de magia. As linhas formam um único repertório, sem duplicar magias nem aumentar a capacidade dos objetos.
- **Propriedades do item:** mantenha o sorteio atual ou escolha Bônus mágico, Magias, Focus, Resistência à Magia e Absorção por caixas de seleção. Os valores continuam sorteados de acordo com o Tipo de tesouro. Só as propriedades marcadas são incluídas, respeitando as compatibilidades e o catálogo habilitado.
- **Mínimo de magias por item:** 0 mantém o sorteio atual; 1 garante pelo menos uma magia; 2 garante duas nos objetos compatíveis. Poções, óleos, elixires e unguentos continuam limitados a uma magia. Filtros sem repertório suficiente geram um aviso.
- Escolhas de filtros e propriedades permanecem na janela após gerar a prévia. Restaurar padrão limpa essas escolhas.
- Avisos antigos da seção Magias removidos para simplificar a leitura.

A quantidade de objetos continua sendo sorteada. Magias, níveis, usos e valores dos poderes continuam aleatórios; escolhas exatas e a cesta de moedas e itens permanecem na aba Tesouros específicos.

Compatibilidade verificada mantida em Foundry VTT 14.370. Os compêndios, imagens, dados pessoais e dependências mantêm o conteúdo da versão anterior. No Oficial, as restrições de conteúdo e licenciamento continuam preservadas.


### Versão 2.7.0-v14.1-official.54

## Atualizações dos módulos e recomendações

Compatibilidade verificada com Foundry VTT 14.370. Atualize o Grande Calendário para 1.1.8 e o Viagens e Expedições para 1.1.0 para usar a base fixa dos painéis e o minimapa de consulta mais leve.

Viagens e Expedições e Token Action HUD Tagmar aparecem como módulos sugeridos na janela de dependências ao instalar ou atualizar o sistema; selecione os que faltarem. O HUD mantém sua dependência do Token Action HUD Core. Módulos opcionais continuam opcionais.

Os compêndios continuam dentro do sistema. Esta versão preserva suas regras e conteúdos, incluindo os pesos já publicados. Dados, rotas e transportes personalizados continuam no mundo da mesa. Faça cópias de suas mídias pessoais dentro do mundo ou em uma pasta própria de Data, fora de systems/ e modules/.

O Oficial mantém suas restrições: nenhum FX exclusivo do XXX ou imagens adicionais foi incluído.

> [!IMPORTANT]
> **Instalou a prévia de Combate em Grande Escala? Confira sua versão.**
>
> Na tela inicial do Foundry, abra **Sistemas de Jogo** e confira o número no cartão do sistema. Se aparecer **`2.7.0-v14.1-official.43-beta.1`** ou outro número com **`beta`**, você está usando uma prévia. A versão definitiva publicada em 02/11/2026 é **`2.7.0-v14.1-official.49`**.
>
> Para sair da beta com manifesto fixo, copie o [manifesto permanente](https://raw.githubusercontent.com/piratabarba-blip/tagmar3er-oficial/refs/heads/main/system.json), abra **Instalar Sistema → URL do Manifesto**, cole o endereço e instale. Faça isso uma única vez; as próximas versões poderão ser recebidas pelo botão **Atualizar**.
>
> **Não desinstale o sistema nem apague mundos ou fichas.** Faça backup do mundo antes de atualizar. Quem já usa o manifesto permanente pode atualizar normalmente; quem instalar agora por ele recebe a versão atual.
<!-- /tagmar-beta-migration-notice -->

# Tagmar 3ER Oficial para Foundry VTT 14

### Foundry VTT 14.370 — 05/11/2026

Compatibilidade verificada com Foundry VTT 14.370.

- O gerador de tesouros separa itens aleatórios e tesouros específicos. Monte itens com propriedades, magias e quantidades escolhidas e reúna-os numa cesta antes de criar o conjunto.
- A integração com Polyglot 2.10.4 volta a registrar os idiomas corretamente.
- A leitura de descrições de tesouros evita requisições de imagens da página de origem.
- Os controles dos Tiles voltam a ficar alinhados ao lado da peça.
- A sincronização de consequências ignora fichas temporárias já substituídas por uma transformação.


### Atualização validada de 04/11/2026 — Críticos e consequências

Atualização validada na mesa para Foundry VTT 14.369.

- Consequências de crítico e falha crítica aplicáveis aos tokens selecionados. O mestre escolhe e pode ajustar a consequência conforme o alvo e a situação.
- Categorias recolhíveis no cartão do chat, com descrição, aplicação e desfazer. Selecionar o token é suficiente; não exige marcá-lo como alvo.
- Consequências na aba Efeitos, com descrição, penalidade, estados e prazos acompanhados pelo calendário. Curar ou encerrar retira os ajustes correspondentes, preservando os bônus manuais e os outros efeitos.
- Ajustes sem indicação específica afetam somente combate. Prazos diferentes de uma mesma consequência são controlados separadamente.
- Percentuais 25%, 50%, 75% e 100% clicáveis nos cartões de dano crítico, usando a aplicação normal de dano nos tokens selecionados. Cartões antigos também recebem a apresentação compacta.

Os dados dos compêndios e as mídias distribuídas são os mesmos da versão anterior. A edição Oficial mantém suas dependências, licenciamento e restrições de conteúdo, sem Tagmar FX ou imagens exclusivas do XXX.

Atualize pelo manifesto permanente. Guarde arquivos pessoais na pasta do mundo ou em outra pasta de dados própria, fora das pastas de sistemas e módulos, e faça backup do mundo antes de atualizar.


Implementação comunitária do **Tagmar 3** para o Foundry Virtual Tabletop 14, acompanhada de compêndios oficiais sincronizados com as fontes públicas do projeto Tagmar.

Este guia apresenta a instalação, o primeiro personagem, o conteúdo dos compêndios e as integrações da edição oficial. A referência desta documentação é a versão **2.7.0-v14.1-official.49**, com identificador **`tagmar3er-oficial`**.

### Atualização validada de 02/11/2026

Atualização validada no Foundry VTT 14.369.

- Tradução do Carousel Combat Tracker para português quando o módulo estiver ativo; comandos laterais sempre visíveis, respeitando as permissões do módulo.
- Nomes dos tokens posicionados abaixo das barras visíveis do Bar Brawl. A opção do sistema permite restaurar a posição nativa.
- Rolagens de combate, habilidades e operadores de veículos reconhecem ajustes temporários de efeitos, preservando os bônus manuais.

A edição Oficial mantém suas restrições de conteúdo e licenciamento. Tagmar FX continua exclusivo do XXX e não é dependência do Oficial.

Atualize pelo manifesto permanente e depois atualize os módulos. Os compêndios, imagens e licenças desta versão são idênticos aos da publicação anterior. Arquivos pessoais devem ficar fora das pastas de sistemas e módulos, por exemplo na pasta do mundo.

### Atualização anterior de 02/11/2026 — HUD opcional

O **Token Action HUD Tagmar 0.1.0** passa a ser recomendado como módulo opcional. Quem quiser uma barra de ataques, habilidades, magias e testes do token pode [instalar pelo manifesto](https://raw.githubusercontent.com/piratabarba-blip/modulos_foundry/v14/token-action-hud-tagmar/module.json). O HUD exige **Token Action HUD Core 2.1.2 (série 2.1)**, que depende de **socketlib**. Ative os três no Gerenciador de Módulos do mundo; desative o Token Action HUD antigo se estiver ativo.

O sistema continua funcionando sem o HUD. Esta versão altera somente o manifesto e este guia; mantém código, regras, compêndios, imagens e licenças da versão anterior.

### Atualização de 30/10/2026

Os atalhos de rolagem, tabelas de ações e resistências, calendário, votação e tesouros ficam fixos na coluna principal da esquerda, com borda dourada. Quando o módulo Viagens e Expedições estiver ativo, seu atalho aparece no fim desse grupo, também dourado. As permissões originais de cada ferramenta são respeitadas.

A opção **Mapa — atalhos fixos na barra esquerda**, nas configurações do sistema, vem ligada e pode ser desmarcada para restaurar a organização anterior. A preferência é individual por cliente. Os atalhos abrem as ferramentas sem trocar a camada ativa; em telas pequenas, a coluna aceita rolagem.

Esta atualização não instala nem publica o módulo Viagens, que continua em teste. Não há mudanças em regras, compêndios, imagens, licenças ou dependências.

### Atualização de 29/10/2026

Correções do chat de dano e atualização das rotinas compartilhadas de resistência e críticos. O Tagmar FX continua exclusivo da edição XXX.

Atualize também **Grande Calendário 1.1.3** e **Gestão de Munições 1.2.3-v14.1**. O relógio automático do calendário pausa durante o combate para evitar descontar o tempo duas vezes; cada rodada continua valendo 15 segundos. A janela de munições aceita Enter nos campos sem erro nem fechamento.

Os compêndios e as mídias distribuídas são os mesmos da versão anterior.

### Ferramentas de mapa

Integradas ao sistema, sem instalar outro módulo:

- **Mover a barra de macros:** arraste pela alça de pontos à esquerda da hotbar. O botão de seta curva restaura a posição original. A posição fica salva neste navegador, separadamente por usuário e mundo, e se ajusta ao tamanho da janela e à escala da interface. A alça também aceita as teclas de seta; Esc cancela um arraste.
- **Reorganizar macros:** com a hotbar desbloqueada, arraste o ícone de uma macro para outro espaço. O Foundry move o atalho ou troca os atalhos quando o destino está ocupado. Arrastar itens para criar macros de rolagem Tagmar continua funcionando.

- **Escala da imagem em grupo:** selecione os tokens, deixe o mouse sobre o mapa e segure **G + roda**. Sem seleção, ajusta o token sob o mouse. Mantém o espaço ocupado na grade, posição, proporções e espelhamento. Cada passo aumenta ou diminui proporcionalmente a escala; não iguala tokens de tamanhos diferentes.
- **Restaurar escala:** **G + 0** (zero superior ou numérico) recupera a escala guardada antes do primeiro ajuste. A referência fica no token da cena e permanece após recarregar. Não altera o token de protótipo nem a ficha do ator.
- **Apontador:** segure **P** com o mouse sobre o mapa para mostrar a manopla dourada aos participantes na mesma cena e andar. Solte para esconder. Não move câmeras nem revela áreas do mapa. O apontador desaparece também ao sair da janela ou trocar de cena; uma mensagem perdida expira em cerca de 1,6 segundo.
- **Barras do Bar Brawl:** em **Configurações do jogo → Tagmar → Mapa — exibição das barras (Bar Brawl)**, escolha configuração individual (padrão), somente ao passar o mouse ou mouse/seleção. A escolha vale para todos os tokens do mundo e para todos os participantes. Preserva barras secretas, permissões de dono/mestre e restrições de barra cheia, vazia ou em combate. Nos dois modos globais, Alt sozinho não revela todas as barras. Voltar à configuração individual restaura o comportamento original sem regravar tokens ou recarregar o mundo. A integração requer Bar Brawl ativo e atua nas barras do mapa 2D; não altera os campos de recursos no HUD nem as fichas.

Em **Configurações do jogo → Tagmar**, procure as opções iniciadas por **Mapa**: ativação de cada recurso, autorização de jogadores para usar o apontador, passo da escala e formato Manopla dourada/Seta. As teclas **G**, **P** e de restauração podem ser remapeadas em **Configuração de controles**. **Ajustar e restaurar a escala com esta ferramenta é exclusivo do mestre**, inclusive em tokens pertencentes a jogadores. Todos veem o apontador; jogadores autorizados a apontar também precisam da permissão nativa de pings.

A escala fica entre 20% e 500% nos dois eixos; proporções já fora dessa faixa que não possam ser preservadas são ignoradas. A roda sobre formulários ou sem G pressionado permanece inalterada. G pode ser remapeado em Configuração de controles caso haja um atalho personalizado concorrente.

Recursos validados com testes automatizados e confirmados em sessão real de Foundry 14.369 pelo mantenedor.

## Veículos e armas de guerra

Crie um ator **Veículo / Máquina** para embarcações, carroças e máquinas de guerra. A ficha usa ABS, ARM, VB, tripulação, pertences e biografia, com o mesmo padrão visual das demais fichas.

Na aba **Combate**, monte itens **Arma de Guerra**, configure a defesa e os ajustes e clique no nome da arma para atacar. Vincule vários personagens às armas e manobras, com busca por nome e habilidade, e escolha quem fará cada teste; os vínculos mostram nível e total atual. O mestre também pode informar um total manual.

Este recurso é uma **adaptação extraoficial**, com valores definidos pela mesa. [Consulte o guia de veículos e armas de guerra](docs/veiculos.md).

## Índice

- [Instalação e primeiro mundo](#instalação-e-primeiro-mundo)
- [Primeiros passos com as fichas](#primeiros-passos-com-as-fichas)
- [Compêndios incluídos](#compêndios-incluídos)
- [Módulos obrigatórios](#módulos-obrigatórios)
- [Como usar os módulos Tagmar](#como-usar-os-módulos-tagmar)
- [Integrações opcionais](#integrações-opcionais)
- [Tesouros em Tagmar](#tesouros-em-tagmar)
- [Atualização e solução de problemas](#atualização-e-solução-de-problemas)
- [Autoria e histórico](#autoria-e-histórico)
- [Licenciamento e conteúdo](#licenciamento-e-conteúdo)

## Instalação e primeiro mundo

### 1. Confira os requisitos

- Foundry VTT **14**, verificado pelo pacote na compilação **14.369**. Esta versão do sistema não declara suporte às gerações anteriores nem à V15.
- Acesso de administrador para instalar pacotes e de Mestre para configurar o mundo.
- Uma instalação licenciada do Foundry. O sistema Tagmar é gratuito; a licença do Foundry é separada.
- Backup dos mundos e dos arquivos de campanha antes de atualizar qualquer instalação existente.

**Já possui um mundo antigo?** O identificador anterior, `tagmar3er_oficial`, é diferente do atual, `tagmar3er-oficial`. Instalar o novo pacote não converte mundos antigos. Mantenha a instalação anterior para esses mundos e não renomeie pastas nem edite somente o `world.json`. Consulte o [plano de transição](docs/transicao-identificador.md).

### 2. Instale o sistema

1. Na tela inicial do Foundry, abra **Sistemas de Jogo / Game Systems**.
2. Clique em **Instalar Sistema / Install System**.
3. Em **URL do Manifesto / Manifest URL**, cole o endereço abaixo.
4. Clique em **Instalar** e aceite a instalação das dependências oferecidas.

```text
https://raw.githubusercontent.com/piratabarba-blip/tagmar3er-oficial/main/system.json
```

Use esse endereço para acompanhar as atualizações do oficial. Ele é um manifesto JSON, não o endereço da página do GitHub nem um ZIP. A instalação por manifesto pode ser usada independentemente de o sistema já aparecer na busca do catálogo.

Para instalar esta versão específica, use o [manifesto da 2.7.0-v14.1-official.49](https://github.com/piratabarba-blip/tagmar3er-oficial/releases/download/v2.7.0-v14.1-official.49/system.json). Para acompanhar as próximas atualizações, prefira o manifesto permanente acima.

### 3. Crie e abra um mundo

1. Vá a **Mundos de Jogo / Game Worlds → Criar Mundo / Create World**.
2. Informe um nome e selecione **Tagmar 3ER Oficial** como sistema. Se houver duas instalações com o mesmo título, confira o identificador `tagmar3er-oficial` antes de continuar.
3. Crie o mundo, inicie-o e entre como Mestre.
4. Um mundo sem cenas recebe uma **Cena Inicial** neutra. Ela não é um mapa de aventura: serve de área inicial para colocar tokens e testar as fichas.

### 4. Ative os módulos no mundo

Abra **Configurações do Jogo → Gerenciamento de Módulos**, confira os oito [módulos obrigatórios](#módulos-obrigatórios), ative-os e salve. Aceite a recarga solicitada.

Instalar um módulo e ativá-lo em um mundo são etapas diferentes. Se faltar alguma dependência, volte à tela inicial, entre em **Módulos Complementares → Instalar Módulo** e use o manifesto da tabela abaixo. Os nomes dos menus podem variar conforme a tradução do Foundry.

Os procedimentos gerais também estão nos guias do Foundry: [instalar sistemas e criar mundos](https://foundryvtt.com/article/tutorial/) e [gerenciar módulos](https://foundryvtt.com/article/modules/).

## Primeiros passos com as fichas

### Crie um personagem

1. Na aba **Atores**, clique em criar um ator e escolha o tipo **Personagem**.
2. Abra **Compêndios → Tagmar — Criação de Fichas (Edição Sincronizada)**.
3. Localize a raça e a profissão desejadas e arraste os itens para a ficha.
4. Acrescente habilidades, grupos/armas de combate, técnicas, magias, defesas e pertences conforme as escolhas permitidas pelas regras.
5. Confira atributos, estágio, níveis, recursos e equipamento. As somas e rolagens automatizadas auxiliam o preenchimento; não substituem as escolhas de criação nem a conferência do Mestre.
6. Nas permissões do ator, dê ao jogador controle de sua ficha. Nas configurações do usuário, atribua o personagem correspondente.
7. Arraste o ator da lista para a cena para criar seu token.

As fichas organizam atributos e recursos na parte básica e possuem áreas de **Habilidades, Combate, Magia, Pertences e Efeitos**, além das informações de interpretação. Use os controles de rolagem da ficha para enviar os resultados ao chat.

Para uma criatura pronta, importe uma ficha do compêndio **Criaturas de Tagmar** para Atores e arraste-a para a cena. Há também os tipos de ator **NPC** e **Inventario**; este último é destinado a fichas de inventário, não a personagens de jogador.

### Quantidade e inventário

Um pertence pode representar várias unidades: por exemplo, um único item **Tochas** com **Quant: 10**. A quantidade fica no campo `system.quant`. Altere a cópia que pertence ao personagem, não apenas o item de referência no compêndio.

Não confunda quantidade, peso e texto descritivo. Escrever “10 unidades” na descrição não altera o campo Quant. O consumo por módulos precisa apontar para o campo numérico correto.

### Ajustes úteis do sistema

Em **Configurações do Jogo → Configurar o Jogo → Tagmar 3ER Oficial**, confira:

- **Ficha:** aparência da ficha, incluindo as opções Sem Imagem, Tema Escuro e Tema Foundry.
- **Barras automáticas (Bar Brawl):** cria barras ao criar tokens de Personagem, NPC ou ambos. Alterar essa opção não equivale a reconstruir os tokens já existentes.
- **Setar Def. Oponente ao marcar target:** com seu token controlado, marcar um oponente como alvo permite preencher sua defesa automaticamente.
- **Modificar ajuste manualmente:** quando ativado, desliga o cálculo automático dos ajustes da ficha de Personagem. Deixe desativado se quiser esse cálculo automático.
- **Tamanho da fonte do chat**, **Dados coloridos (Dice So Nice)** e **PopOut TurnOrder automático:** preferências de apresentação.

Algumas opções são individuais por usuário; outras, como as barras automáticas e o ajuste manual, são do mundo.

## Compêndios incluídos

O pacote contém **nove compêndios**. As quantidades abaixo foram conferidas nos bancos da official.38 e contam documentos principais, sem somar pastas, páginas de diários ou itens internos das criaturas.

| Compêndio | Conteúdo e finalidade | Quantidade |
| --- | --- | ---: |
| **Tagmar — Criação de Fichas (Edição Sincronizada)** | Raças, profissões, habilidades, combate, defesas, técnicas, magias, pertences, transportes e material de apoio para criaturas. | 1.568 itens |
| **Reino de Tagmar — Referências Oficiais (Edição Sincronizada)** | Reinos, regiões, povos, culturas, deuses, calendário, história, cronologias e organizações. | 46 diários |
| **Objetos Mágicos — Itens Oficiais (Edição Sincronizada)** | Objetos para adicionar às fichas: joias, vestimentas, armas, proteções, cetros, cajados, poções, elixires e outros objetos. | 137 itens |
| **Objetos Mágicos — Guia e Regras (Edição Sincronizada)** | Introdução, orientações e referências do catálogo de objetos mágicos. | 10 diários |
| **O Império — Referências Oficiais (Edição Sincronizada)** | Povos, cidades-estado, Império Aktar, deuses, cronologia, tradições mágicas, organizações e guias de criação de personagem. | 26 diários |
| **Criaturas de Tagmar — Edição Oficial Sincronizada** | Fichas de NPCs organizadas por famílias de criaturas, prontas para importar e adaptar à aventura. | 414 atores |
| **Registro de Datas** | Datas sagradas e profanas para consulta durante a campanha. | 56 diários |
| **Terras Selvagens — Criação de Fichas (Edição Sincronizada)** | Raças, profissões, magias, combate, defesas, pertences e técnicas dessa região. | 963 itens |
| **Terras Selvagens — Regras (Edição Sincronizada)** | Criação de personagens, caracterizações, regiões mágicas, equipamentos e novas armas. | 5 diários |

### Onde procurar cada tipo de conteúdo

**Criação de Fichas** está dividido em pastas de Raças, Profissões, Habilidades, Combate, Defesa, Técnicas de Combate, Magias, Magias Ancestrais, Magias Perdidas, Pertences e Afins e material de apoio à criação de criaturas. Seus documentos são:

- 6 raças e 6 profissões;
- 42 habilidades e 132 técnicas de combate;
- 210 itens de combate e 35 defesas;
- 776 documentos de magia;
- 320 pertences e 41 transportes.

**Terras Selvagens** acrescenta 7 raças, 7 profissões, 321 documentos de magia, 127 itens de combate, 86 defesas, 413 pertences e 2 técnicas. Os números são registros do compêndio: não significam necessariamente magias diferentes, pois podem existir entradas por nível ou variação.

**Criaturas** reúne animais, animais gigantes e sombrios, dragões, dragões imperiais, hidras, elementais, licantropos, mortos-vivos, monstros, raças civilizadas, selvagens e gigantes, além de criaturas artificiais, vegetais, divinas, infernais, místicas e de Dartel. O pacote utiliza ícones/representações genéricas do Foundry; não inclui uma coleção de retratos ilustrados exclusivos para cada criatura.

Os diários são material de consulta. Arrastar um diário do Império para a ficha não o transforma em uma raça ou magia utilizável: para isso, procure o documento do tipo Item nos compêndios de criação.

### Como usar sem alterar o material de referência

- Abra um compêndio e pesquise o nome do conteúdo desejado.
- Para equipar um personagem, arraste o item para a ficha. Para uma criatura, importe o ator para o mundo.
- Para personalizar conteúdo, trabalhe na cópia importada no mundo. Evite desbloquear e editar os compêndios distribuídos com o sistema: uma atualização pode substituir esses arquivos.
- Importe somente o necessário. Não é preciso copiar todos os compêndios para começar uma aventura.
- **Criaturas** e **Registro de Datas** são inicialmente restritos ao Mestre no manifesto. Compartilhe apenas o conteúdo que desejar disponibilizar aos jogadores.

Consulte também o [guia de compêndios do Foundry](https://foundryvtt.com/article/compendium/).

## Módulos obrigatórios

Estes **oito módulos são declarados como dependências pelo sistema**, não apenas sugestões. Os links abrem os manifestos usados na distribuição compatível; copie o endereço do link para **Instalar Módulo → URL do Manifesto** quando precisar instalar manualmente.

| Módulo | Função | Versão de referência | Manifesto |
| --- | --- | --- | --- |
| **Bar Brawl** | Barras de recursos nos tokens; integração com a criação automática de barras do Tagmar. | **1.9.3.1**, mínimo exigido | [Instalar](https://raw.githubusercontent.com/piratabarba-blip/modulos_foundry/v14/barbrawl/module.json) |
| **libWrapper** | Biblioteca de integração entre recursos e módulos. | 1.13.5.1 | [Instalar](https://raw.githubusercontent.com/piratabarba-blip/modulos_foundry/v14/lib-wrapper/module.json) |
| **Dice So Nice** | Dados 3D e cores dos resultados nas rolagens do sistema. | 6.2.9 | [Instalar](https://raw.githubusercontent.com/piratabarba-blip/modulos_foundry/v14/dice-so-nice/module.json) |
| **socketlib** | Biblioteca de comunicação utilizada por módulos. | v1.1.4 | [Instalar](https://raw.githubusercontent.com/piratabarba-blip/modulos_foundry/v14/socketlib/module.json) |
| **Polyglot** | Idiomas no chat, com provedor de línguas registrado pelo Tagmar. | 2.9.2 | [Instalar](https://raw.githubusercontent.com/piratabarba-blip/modulos_foundry/v14/polyglot/module.json) |
| **Tagmar Gestão de Munições** | Cadastro e compartilhamento de reservas de munição entre armas. | **1.2.2-v14.1**, mínimo exigido | [Instalar](https://raw.githubusercontent.com/piratabarba-blip/modulos_foundry/v14/tagmar-ammu-nation/module.json) |
| **Tagmar Transações** | Envio de pertences para outro jogador conectado e com personagem atribuído. | **1.2.3-v14.1**, mínimo exigido | [Instalar](https://raw.githubusercontent.com/piratabarba-blip/modulos_foundry/v14/tagmartrade/module.json) |
| **Tagmar — Grande Calendário** | Calendário, dia/noite, clima, vento, luas e marés. | **1.1.3**, mínimo exigido | [Instalar](https://raw.githubusercontent.com/piratabarba-blip/modulos_foundry/v14/tagmar-calendario/module.json) |

Versões de referência não são uma promessa de compatibilidade com qualquer versão futura. Use os manifestos declarados pelo sistema e confira as notas antes de trocar uma distribuição. A edição indicada do **Bar Brawl** inclui uma correção para atualizações parciais de token, relevante para efeitos de iluminação.

Os módulos de terceiros preservam seus autores e suas licenças originais. Estar nesta tabela não transfere sua autoria aos mantenedores do sistema.

## Como usar os módulos Tagmar

### Gestão de Munições

1. Na ficha de **Personagem**, abra **Combate → Gestão de munições**.
2. Cadastre o nome da munição e a quantidade disponível, por exemplo, “Flechas comuns” e `20`.
3. Abra a edição de uma arma da ficha e selecione a munição no campo acrescentado pelo módulo.
4. Armas vinculadas ao mesmo cadastro compartilham a reserva. Confira o desconto ao realizar um ataque que use essa munição.
5. Para corrigir ou repor o estoque, cadastre o mesmo nome com o **novo total**. Esse valor substitui o saldo; não é um acréscimo automático.

Esse cadastro de munição é separado da quantidade dos pertences usada pelo Light Sources.

### Transações

1. Os jogadores precisam estar conectados, com seus personagens atribuídos nas configurações dos usuários.
2. Na aba **Pertences**, use o ícone **Mandar para amigo** ao lado do item.
3. Escolha o jogador destinatário e uma quantidade positiva, sem exceder o estoque, e clique em **Enviar**.
4. Confira as duas fichas. A quantidade enviada é retirada da origem e incluída no personagem atribuído ao destinatário. Ao enviar todo o estoque, o item é removido da ficha de origem.

O seletor de destinatários não inclui usuários offline, sem personagem atribuído ou Mestres. Teste inicialmente com um item comum de baixo valor e não use esta função como substituto de um backup.

### Grande Calendário

**Módulo recomendado: Tagmar — Grande Calendário 1.1.3**, verificado no Foundry **14.369**. Ele já integra as dependências obrigatórias deste sistema; esta recomendação destaca os recursos disponíveis e não altera os requisitos de instalação.

- Dia/noite gradual, estações e clima por bioma, latitude e altitude.
- Velocidade e direção do vento, fases/movimentos das três luas e marés lunares.
- Clima e marés sempre visíveis no calendário, mesmo sem efeitos meteorológicos no mapa.
- Região climática preenchida automaticamente pelo **título do mundo**: cenas com os mesmos parâmetros geográficos compartilham a previsão.
- Em **Configurar cena → Ambiente**, marque **Mapa interno — somente dia e noite** para suspender os efeitos meteorológicos no mapa e manter as informações no calendário.

Na primeira entrada de um mestre após atualizar, o preset habilita dia/noite, clima automático e efeitos visuais nas cenas existentes, preservando parâmetros geográficos/lunares e guardando os ajustes anteriores. Essa aplicação ocorre uma única vez; mundos que já receberam o preset nas prévias 1.1.1-beta.2/3 não são redefinidos. Faça backup do mundo antes da atualização. O relógio não começa a avançar sozinho.

Atualize em **Módulos adicionais** ou use o [manifesto permanente](https://raw.githubusercontent.com/piratabarba-blip/modulos_foundry/v14/tagmar-calendario/module.json). Mantenha **libWrapper ativo** para a transição de clima sem redesenhar o mapa e recarregue os clientes após atualizar. Consulte o [guia completo de configuração](https://github.com/piratabarba-blip/modulos_foundry/blob/v14/tagmar-calendario/README.md).

- Abra pelo botão do calendário nas ferramentas de Token. Como alternativa, uma macro do tipo Script pode usar:

  ```js
  game.modules.get("tagmar-calendario").api.open();
  ```

- O Mestre pode definir a data e avançar o relógio; os jogadores acompanham o calendário e podem solicitar avisos públicos.
- Consulte festividades e fases de **Agmarim, Armina e Denégria**. O módulo contempla os meses de Tagmar e o Dia de Cruine.
- O relógio é sincronizado com o tempo do mundo do Foundry. Avançá-lo pode afetar outros módulos que contam duração por esse mesmo relógio, como o Light Sources quando configurado dessa maneira.
- O painel pode ser movido, redimensionado e minimizado. Confira as mensagens agendadas e a velocidade do relógio antes de deixar o avanço automático ligado.

## Integrações opcionais

Os módulos abaixo **não são instalados como dependências obrigatórias**. Ative-os somente se quiser esses recursos. Esta lista documenta integrações específicas; não certifica todos os módulos do catálogo nem todas as combinações possíveis.

### Light Sources — luzes e consumo de tochas

Referência conferida: **Light Sources 0.8.0**, de Mestre Digital. Instale o módulo original pelo seu [manifesto](https://github.com/brunocalado/light-sources/releases/latest/download/module.json) ou consulte seu [repositório](https://github.com/brunocalado/light-sources). Esse manifesto acompanha as versões do autor; se receber uma versão posterior, confira as mudanças antes de usar o tutorial.

O sistema fornece a tradução pt-BR da interface e dos cartões de chat, sem alterar os arquivos originais do módulo. Selecione Português (Brasil) no Foundry e recarregue os clientes depois de atualizar.

**Configuração inicial pelo Mestre:**

1. Ative Light Sources no mundo e abra suas configurações.
2. Entre em **Configurar Compatibilidade do Sistema / Configure System Compatibility**.
3. Em tipos de item, habilite **Pertence**; habilite **Magia** também se quiser cadastrar luzes mágicas.
4. Em tipos de ator, habilite **Personagem** e, se desejado, **NPC**.
5. Em **Quantidade e Cargas / Quantity**, preencha o caminho da quantidade com **`system.quant`** e salve. Não use `system.quantity`, pois esse não é o campo de quantidade dos pertences do Tagmar.
6. Em **Configurar Fontes de Luz / Configure Light Sources**, arraste o item que será cadastrado, como **Tochas**.
7. Configure o padrão: raio de penumbra, luz plena, cor e animação. Os raios devem respeitar a escala e a unidade de distância da cena.
8. Na aba **Consumo**, para tochas empilhadas, selecione **Acender Consome → Uma unidade do item**. Defina a duração conforme as regras adotadas; por exemplo, `60` minutos para uma tocha de uma hora.
9. Escolha se a duração conta pelo **tempo do mundo** ou pelo **tempo real**. Salve e coloque o item no inventário do personagem com Quant maior que zero.
10. Abra os controles do token (HUD, normalmente com clique direito), escolha a fonte cadastrada e acenda-a pelo controle do módulo.

**Exemplo:** Tochas com Quant `10` passa a `9` ao acender uma nova unidade. A luz acesa é a unidade já consumida, separada do estoque: trocar seu padrão, deixá-la no chão e recolhê-la não deve gastar outra unidade. Com estoque zero, não há outra unidade para acender; a luz já acesa pode permanecer até ser apagada ou terminar sua duração.

Nas versões antigas do módulo, a opção de consumo aparecia como **Consume on Use**. Na 0.8.0 há modos de consumo diferentes. Para esse exemplo, não escolha cargas nem **Livre para todos / Free for All**, pois não representam o estoque de tochas do personagem. Configure luzes mágicas e lanternas separadamente, sem presumir que devam consumir uma cópia do item.

Se a luz não aparecer, confira o item no ator, a quantidade, os tipos habilitados, os raios, os efeitos ativos e a iluminação da cena. O módulo pode aplicar luz por efeitos; olhar apenas os valores básicos da aba Luz do token não basta para concluir que não existe uma fonte ativa. Se usar tempo do mundo, o contador depende do avanço desse relógio.

### Theatre Inserts — retratos no palco

Referência da integração: **Theatre Inserts original 3.4.2**, com libWrapper e PIXI 7. O sistema contém um adaptador para vídeo WebM no palco, mantendo imagens estáticas nas miniaturas e no editor do chat.

Instale e configure o [Theatre original](https://github.com/League-of-Foundry-Developers/fvtt-module-theatre). O vídeo escolhido para a ficha Tagmar e o retrato escolhido no Theatre são configurações independentes. Não é necessário substituir o módulo por uma cópia modificada.

Em versões não reconhecidas, o adaptador não é aplicado; isso não garante a compatibilidade do Theatre com a instalação. Consulte os [detalhes e limites da integração](docs/theatre-compat.md).

## Tesouros em Tagmar

O gerador de tesouros é um recurso do **próprio sistema**, não outro módulo obrigatório.

1. Como Mestre, abra **Configurar o Jogo → Tagmar 3ER Oficial → Tesouros em Tagmar → Abrir gerador**, ou use o botão de gema nas ferramentas de Token.
2. Confira a aba **Propriedades** e as opções da aba **Gerar tesouro**.
3. Escolha a modalidade desejada: moedas, objetos comuns, mágicos ou mistos, e ajuste os filtros de objetos e propriedades.
4. Clique em **Gerar prévia** e revise os resultados. Opções de história e maldição devem ser conferidas pelo Mestre antes de compartilhar o conteúdo.
5. Só depois clique em **Criar este tesouro no Foundry** para gravar os documentos. Gerar uma prévia não equivale a entregar um item a um personagem.

Os resultados gerados precisam de revisão e adaptação à aventura; não devem ser confundidos com as entradas de referência dos livros. O gerador também possui rolagem participativa pelo chat, preparada pelo Mestre, para que um jogador revele o tesouro.

## Atualização e solução de problemas

### Atualizar com segurança

1. Faça backup do mundo e dos arquivos associados à campanha.
2. Retorne à tela inicial do Foundry e verifique atualizações do sistema e dos módulos.
3. Confira as [notas de versão](https://github.com/piratabarba-blip/tagmar3er-oficial/releases), especialmente dependências e mudanças de identificador.
4. Teste em uma cópia da campanha antes de atualizar a mesa principal e recarregue os clientes após a atualização.

As cópias de itens e atores já importadas no mundo não devem ser tratadas como automaticamente sincronizadas com os novos compêndios. Compare as alterações antes de substituir conteúdo personalizado.

### Problemas frequentes

| Sintoma | O que conferir |
| --- | --- |
| O mundo antigo acusa sistema ausente | Ele pode usar o ID anterior. Reinstale a edição correspondente; não altere o ID do mundo às pressas. Veja o plano de transição. |
| Um botão de módulo não aparece | Confira instalação, ativação no mundo, versão e tipo de ficha. Munições e Transações acrescentam controles nas fichas de Personagem. |
| Barras não aparecem num token existente | Ative Bar Brawl, confira a opção de barras automáticas e teste criando um token novo. |
| Tocha não desconta quantidade | Configure `system.quant`, consumo de uma unidade e um pertence dentro da ficha, com estoque disponível. |
| Luz não termina no tempo esperado | Confira minutos e o modo de contagem. Tempo do mundo e tempo real são diferentes. |
| Troca não oferece destinatários | É necessário outro jogador online, não Mestre, com personagem atribuído. |
| Jogador não vê a cena sem token | Em uma cena de apresentação, desative Visão do Token se quiser visibilidade sem depender de tokens. Isso mostra a cena inteira; não use em mapas onde deseja limitar exploração. |
| Erro 404 em imagem de um mundo | O caminho aponta para arquivo ausente ou movido. Reinstalar o sistema não recupera imagens particulares da campanha. |

Ao pedir ajuda, informe a versão do Foundry, a versão do sistema, os módulos ativos, o passo a passo e a mensagem de erro. Em uma cópia de teste, desative primeiro os módulos opcionais e reative-os um a um para localizar conflitos. Não compartilhe senhas, tokens de publicação ou dados privados.

Relate problemas no [repositório oficial](https://github.com/piratabarba-blip/tagmar3er-oficial/issues).

## Autoria e histórico

Para a alteração do identificador do pacote e os cuidados com mundos existentes, consulte o [plano de transição](docs/transicao-identificador.md). A versão com novo identificador é uma instalação separada; não converte mundos automaticamente.

O sistema original para Foundry VTT foi desenvolvido por **Marcos Walker** e **Vinicius Fernandez**. Esta edição preserva essa autoria e deriva diretamente do trabalho original.

O trabalho desta atualização compreende principalmente:

- migração e compatibilidade com o Foundry VTT 14;
- criação, organização e sincronização dos compêndios atuais;
- correções de integração e manutenção técnica;
- atualização e compatibilização dos módulos auxiliares necessários;
- documentação, auditoria e preparação do pacote para distribuição.

O projeto original de Marcos Walker está disponível em: https://github.com/marcoswalker/tagmar_rpg

## Licenciamento e conteúdo

### Atribuição ao Tagmar

Este pacote utiliza e adapta materiais disponibilizados pelo [Projeto Tagmar](https://tagmarzero.com/zeropedia/), derivados da obra **Tagmar – RPG de Aventura Medieval (© 1991)**, de autoria de **Marcelo Rodrigues, Ygor Moraes Esteves da Silva, Julio Augusto Cezar Junior e Leonardo Nahoum Pache de Faria**. Os créditos das contribuições posteriores pertencem aos respectivos autores e colaboradores identificados nos livros e materiais do Projeto Tagmar.

O conteúdo derivado do Tagmar e suas adaptações neste pacote são distribuídos sob a licença **Creative Commons Atribuição-NãoComercial-CompartilhaIgual 3.0 Brasil (CC BY-NC-SA 3.0 BR)**. A reutilização deve preservar a atribuição, respeitar a condição não comercial e manter a mesma licença para adaptações desse conteúdo, conforme os termos da licença.

Nesta implementação, o material foi convertido e organizado em fichas e compêndios digitais, com adequações de formato e integração ao Foundry VTT. A autoria da obra original e dos materiais de referência não é transferida aos responsáveis por essa adaptação.

- Fonte e declaração de licenciamento do Tagmar: https://tagmarzero.com/zeropedia/LicenciamentoUsado.aspx
- Licença CC BY-NC-SA 3.0 BR: https://creativecommons.org/licenses/by-nc-sa/3.0/br/
- Texto legal da licença: https://creativecommons.org/licenses/by-nc-sa/3.0/br/legalcode

### Implementação e componentes

A implementação do sistema para Foundry VTT mantém os créditos de **Marcos Walker e Vinicius Fernandez**. A licença do código-fonte é tratada separadamente em [LICENSE.md](LICENSE.md); ela não substitui a licença do conteúdo Tagmar nem as licenças de terceiros.

Foundry Virtual Tabletop: https://foundryvtt.com/

Recursos pertencentes ao Foundry são apenas referenciados pelos caminhos fornecidos pela própria plataforma e não são redistribuídos neste repositório. Imagens e componentes de terceiros somente poderão permanecer quando sua licença e atribuição forem verificadas.

## Apoio ao projeto

Este é um projeto comunitário e gratuito. Para apoiar voluntariamente a manutenção, os testes e a evolução da integração com o Foundry VTT: https://apoia.se/vfl

O apoio não representa venda nem licenciamento comercial do conteúdo do Tagmar.

## Atualização assistida por inteligência artificial

A atualização, a organização técnica, a documentação e parte das auditorias foram realizadas com auxílio de ferramentas da OpenAI, incluindo ChatGPT e Codex. As decisões, os testes e a validação final permanecem sob responsabilidade dos mantenedores humanos.

## Combate em Grande Escala (extraoficial)

Ficha de **Tropa** com EF, absorção, comando, moral, aparatos e fortificações. Baseada no suplemento de **Fábio Carvalho Magalhães (19/02/2024)**. Inclui um compêndio separado com um modelo e a tropa do exemplo do livro. [Como usar e convenções da adaptação](docs/combate-em-grande-escala.md). Material derivado sob [CC BY-NC-SA 3.0 Brasil](https://creativecommons.org/licenses/by-nc-sa/3.0/br/). Disponível na distribuição atual.

O compêndio **Combate em Grande Escala — Livro e Guia (Extraoficial)** inclui instruções da ficha e o PDF original completo. Acesse também pelo botão **Livro / guia** da Tropa. Veículos têm instruções na Biografia e ajudas (?) nos campos, sem substituir as anotações do usuário.

### Batalha guiada e recuperação

Abra **Batalha em massa** na aba Combate ou no monitor, com tokens de Tropa e seus exércitos definidos. O painel conduz preparativos, ataques extras e principais, apoio e resolução. Os danos ficam registrados até o encerramento da rodada; botões do chat continuam disponíveis sem duplicar registros.

Após a resolução, o painel mostra as perdas e a recuperação prevista. A ABS dos equipamentos se restaura nos preparativos seguintes conforme a EF atual. Resgatar feridos exige a confirmação do mesmo hexágono, uma rolagem na coluna do estágio e uma rodada de ocupação. Aparatos e muralhas exigem reparos; armadilhas destruídas não se restauram. Terreno, moral, recursos e casos especiais continuam sob avaliação do mestre.

EF e ABS ficam abaixo do nome em todas as abas. A calculadora preserva seu estado aberto ao editar. Consulte o [guia do combate em grande escala](docs/combate-em-grande-escala.md) e o compêndio Livro e Guia.
