****************************************************************************************************
15/12/2026 06:25 - RolemIAster: do Qwen 3.5 ao Qwen 3.8 da comunidade - Beta_v064
****************************************************************************************************
- What's New (PT):
  Desde a última atualização, **reformulei completamente o motor do RolemIAster** e fiz **centenas de pequenas mudanças**. Uma coisa é uma cena soar bem; outra é o jogo fazer o que acabou de narrar. Foi aí que mais mexi.
  
  Para encontrar os problemas, **coloquei vários modelos de IA de última geração para jogar**. Eles tomaram decisões, se meteram em encrencas e me deram trabalho de sobra. Ver em que ponto uma partida desandava me permitiu chegar à raiz de problemas que não se resolviam trocando algumas frases.
  
  - 🎲 **Do Qwen 3.5 ao Qwen 3.8 da comunidade.** Atualizei o modelo que conduz as partidas localmente. Os tamanhos 2B, 4B e 9B foram mantidos.
  - **Uma aventura que não começa não fica pela metade.** O jogo continua respondendo enquanto prepara a primeira cena. Se não conseguir iniciá-la, não deixa uma partida criada pela metade.
  - **Se o carregamento falhar, você continua de onde estava.** Se tentar abrir outra partida e algo der errado, a que estava aberta continua lá.
  - **Você pode cancelar a espera pela IA** sem fechar o jogo.
  - **A ficha mantém a distribuição de habilidades.** Também corrigi casos em que um implante reserva acabava sendo contabilizado como se estivesse equipado.
  - **Se o negócio não for fechado, você não paga.** Compras, reparos e implantes não devem mais deixar você sem dinheiro e sem o que foi combinado quando a transação falha.
  - **A narração não move sua ficha por mágica.** Se o mestre mandar seu personagem para um lugar que não existe, o jogo rejeita esse movimento.

****************************************************************************************************
10/05/2026 02:24 - Testes de jogo amplos: ações conectadas a mecânicas reais - Beta_v063
****************************************************************************************************
- What's New (PT):
  - **🧩 Ações com consequências mais reais**
    - Corrigi casos em que a aventura contava que você havia usado uma habilidade, um objeto, um implante ou um recurso, mas depois o cartão nem sempre refletia bem o que ocorreu.
    - A partir de agora, deve ficar mais claro quando uma ação consome resistência, munição ou itens de consumo, quando afeta um inimigo e quando o personagem ganha progresso pelo que acabou de fazer.
  - **🛒 Comércio e serviços mais confiáveis**
    - Comprar, instalar implantes, usar itens de consumo e lidar com vendedores deve parecer mais consistente.
    - Se a cena diz que há um serviço disponível, o jogo deve responder melhor com opções úteis e menos momentos de "tá, e agora onde eu clico?".
  - **🌍 Fantasia e cyberpunk com identidade mais clara**
    - Reduzi misturas raras entre ambientações. Os mundos medievais devem soar mais como mundos medievais, e os mundos cyberpunk devem se apoiar mais em tecnologia, implantes, serviços urbanos e equipamentos típicos de seu estilo.
    - Isso afeta principalmente lojas, cenas, recursos e detalhes do ambiente.
  - **🎲 Início de partida mais agradável**
    - A tela entre criar o personagem e começar a história não deve mais mostrar blocos enormes de informações internas.
    - Agora ela tem a aparência de uma tela de carregamento de RPG, muda conforme a ambientação e pode mostrar dicas breves do manual enquanto prepara a primeira cena.
    - Também pode preparar uma imagem relacionada ao contexto sem fazer você esperar mais: se chegar a tempo, aparece; se não, a partida começa igualmente.
  - **🛡️ Derrota e inconsciência melhor resolvidas**
    - Corrigi o que ocorre ao chegar a 0 PV conforme a dificuldade.
    - Em fácil e normal, o personagem cai inconsciente e a história continua com um salto temporal contextual. Em difícil, se falhar na resistência, a partida mostra uma morte contextual e uma tela clara para aceitar e voltar à seleção.
    - Isso evita que a aventura continue como se nada tivesse acontecido quando o personagem já estava no chão. Que uma derrota doer é bom; que o jogo a ignore, não tanto.
  - **🧠 Partidas com mais memória**
    - Ao carregar uma partida ou avançar vários turnos, o jogo deve continuar melhor do que o último que você viu na tela.
    - Também deve lembrar melhor a intenção real de suas decisões, reduzindo respostas que parecem voltar atrás ou interpretar uma opção de forma muito genérica.
  - **✂️ Narrativa mais confortável de ler**
    - Ajustei as respostas de exploração para que não se transformem novamente em paredes enormes de texto.
    - A narrativa pode continuar sendo rica, mas deve "respirar" melhor entre parágrafos e ser mais agradável de ler durante partidas longas.
  - **🧼 Menos restos raros na tela**
    - Limpei casos em que podiam aparecer etiquetas, formatos estranhos, opções duplicadas ou textos que não deveriam chegar ao jogador.
    - Em geral, a interface deve mostrar mais aventura e menos costuras.
  - **🔧 Mais estabilidade em sessões longas**
    - Revisei sessões prolongadas jogando com criação de personagem, comércio, implantes, combate, itens de consumo, munição, carregamento de partida e continuidade.
    - O objetivo deste bloco é claro: menos interrupções, menos incoerências e mais sensação de que o que você faz na história tem peso dentro da partida.

****************************************************************************************************
27/04/2026 18:22 - Mundos compartilhados, onboarding e combate mais coerentes - Beta_v062
****************************************************************************************************
- What's New (PT):
  - **🌍 Mundos compartilhados bem mais sensatos**
    - Melhorei a continuidade quando vários personagens compartilham o mesmo mundo. Agora o jogo reaproveita melhor locais já válidos e deixa menos margem para inventar "a mesma zona, mas com outro nome e outro chapéu".
    - Também corrigi a informação de localização no seletor e na ficha, para que cada personagem mostre sua localização real e não uma emprestada do vizinho.
  - **👥 NPCs mais coerentes e menos propensos ao desdobramento**
    - Reforcei a lógica para que um NPC já existente reapareça como ele mesmo quando deve, em vez de se reinventar com outro nome, outra cara ou uma nova carta surgida da névoa.
    - Além disso, uma inimizade provocada por um personagem não deveria mais contaminar todos os outros por arte de magia. Se Kaelen fica bravo com você, a ideia é que ele fique bravo com você... não com a espécie humana inteira.
  - **🎬 Entradas de partida e exploração com menos teatro bizarro**
    - Corrigi vários casos em que a narrativa insinuava que alguém estava à sua frente, mas o sistema não o sustentava por baixo. Agora há menos vendedores fantasmas, menos interlocutores evaporados e menos cenas que parecem uma obra experimental sem orçamento.
    - Também reduzi casos em que a IA colocava presentes, estoque ou itens narrativos onde não devia, especialmente nas chegadas e primeiras cenas.
  - **⚔️ Combate e decisões com menos tropeços**
    - Reforcei a continuidade entre exploração e combate para que a entrada na briga dependa melhor de NPCs realmente presentes e não de fumaça narrativa.
    - Também corrigi vários impasses onde a cena continuava ativa, mas a interface caía em decisões ruins ou genéricas. Menos "Continuar" sem motivo, mais opções com intenção real.
  - **🧬 Criação de personagem e ambientações mais confiáveis**
    - A criação aleatória de personagem volta a ser mais estável e respeita melhor o formato biográfico que o jogo espera.
    - Ajustei várias inconsistências de ambientação e recursos para que cyberpunk, fantasia e seus derivados não se misturem como se uma taverna medieval e um centro cirúrgico clandestino tivessem decidido alugar o mesmo local.

****************************************************************************************************
23/04/2026 03:01 - Correções de jogabilidade - Beta_v061
****************************************************************************************************
- What's New (PT):
  - **📖 Exploração com melhor ritmo**
    - Evitei que os turnos de exploração arrastassem regras de outros momentos do jogo. Isso reduz respostas infladas, repetições estranhas e cenas que antes pareciam insistir em dar mais uma volta quando já estava tudo dito.
    - Também afinei o tom para que a narração continue a ter corpo, mas sem se pôr a escrever um romance em cada interação.
  - **🎯 Botões mais coerentes com o que está a acontecer**
    - Corrigi vários casos em que a IA deixava a interface presa a botões genéricos.
    - Agora o jogo recupera melhor essas rotas e converte-as em decisões reais, por isso deve haver menos momentos de “tudo muito bonito, mas onde é que carrego”.
  - **🦾 Cyberpunk volta a soar e a funcionar como cyberpunk**
    - Corrigi a mistura de ambientação que podia introduzir elementos medievais ao criar personagens em mundos cyberpunk.
    - Também arranjei a Humanidade para que volte a ser calculada e mostrada como deve ser, mesmo em mundos com nome próprio. Se uma personagem tiver implantes, o jogo já não deve tratá-la como se o seu maior problema fosse ficar sem mana.
  - **💰 Comércio mais fiável**
    - Fiz com que um mercador narrado como tal volte a ser reconhecido corretamente como vendedor pelo sistema, evitando bloqueios absurdos ao abrir um comércio.
    - Além disso, ao vender objetos ao comerciante genérico, o preço volta a ser o correto e não uma daquelas ofertas que convidam a guardar a espada e a ir embora em silêncio.
  - **🎬 Arranques de partida mais consistentes**
    - Reforcei a coerência das cenas iniciais quando o jogo apresenta alguém fisicamente à frente da personagem, para reduzir casos em que a narração insinuava uma presença clara, mas o sistema não a sustentava bem por baixo.

