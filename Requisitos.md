## Requisitos de usuários

### Must Have:
> - US001 - Como um cliente que está planejando uma viagem gostaria de realizar o pagamento do pacote de viagem de forma rápida e segura.
> - US002 - Eu como Contribuinte quero poder editar meus pacotes de viagens para poder atualizar os usuários do estado que se encontra o pacote.
> - US003 - Eu como Usuário quero um chat para poder retirar minhas dúvidas a qualquer minuto.

### Should Have:
> - US004 - Como uma gerente de projetos, desejo poder aplicar filtros avançados à minha pesquisa de pacotes de viagens para refinar os resultados. 
> - US005 - Eu como usuário do TripTrouve gostaria que o aplicativo oferecesse mais opções de filtros para colocar meus gostos e assim ter viagens mais econômicas do meu jeito.
> - US006 - Eu como usuário do TripTrouve gostaria que o aplicativo tivesse uma função de comparação dos preços para pousadas, companhias aéreas, pontos turísticos.
> - US007 - Eu como Cliente quero promoções nos pacotes de viagens para pagar menos viajando.
> - US008 - Eu como Usuário quero poder ver relatos de outros clientes para poder me dar segurança na compra.

### Could Have:
> - US009 - Como empreendedor, gostaria de receber avaliações sobre os pacotes de viagens com base em minhas preferências.
> - US010 - Eu como usuário do TripTrouve gostaria de ver mais opções de atividades e atrações turísticas para serem reservadas através do aplicativo para ter minha viajem planejada com mais detalhes.
> - US011 - Eu como usuário do TripTrouve gostaria de uma opção de organizar uma viajem com dois orçamentos diferentes simultâneos para saber quais pontos eu deixaria de visitar com um orçamento mais baixo.

### Would Have:
> - US012 Como um desenvolvedor, desejo poder utilizar um assistente virtual ao meu dispor de maneira interativa, para me ajudar a quando eu precisar.

## Requisitos de sistema

### Requisitos Funcionais

| RQF - 1 | Realizar Pagamento Rápido e Seguro |
|-|-| 
| Função: | Realizar o pagamento do pacote de viagem de forma rápida e segura. | 
| Descrição: | Esta função permite que o cliente conclua o pagamento do pacote de viagem de forma rápida e segura. | 
| Entradas: | Dados de pagamento (número do cartão, data de validade, código de segurança, nome do titular), valor do pacote de viagem. |
| Origem: | Cliente. |
| Saídas: | Confirmação de pagamento, recibo de pagamento. |
| Destino: | Sistema de pagamento. |
| Ação: | O sistema processa o pagamento utilizando as informações fornecidas pelo cliente. |
| Pré-condição: | Cliente autenticado e com um pacote de viagem selecionado. |
| Pós-condição: | O pagamento é processado com sucesso e o cliente recebe confirmação. |
| Efeitos colaterais: | Nenhum. |

| RQF - 2 | Aplicar Filtros Avançados na Pesquisa de Pacotes de Viagens |
|-|-|
| Função: | Aplicar filtros avançados na pesquisa de pacotes de viagens para refinar os resultados. |
| Descrição: | Esta função permite que a gerente de projetos aplique filtros avançados durante a pesquisa de pacotes de viagens, melhorando a precisão dos resultados. |
| Entradas: | Critérios de filtro avançados (por exemplo: destino, data de partida, duração, faixa de preço, tipo de atividade). |
| Origem: | Gerente de projetos. |
| Saídas: | Lista de pacotes de viagens filtrada de acordo com os critérios selecionados. |
| Destino: | Sistema de pesquisa de pacotes de viagens. |
| Ação: | O sistema aplica os filtros selecionados à base de dados de pacotes de viagens. |
| Pré-condição: | Gerente de projetos autenticada e na página de pesquisa de pacotes de viagens. |
| Pós-condição: | Os resultados da pesquisa são refinados de acordo com os critérios de filtro selecionados. |
| Efeitos colaterais: | Nenhum. |

| RQF - 3 | Adicionar Opções de Filtros Personalizados |
|-|-|
| Função: | Adicionar opções de filtros personalizados para permitir que os usuários ajustem suas preferências e encontrem viagens mais econômicas de acordo com seus gostos. |
| Descrição: | Esta função permite que o aplicativo ofereça mais opções de filtros personalizados, permitindo que os usuários ajustem suas preferências e encontrem viagens mais econômicas de acordo com seus gostos individuais. |
| Entradas: | Opções de filtros personalizados (por exemplo: tipo de alojamento, preferências alimentares, atividades desejadas, transporte preferido). |
| Origem: | Usuário do TripTrouve. |
| Saídas: | Lista de opções de viagem filtrada de acordo com os filtros personalizados selecionados pelo usuário. |
| Destino: | Sistema de pesquisa de viagens do TripTrouve. |
| Ação: | O sistema permite que o usuário selecione e aplique filtros personalizados durante a pesquisa de viagens. |
| Pré-condição: | Usuário autenticado no TripTrouve e na página de pesquisa de viagens. |
| Pós-condição: | As opções de viagem são filtradas de acordo com as preferências personalizadas do usuário, proporcionando uma experiência mais adequada. |
| Efeitos colaterais: | Nenhum. |

| RQF - 4 | Função de Comparação de Preços para Pousadas, Companhias Aéreas e Pontos Turísticos |
|-|-|
| Função: | Implementar uma função de comparação de preços para pousadas, companhias aéreas e pontos turísticos no aplicativo TripTrouve. |
| Descrição: | Esta função permite que os usuários do aplicativo comparem os preços de diferentes opções de hospedagem, passagens aéreas e pontos turísticos, facilitando a escolha das opções mais econômicas. |
| Entradas: | Parâmetros de busca (por exemplo: localização, datas de viagem, tipo de quarto, classe de voo). |
| Origem: | Usuário do TripTrouve. |
| Saídas: | Tabela comparativa de preços de pousadas, companhias aéreas e pontos turísticos com base nos parâmetros de busca fornecidos. |
| Destino: | Página de resultados de pesquisa do TripTrouve. |
| Ação: | O sistema recolhe e compara os preços de diferentes opções de pousadas, companhias aéreas e pontos turísticos com base nos parâmetros de busca fornecidos pelo usuário. |
| Pré-condição: | Usuário autenticado no TripTrouve e na página de busca de opções de hospedagem, passagens aéreas ou pontos turísticos. |
| Pós-condição: | O usuário recebe uma tabela comparativa de preços para tomar uma decisão informada sobre suas escolhas de viagem. |
| Efeitos colaterais: | Nenhum. |

| RQF - 5 | Receber Avaliações Personalizadas sobre Pacotes de Viagens |
|-|-|
| Função: | Oferecer avaliações personalizadas sobre pacotes de viagens com base nas preferências do empreendedor. |
| Descrição: | Esta função permite que o empreendedor receba avaliações específicas e personalizadas sobre os pacotes de viagens com base em suas preferências e requisitos. |
| Entradas: | Preferências do empreendedor (por exemplo: destino desejado, tipo de atividades, faixa de preço). |
| Origem: | Empreendedor. |
| Saídas: | Avaliações personalizadas de pacotes de viagens com base nas preferências do empreendedor. |
| Destino: | Página de perfil do empreendedor ou área de notificações do aplicativo. |
| Ação: | O sistema utiliza as preferências do empreendedor para fornecer avaliações personalizadas de pacotes de viagens relevantes. |
| Pré-condição: | Empreendedor autenticado e com suas preferências de viagem definidas no sistema. |
| Pós-condição: | O empreendedor recebe avaliações personalizadas que atendem às suas preferências e requisitos específicos. |
| Efeitos colaterais: | Nenhum. |

| RQF - 6 | Ampliar Opções de Atividades e Atrações Turísticas para Reserva |
|-|-|
| Função: | Ampliar as opções de atividades e atrações turísticas disponíveis para reserva através do aplicativo TripTrouve. |
| Descrição: | Esta função permite que os usuários do TripTrouve tenham acesso a uma variedade maior de atividades e atrações turísticas para planejar suas viagens com mais detalhes e personalização. |
| Entradas: | Navegação no aplicativo, seleção de destino ou categoria de atividade. |
| Origem: | Usuário do TripTrouve. |
| Saídas: | Lista expandida de atividades e atrações turísticas disponíveis para reserva. |
| Destino: | Página de reserva de atividades e atrações do aplicativo TripTrouve. |
| Ação: | O sistema expande sua base de dados para incluir mais opções de atividades e atrações turísticas para reserva. |
| Pré-condição: | Usuário autenticado no TripTrouve e navegando na seção de reservas de atividades e atrações. |
| Pós-condição: | Os usuários têm acesso a uma variedade mais ampla de opções para planejar suas viagens com mais detalhes e personalização. |
| Efeitos colaterais: | Nenhum. |

| RQF - 7 | Opção de Organizar Viagem com Dois Orçamentos Simultâneos |
|-|-|
| Função: | Oferecer uma opção para organizar uma viagem com dois orçamentos diferentes simultâneos no aplicativo TripTrouve. |
| Descrição: | Esta função permite que os usuários organizem uma viagem considerando dois orçamentos diferentes simultaneamente, para que possam visualizar quais pontos turísticos ou atividades seriam excluídos com um orçamento mais baixo. |
| Entradas: | Valores dos dois orçamentos, lista de pontos turísticos ou atividades desejadas. |
| Origem: | Usuário do TripTrouve. |
| Saídas: | Lista de pontos turísticos ou atividades destacadas conforme a adequação aos dois orçamentos. |
| Destino: | Página de planejamento de viagem do aplicativo TripTrouve. |
| Ação: | O sistema permite que o usuário insira e compare dois orçamentos diferentes, e destaca as opções de pontos turísticos ou atividades que se encaixam em ambos os orçamentos ou em apenas um deles. |
| Pré-condição: | Usuário autenticado no TripTrouve e na página de planejamento de viagem. |
| Pós-condição: | O usuário pode visualizar claramente quais pontos turísticos ou atividades seriam viáveis com cada orçamento, auxiliando na tomada de decisão durante o planejamento da viagem. |
| Efeitos colaterais: | Nenhum. |

| RQF - 8 | Implementar Assistente Virtual Interativo para Desenvolvedores |
|-|-|
| Função: | Implementar um assistente virtual interativo disponível para os desenvolvedores, capaz de oferecer ajuda quando necessário. |
| Descrição: | Esta função permite que os desenvolvedores utilizem um assistente virtual interativo para obter ajuda e orientação em diversas áreas relacionadas ao desenvolvimento de software. |
| Entradas: | Consultas e comandos dos desenvolvedores. |
| Origem: | Desenvolvedor. |
| Saídas: | Respostas do assistente virtual, incluindo informações, sugestões, instruções e feedback. |
| Destino: | Interface de usuário do assistente virtual. |
| Ação: | O sistema processa as consultas e comandos dos desenvolvedores, utiliza inteligência artificial para compreender e responder de forma interativa, fornecendo assistência em tempo real. |
| Pré-condição: | Desenvolvedor autenticado e com acesso ao assistente virtual. |
| Pós-condição: | O desenvolvedor recebe as informações ou orientações necessárias para resolver problemas ou avançar em seu trabalho. |
| Efeitos colaterais: | Nenhum. |

| RQF - 9 | Editar Pacotes de Viagens |
|-|-|
| Função: | Permitir que os contribuintes editem os pacotes de viagens para atualizar os usuários sobre o estado atual do pacote. |
| Descrição: | Esta função possibilita que os contribuintes realizem alterações nos pacotes de viagens já criados, oferecendo a capacidade de atualizar os usuários sobre qualquer mudança ou informação relevante. |
| Entradas: | Dados a serem atualizados no pacote de viagem (por exemplo: datas, destinos, descrições, preços, disponibilidade). |
| Origem: | Contribuinte. |
| Saídas: | Pacote de viagem atualizado com as modificações realizadas. |
| Destino: | Sistema de gestão de pacotes de viagens. |
| Ação: | O sistema permite que o contribuinte acesse e edite as informações do pacote de viagem, salvando as alterações conforme necessário. |
| Pré-condição: | Contribuinte autenticado e com permissão para editar pacotes de viagens. |
| Pós-condição: | As informações do pacote de viagem são atualizadas de acordo com as edições feitas pelo contribuinte, proporcionando aos usuários informações atualizadas sobre o estado do pacote. |
| Efeitos colaterais: | Nenhum. |

| RQF - 10 | Promoções nos Pacotes de Viagens |
|-|-|
| Função: | Oferecer promoções nos pacotes de viagens para que os clientes possam pagar menos ao viajar. |
| Descrição: | Esta função permite que os clientes tenham acesso a promoções e descontos especiais nos pacotes de viagens, incentivando a economia durante o processo de reserva. |
| Entradas: | Seleção de pacotes de viagens durante o processo de reserva. |
| Origem: | Cliente. |
| Saídas: | Desconto aplicado ao preço total do pacote de viagem. |
| Destino: | Página de confirmação de reserva e pagamento. |
| Ação: | O sistema verifica a elegibilidade do cliente para promoções disponíveis e aplica automaticamente os descontos aos pacotes de viagens selecionados durante o processo de reserva. |
| Pré-condição: | Cliente autenticado e navegando na seção de reservas de pacotes de viagens. |
| Pós-condição: | O cliente visualiza o desconto aplicado ao preço total do pacote de viagem, refletindo uma economia no custo final da viagem. |
| Efeitos colaterais: | Nenhum. |

| RQF - 11 | Chat de Suporte ao Cliente |
|-|-|
| Função: | Implementar um chat para permitir que os usuários tirem suas dúvidas a qualquer momento. |
| Descrição: | Esta função oferece aos usuários a capacidade de se comunicar com o suporte ao cliente por meio de um chat em tempo real, fornecendo assistência e esclarecendo dúvidas instantaneamente. |
| Entradas: | Mensagens e consultas dos usuários. |
| Origem: | Usuário. |
| Saídas: | Respostas do suporte ao cliente, informações, esclarecimentos de dúvidas. |
| Destino: | Interface de chat dentro do aplicativo ou site. |
| Ação: | O sistema possibilita que os usuários iniciem conversas com o suporte ao cliente por meio do chat, onde podem enviar suas perguntas e receber respostas em tempo real. |
| Pré-condição: | Usuário autenticado e com acesso ao chat de suporte ao cliente. |
| Pós-condição: | O usuário recebe assistência para suas dúvidas ou questões, garantindo uma experiência de usuário satisfatória. |
| Efeitos colaterais: | Nenhum. |

| RQF - 12 | Visualização de Relatos de Clientes |
|-|-|
| Função: | Permitir que os usuários vejam relatos de outros clientes para aumentar a segurança na compra. |
| Descrição: | Esta função oferece aos usuários a possibilidade de visualizar relatos e avaliações deixadas por outros clientes sobre os pacotes de viagens, proporcionando maior segurança e confiança durante o processo de compra. |
| Entradas: | Navegação na seção de relatos de clientes. |
| Origem: | Usuário. |
| Saídas: | Relatos e avaliações de outros clientes sobre os pacotes de viagens. |
| Destino: | Página de relatos de clientes dentro do aplicativo ou site. |
| Ação: | O sistema disponibiliza uma seção onde os usuários podem visualizar relatos e avaliações de outros clientes sobre os pacotes de viagens, permitindo uma avaliação mais completa e informada antes da compra. |
| Pré-condição: | Usuário autenticado e navegando na seção de pacotes de viagens. |
| Pós-condição: | O usuário tem acesso a relatos de outros clientes, o que contribui para uma decisão mais segura e informada ao escolher um pacote de viagem. |
| Efeitos colaterais: | Nenhum. |

## Requisitos não-funcionais:
> - RQNF-01 - Desempenho otimizado, garantindo tempos de carregamento rápidos e resposta ágil mesmo em períodos de alta demanda, como durante promoções ou períodos de férias. [Velocidade]
> - RQNF-02 - Segurança robusta, incluindo criptografia de dados sensíveis dos usuários, conformidade com padrões de segurança da indústria e proteção contra fraudes. [Robustez]
> - RQNF-03 - Usabilidade intuitiva e acessibilidade, assegurando que o software seja fácil de usar para uma ampla gama de usuários, independentemente de suas habilidades técnicas ou necessidades especiais. [Facilidade de uso] 
> - RQNF-04 - Escalabilidade flexível, permitindo que o sistema se ajuste facilmente a picos inesperados de tráfego e crescimento contínuo do número de usuários. [Confiabilidade] 
> - RQNF-05 - O app deve abrir em até 8 segundos. [Velocidade]
> - RQNF-06 - O app deve ser capaz de guardar informações de outras viagens já feitas. [Portabilidade] 
> - RQNF-07 - O app deve ser em tons claros de laranja, azul e branco porque me lembram viagens. [Facilidade de uso]
> - RQNF-08 - O app deve pesar menos que 1GB. [Tamanho]
> - RQNF-09 - O app deve ficar sem cair 99.9% do tempo. [Confiabilidade]
> - RQNF-10 - O app deve abrir os pacotes em menos de 3 segundos. [Velocidade]
> - RQNF-11 - Os pacotes de viagens devem conter as informações corretas dadas pelo vendedor. [Confiabilidade]

## Matriz de rastreabilidade

| | US001 | US002 | US003 | US004 | US005 | US006 | US007 | US008 | US009 | US010 | US011 | US012 |
|-|-|-|-|-|-|-|-|-|-|-|-|-|
| RQF-01 |X| | | | | | | | | | | |
| RQF-02 | | | |X| | | | | | | | |
| RQF-03 | | | | |X| | | | | | | |
| RQF-04 | | | | | |X| | | | | | |
| RQF-05 | | | | | | | | |X| | | |
| RQF-06 | | | | | | | | | |X| | |
| RQF-07 | | | | | | | | | | |X| |
| RQF-08 | | | | | | | | | | | |X|
| RQF-09 | |X| | | | | | | | | | |
| RQF-10 | | | | | | |X| | | | | |
| RQF-11 | | |X| | | | | | | | | |
| RQF-12 | | | | | | | |X| | | | |
| RQNF-01 | | | | | | | | | | | | |
| RQNF-02 | | | | | | | | | | | | |
| RQNF-03 | | | | | | | | | | | | |
| RQNF-04 | | | | | | | | | | | | |
| RQNF-05 | | | | | | | | | | | | |
| RQNF-06 | | | | | | | | | | | | |
| RQNF-07 | | | | | | | | | | | | |
| RQNF-08 | | | | | | | | | | | | |
| RQNF-09 | | | | | | | | | | | | |
| RQNF-10 | | | | | | | | | | | | |
| RQNF-11 | | | | | | | | | | | | |
| RQNF-12 | | | | | | | | | | | | |
