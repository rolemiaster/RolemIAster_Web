# 📢 Mensagem do desenvolvedor (Acesso Antecipado)

Boas-vindas ao RolemIAster!

Antes de você mergulhar na sua próxima grande aventura, quero tomar um minuto do seu tempo para contar algumas coisas. Prometo ser breve… embora, sendo desenvolvedor de um jogo de RPG, você já saiba que missões secundárias tendem a se complicar. 🎲

RolemIAster continua em **Acesso Antecipado (Early Access)**.

Por trás deste projeto, continuo sendo apenas eu, acompanhado do meu teclado, de quantidades preocupantes de café e de uma inteligência artificial que, às vezes, parece ter seus próprios planos para dominar o mundo.

O jogo evoluiu enormemente desde suas primeiras versões. Muitas de suas mecânicas foram revisadas, outras reconstruídas desde a base e algumas foram diretamente enviadas para o cemitério das más ideias.

Ainda há trabalho a fazer, mas cada atualização nos aproxima mais do jogo que sempre quis criar e que muitos de vocês me ajudaram a definir.

---

# 🚀 BOAS-VINDAS AO QWEN 3.8! NOVO CÉREBRO, NOVO MOTOR E MUITAS PORCAS APERTADAS

## 🧠 Um mestre de RPG mais inteligente

Atualizei a geração de inteligência artificial local para o **Qwen 3.8**, dando um novo salto em relação à geração anterior, Qwen 3.5.

Mas trocar o modelo e esperar que tudo funcione melhor seria fácil demais. E, infelizmente para as minhas horas de sono, não é assim que funciona.

Também revisei a forma como o jogo se comunica com a inteligência artificial, como transmite as regras para ela, como interpreta as respostas e como verifica se o que ela está contando faz sentido dentro da partida.

O objetivo é que nosso mestre de RPG seja mais competente em questões como:

- 📖 Manter a coerência narrativa e lembrar de acontecimentos anteriores.
- 🌍 Respeitar o cenário, as particularidades e as regras de cada mundo.
- 🎭 Interpretar personagens e desenvolver situações mais naturais.
- ⚔️ Aplicar corretamente as mecânicas de combate, habilidades e feitiços.
- 🎒 Gerenciar inventários, equipamentos, itens e economia.
- 🎲 Respeitar suas decisões sem tomar o controle do seu personagem.

Em resumo, que ele se dedique a conduzir a aventura, em vez de reinventar o regulamento sempre que der vontade.

## ⚙️ Renovação do motor de inteligência artificial

Também atualizei o coração tecnológico que permite executar a inteligência artificial diretamente no computador de vocês.

Esta atualização traz melhorias no motor de inferência, no gerenciamento de memória, no processamento do contexto e na geração de respostas.

Entre as principais novidades:

- **Atualização do núcleo do llama.cpp** e de seus componentes de execução local.
- **Melhor aproveitamento da memória gráfica (VRAM)** disponível.
- **Otimização do processamento das instruções** recebidas pela inteligência artificial.
- **Melhorias no gerenciamento da janela de contexto**, ou seja, da quantidade de informações que a IA consegue processar simultaneamente.
- **Geração especulativa (MTP)** em configurações compatíveis, uma tecnologia que permite antecipar e verificar vários trechos de uma resposta para acelerar sua geração.
- **Melhorias nas proteções contra respostas incompletas**, evitando também que o motor descarte desnecessariamente respostas que conseguiria gerar.

Um dos meus principais objetivos continua sendo reduzir os tempos de espera, especialmente para quem tem placas de vídeo com menos memória.

Porque, sejamos sinceros: uma coisa é seu personagem ter que esperar três dias para o ferreiro terminar sua espada; outra, bem diferente, é você também ter que esperar. 🔨

## 📚 Menos burocracia para o mestre, mais aventura para você

Um dos maiores desafios do RolemIAster é fazer com que uma inteligência artificial relativamente pequena consiga gerenciar a complexidade de um jogo de RPG completo.

Não basta pedir para ela escrever uma história bonita. Ela precisa entender o mundo, os personagens, as relações entre eles, as regras, o inventário, as consequências das suas ações e muito mais.

Por isso, dediquei uma quantidade considerável de trabalho a revisar as instruções internas do jogo, eliminar contradições e melhorar a distribuição de responsabilidades entre a inteligência artificial e o próprio motor.

**A filosofia é simples: deixar a IA cuidar da criatividade e o motor cuidar daquilo que pode calcular e verificar com mais precisão.**

Quanto menos oportunidades dermos à IA de errar em questões mecânicas, mais capacidade ela terá para se dedicar ao que realmente nos interessa: construir uma boa aventura.

---

# 🖥️ Qual modelo de inteligência artificial devo usar?

RolemIAster oferece diferentes tamanhos de modelo local para se adaptar às capacidades do seu equipamento.

- **🟢 Qwen 3.8 — 2B:** A alternativa mais leve. Prioriza o baixo consumo de recursos e a velocidade, em troca de menor capacidade de raciocínio e compreensão.
- **🟡 Qwen 3.8 — 4B:** Uma opção intermediária para quem busca equilíbrio entre desempenho e qualidade.
- **🔵 Qwen 3.8 — 9B:** A opção recomendada, se o seu hardware permitir. Oferece maior capacidade para interpretar situações complexas, seguir instruções e desenvolver a narrativa.

**O modelo maior nem sempre é a melhor escolha para o seu equipamento.**

Se você selecionar um modelo que exceda a capacidade da sua placa de vídeo, parte do trabalho terá que ser realizada usando outros recursos do sistema, o que pode aumentar consideravelmente o tempo de resposta.

Um modelo menor funcionando sem dificuldades pode proporcionar uma experiência muito mais agradável do que um modelo grande funcionando a passos de tartaruga.

## ⚠️ Informações importantes sobre o hardware

### 🏠 Modo local — Sem custos por consulta e com mais privacidade

A inteligência artificial é executada no seu próprio computador.

O desempenho dependerá principalmente da sua placa de vídeo, da memória VRAM disponível, do modelo selecionado e da quantidade de contexto que precisa ser processada.

Os requisitos indicados na página do jogo na Steam continuam sendo a referência recomendada. No entanto, as melhorias introduzidas no motor e a disponibilidade de modelos menores buscam ampliar as possibilidades de aproveitar o jogo em equipamentos mais modestos.

RolemIAster oferece diferentes tecnologias de aceleração:

- **NVIDIA:** aceleração por meio de CUDA.
- **AMD e Intel:** aceleração por meio de Vulkan em configurações compatíveis.

Nem todas as tecnologias de otimização estão disponíveis em todas as placas de vídeo, nem oferecem os mesmos resultados.

Lembre-se também de que outros programas abertos podem estar consumindo memória gráfica necessária para o jogo funcionar corretamente.

### ☁️ Modo Cloud — Inteligência artificial externa

Se preferir usar serviços externos de inteligência artificial, como Google Gemini, OpenAI, DeepSeek, Groq ou OpenRouter, você pode configurá-los diretamente no painel de configuração de IA do jogo.

**Todas as opções de configuração de inteligência artificial estão agora desbloqueadas para todos os jogadores!** Não é mais necessário usar comandos especiais nem parâmetros de inicialização.

Nesse modo, o processamento da inteligência artificial é feito nos servidores do provedor, reduzindo consideravelmente as exigências de hardware local.

Você precisará de uma conexão com a Internet e deverá configurar as credenciais correspondentes. Alguns provedores podem aplicar custos ou limites de uso de acordo com o serviço contratado.

---

# 🤖 Uma pequena dose de realidade

Por mais que nosso mestre de RPG tenha melhorado, ele continua sendo uma inteligência artificial.

E, no caso da execução local, estamos falando de modelos relativamente pequenos, que precisam funcionar em um computador doméstico — não em um centro de dados com placas de vídeo suficientes para aquecer uma cidade inteira.

Se até os gigantes do Vale do Silício, com suas enormes infraestruturas, ainda têm dificuldade para distinguir a realidade de uma alucinação especialmente convincente, imagine o desafio de fazer um modelo doméstico conduzir uma campanha de RPG completa.

Ele pode errar, interpretar mal uma situação, esquecer algum detalhe ou tomar decisões narrativas questionáveis.

Meu trabalho consiste tanto em melhorar o desempenho quanto em construir um sistema que reduza esses erros, detecte-os quando possível e evite que estraguem a sua aventura.

**O objetivo não é que a inteligência artificial escreva para vocês uma história predeterminada, mas que seja capaz de construir uma história com vocês.**

Essa liberdade é justamente o que torna RolemIAster especial e, ao mesmo tempo, o que faz dele um projeto tão diabolicamente complicado de desenvolver.

---

# ❤️ Alinhamento de expectativas e garantia de satisfação

Se você chegou até aqui esperando uma superprodução AAA totalmente concluída e livre de erros, ainda não chegamos a esse ponto.

RolemIAster é um projeto independente, experimental e em constante evolução. Algumas de suas tecnologias avançam tão rapidamente que aquilo que ontem era uma solução revolucionária hoje pode se tornar uma relíquia arqueológica.

Se você considerar que o jogo ainda está verde demais para você ou que seu equipamento não oferece a experiência que esperava, entenderei perfeitamente se solicitar um reembolso de acordo com as condições da Steam.

Será um prazer receber você de volta quando o jogo estiver mais maduro e, claro, quando então você pagar os 40 ou 60 dólares que ele poderá custar quando estiver concluído. 😉

O preço atual é a minha forma de agradecer a quem decidiu confiar neste projeto desde as primeiras etapas.

A todos que continuam por aqui, enviando relatórios de erros, compartilhando suas aventuras, sugerindo melhorias e aguentando as ocasionais crises existenciais do nosso mestre virtual:

**OBRIGADO.**

Muitas das melhorias que vocês aproveitam hoje existem justamente porque alguém se deu ao trabalho de me explicar o que não estava funcionando ou como poderia funcionar melhor.

**RolemIAster está sendo desenvolvido sob medida para vocês, não de costas para vocês.**

E agora, chega de falar de placas de vídeo, modelos de linguagem e outras bruxarias tecnológicas.

Há mundos para explorar, masmorras para saquear e decisões terríveis para tomar, com consequências absolutamente imprevisíveis.

*Que os dados estejam a seu favor e que seu mestre não decida improvisar um dragão no meio da taverna!* 🐉🎲

<!-- source_hash: 81929ee5 -->