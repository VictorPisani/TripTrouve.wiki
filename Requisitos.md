## Requisitos de usuários

### Must Have:
> - US001 - Como um cliente que está planejando uma viagem gostaria de realizar o pagamento do pacote de viagem de forma rápida e segura.
> - US002 - Eu como Contribuinte quero poder editar meus pacotes de viagens para poder atualizar os usuários do estado que se encontra o pacote.
> - US003 - Eu como Usuário quero um chat para poder retirar minhas dúvidas a qualquer minuto.
> - US013 - Eu como usuário do TripTrouve gostaria de ter uma interface rápida e intuitiva, facilitando a escolha do meu destino.
> - US020 - Como um usuário, após retornar de uma viagem, eu quero poder avaliar o pacote de viagem adquirido, para compartilhar minha experiência e contribuir para a melhoria dos serviços oferecidos.
> - US021 - Eu como cliente da TripTrouve gostaria de uma aba de relatos de outros clientes para ver como foram as outras experiências para o mesmo lugar que eu pretendo ir.
> - US022 - Eu como usuário necessito de um suporte para sanar dúvidas específicas e de rápida resolução. 

### Should Have:
> - US004 - Como uma gerente de projetos, desejo poder aplicar filtros avançados à minha pesquisa de pacotes de viagens para refinar os resultados. 
> - US005 - Eu como usuário do TripTrouve gostaria que o aplicativo oferecesse mais opções de filtros para colocar meus gostos e assim ter viagens mais econômicas do meu jeito.
> - US006 - Eu como usuário do TripTrouve gostaria que o aplicativo tivesse uma função de comparação dos preços para pousadas, companhias aéreas, pontos turísticos.
> - US007 - Eu como Cliente quero promoções nos pacotes de viagens para pagar menos viajando.
> - US008 - Eu como Usuário quero poder ver relatos de outros clientes para poder me dar segurança na compra.
> - US014 - Eu como analista de desempenho, quero um espaço dedicado aos feedbacks dos usuários, tornando as possíveis atualizações mais eficientes. 
> - US015 - Eu como usuário, gostaria de um SAC humanizado, facilitando a compreensão e ajudando na resolução do problema de forma mais prática. 
> - US017 - Como um usuário, eu quero pesquisar pacotes de viagens para o Caribe com dados flexíveis, para encontrar a melhor opção de acordo com meu orçamento e disponibilidade.
> - US018 - Como um usuário, eu desejo poder visualizar detalhes completos de um pacote de viagem para a Europa, incluindo itinerário, atrações e atividades inclusas, para tomar uma decisão informada.
> - US019 - Como um usuário, eu gostaria de poder personalizar um pacote de viagem para a Ásia, adicionando serviços extras como traslados e passeios opcionais, para atender às minhas preferências específicas.
> - US023 - Eu representado como cliente gostaria de avaliar cada sugestão de viajem para que as futuras sugestões sejam relacionadas a minha avaliação da sugestão anterior.
> - US024 - Eu como usuário gostaria de um aplicativo de design minimalista e intuitivo para fácil uso e métodos de pesquisas rápidas.

### Could Have:
> - US009 - Como empreendedor, gostaria de receber avaliações sobre os pacotes de viagens com base em minhas preferências.
> - US010 - Eu como usuário do TripTrouve gostaria de ver mais opções de atividades e atrações turísticas para serem reservadas através do aplicativo para ter minha viajem planejada com mais detalhes.
> - US011 - Eu como usuário do TripTrouve gostaria de uma opção de organizar uma viajem com dois orçamentos diferentes simultâneos para saber quais pontos eu deixaria de visitar com um orçamento mais baixo.
> - US016 - Eu como Usuário do TripTrouve, gostaria de notificações de propostas, baseadas nos meus filtros e buscas feitas na plataforma.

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

| RQF - 13 | Interface Rápida e Intuitiva |
|-|-|
| Função: | Desenvolver uma interface rápida e intuitiva para facilitar a escolha do destino pelos usuários do TripTrouve. |
| Descrição: | Esta função visa proporcionar aos usuários uma experiência de navegação fluida e intuitiva, permitindo que eles escolham seu destino de forma eficiente e sem complicações. |
| Entradas: | Interação dos usuários com a interface do aplicativo ou site. |
| Origem: | Usuário do TripTrouve. |
| Saídas: | Interface do aplicativo ou site otimizada para rápida navegação e fácil compreensão. |
| Destino: | Página inicial e páginas de pesquisa de destinos do TripTrouve. |
| Ação: | O sistema desenvolve uma interface de usuário que prioriza a rapidez e a facilidade de uso, garantindo que os usuários possam navegar pelo aplicativo ou site de forma intuitiva e eficiente. |
| Pré-condição: | Usuário acessa o TripTrouve em um dispositivo compatível. |
| Pós-condição: | Os usuários experimentam uma interface rápida e intuitiva que simplifica o processo de escolha do destino, melhorando sua experiência geral. |
| Efeitos colaterais: | Nenhum. |

| RQF - 14 | Espaço para Feedback dos Usuários |
|-|-|
| Função: | Implementar um espaço dedicado para os feedbacks dos usuários, visando tornar as possíveis atualizações mais eficientes. |
| Descrição: | Esta função oferece aos usuários um espaço específico dentro do aplicativo ou site para fornecerem feedbacks sobre sua experiência, permitindo que a equipe de desenvolvimento colete informações valiosas para melhorar o sistema. |
| Entradas: | Feedbacks e comentários dos usuários sobre o aplicativo ou site. |
| Origem: | Usuário. |
| Saídas: | Registro e análise dos feedbacks dos usuários. |
| Destino: | Equipe de desenvolvimento ou departamento responsável pelo gerenciamento de feedbacks. |
| Ação: | O sistema disponibiliza um espaço designado onde os usuários podem fornecer feedbacks e comentários sobre sua experiência com o aplicativo ou site, facilitando a coleta e análise dessas informações pela equipe responsável. |
| Pré-condição: | Usuário autenticado e navegando no aplicativo ou site. |
| Pós-condição: | A equipe de desenvolvimento recebe feedbacks dos usuários, que são utilizados para identificar áreas de melhoria e orientar as atualizações futuras do sistema, visando uma experiência ainda melhor para os usuários. |
| Efeitos colaterais: | Nenhum. |

| RQF - 15 | SAC Humanizado |
|-|-|
| Função: | Implementar um SAC (Serviço de Atendimento ao Cliente) humanizado, visando facilitar a compreensão e ajudar na resolução de problemas de forma prática. |
| Descrição: | Esta função oferece aos usuários um serviço de atendimento ao cliente que prioriza a empatia, a compreensão e a resolução eficiente de problemas, proporcionando uma experiência mais positiva e satisfatória. |
| Entradas: | Consultas, reclamações e solicitações dos usuários. |
| Origem: | Usuário. |
| Saídas: | Respostas e soluções para as consultas, reclamações e solicitações dos usuários. |
| Destino: | Equipe de atendimento ao cliente ou departamento responsável pelo SAC. |
| Ação: | O sistema disponibiliza um serviço de atendimento ao cliente que conta com agentes treinados para oferecer um atendimento humanizado, compreendendo as necessidades dos usuários e buscando resolver seus problemas de forma prática e eficiente. |
| Pré-condição: | Usuário acessa o canal de atendimento ao cliente do aplicativo, site ou outro meio de comunicação. |
| Pós-condição: | O usuário recebe respostas e soluções para suas consultas, reclamações ou solicitações de forma satisfatória e humanizada, melhorando sua experiência geral com o serviço. |
| Efeitos colaterais: | Nenhum. |

| RQF - 16 | Notificações de Propostas Personalizadas |
|-|-|
| Função: | Implementar notificações de propostas personalizadas com base nos filtros e buscas feitas pelos usuários na plataforma do TripTrouve. |
| Descrição: | Esta função permite que os usuários recebam notificações sobre propostas de viagens personalizadas que atendam aos seus critérios de busca e filtros, oferecendo uma experiência mais relevante e conveniente. |
| Entradas: | Filtros e critérios de busca dos usuários, dados das propostas disponíveis. |
| Origem: | Sistema do TripTrouve. |
| Saídas: | Notificações de propostas personalizadas enviadas aos usuários. |
| Destino: | Dispositivos dos usuários (por exemplo: aplicativo móvel, e-mail). |
| Ação: | O sistema monitora as buscas e filtros realizados pelos usuários na plataforma e envia notificações automáticas quando novas propostas de viagem que correspondem aos critérios são encontradas. |
| Pré-condição: | Usuário autenticado e com filtros de busca definidos na plataforma. |
| Pós-condição: | Os usuários recebem notificações de propostas personalizadas que atendem às suas preferências, possibilitando a descoberta de novas opções de viagem de forma conveniente. |
| Efeitos colaterais: | Nenhum. |

| RQF - 17 | Pesquisa Flexível de Pacotes de Viagens para o Caribe |
|-|-|
| Função: | Oferecer uma pesquisa flexível de pacotes de viagens para o Caribe, permitindo que os usuários encontrem a melhor opção de acordo com seu orçamento e disponibilidade. |
| Descrição: | Esta função permite que os usuários realizem uma pesquisa de pacotes de viagens para o Caribe com dados flexíveis, como datas de viagem, faixa de preço e outros critérios, facilitando a busca pela melhor opção personalizada. |
| Entradas: | Critérios flexíveis de pesquisa, como datas de viagem, faixa de preço, tipo de acomodação, entre outros. |
| Origem: | Usuário. |
| Saídas: | Lista de pacotes de viagens para o Caribe que correspondem aos critérios de pesquisa fornecidos. |
| Destino: | Página de resultados de pesquisa no TripTrouve. |
| Ação: | O sistema permite que os usuários ingressem seus critérios de pesquisa flexíveis, processa esses dados e retorna uma lista de pacotes de viagens para o Caribe que atendam às suas preferências. |
| Pré-condição: | Usuário autenticado no TripTrouve e na página de pesquisa de pacotes de viagens. |
| Pós-condição: | O usuário visualiza uma lista de opções de pacotes de viagens para o Caribe que correspondem aos critérios de pesquisa flexíveis fornecidos, facilitando a escolha da melhor opção de acordo com seu orçamento e disponibilidade. |
| Efeitos colaterais: | Nenhum. |

| RQF - 18 | Visualização Detalhada de Pacotes de Viagens para a Europa |
|-|-|
| Função: | Permitir que os usuários visualizem detalhes completos de um pacote de viagem para a Europa, incluindo itinerário, atrações e atividades inclusas. |
| Descrição: | Esta função oferece aos usuários a capacidade de acessar informações detalhadas sobre um pacote de viagem específico para a Europa, fornecendo um itinerário completo, lista de atrações e atividades inclusas, para que possam tomar uma decisão informada. |
| Entradas: | Seleção de um pacote de viagem para a Europa. |
| Origem: | Usuário. |
| Saídas: | Detalhes completos do pacote de viagem, incluindo itinerário, atrações e atividades inclusas. |
| Destino: | Página de detalhes do pacote de viagem no TripTrouve. |
| Ação: | O sistema exibe uma página dedicada ao pacote de viagem selecionado, apresentando um itinerário detalhado, lista de atrações e atividades inclusas, permitindo que os usuários analisem todas as informações relevantes antes de tomar uma decisão. |
| Pré-condição: | Usuário autenticado no TripTrouve e navegando na página de detalhes do pacote de viagem. |
| Pós-condição: | O usuário visualiza detalhes completos do pacote de viagem para a Europa, permitindo uma análise detalhada para tomar uma decisão informada sobre a reserva. |
| Efeitos colaterais: | Nenhum. |

| RQF - 19 | Personalização de Pacotes de Viagens para a Ásia |
|-|-|
| Função: | Permitir que os usuários personalizem um pacote de viagem para a Ásia, adicionando serviços extras como traslados e passeios opcionais para atender às suas preferências específicas. |
| Descrição: | Esta função oferece aos usuários a capacidade de personalizar um pacote de viagem para a Ásia, selecionando e adicionando serviços extras, como traslados e passeios opcionais, para atender às suas preferências e necessidades específicas. |
| Entradas: | Seleção de um pacote de viagem para a Ásia, escolha de serviços extras como traslados e passeios opcionais. |
| Origem: | Usuário. |
| Saídas: | Pacote de viagem personalizado com serviços extras selecionados pelo usuário. |
| Destino: | Página de personalização de pacotes de viagens no TripTrouve. |
| Ação: | O sistema permite que os usuários selecionem um pacote de viagem para a Ásia e personalizem adicionando serviços extras, como traslados e passeios opcionais, durante o processo de reserva. |
| Pré-condição: | Usuário autenticado no TripTrouve e navegando na página de personalização de pacotes de viagens. |
| Pós-condição: | O usuário finaliza a personalização do pacote de viagem para a Ásia, garantindo que atenda às suas preferências específicas e necessidades de viagem. |
| Efeitos colaterais: | Nenhum. |

| RQF - 20 | Avaliação de Pacotes de Viagens |
|-|-|
| Função: | Permitir que os usuários avaliem os pacotes de viagens adquiridos após retornar de uma viagem. |
| Descrição: | Esta função oferece aos usuários a capacidade de compartilhar suas experiências avaliando os pacotes de viagens que adquiriram, contribuindo para a melhoria dos serviços oferecidos e ajudando outros usuários a tomarem decisões informadas. |
| Entradas: | Avaliação do pacote de viagem (por exemplo: classificação por estrelas, comentários). |
| Origem: | Usuário. |
| Saídas: | Avaliação registrada e disponibilizada para outros usuários visualizarem. |
| Destino: | Página de avaliação de pacotes de viagens no TripTrouve. |
| Ação: | O sistema permite que os usuários acessem uma página dedicada à avaliação de pacotes de viagens após retornarem de uma viagem, onde podem fornecer uma classificação por estrelas e comentários sobre sua experiência. |
| Pré-condição: | Usuário autenticado no TripTrouve e acessando a página de avaliação de pacotes de viagens após retornar de uma viagem. |
| Pós-condição: | A avaliação do pacote de viagem é registrada no sistema e disponibilizada para outros usuários visualizarem, contribuindo para a melhoria contínua dos serviços oferecidos. |
| Efeitos colaterais: | Nenhum. |

| RQF - 21 | Aba de Relatos de Outros Clientes |
|-|-|
| Função: | Implementar uma aba de relatos de outros clientes na TripTrouve, permitindo aos usuários verem as experiências de outros clientes para o mesmo lugar que pretendem visitar. |
| Descrição: | Esta função oferece aos clientes da TripTrouve a capacidade de acessar uma aba dedicada onde podem visualizar relatos e experiências de outros clientes que visitaram o mesmo destino, ajudando-os a tomar decisões mais informadas sobre suas viagens. |
| Entradas: | Navegação na aba de relatos de outros clientes. |
| Origem: | Cliente da TripTrouve. |
| Saídas: | Relatos e experiências compartilhadas por outros clientes. |
| Destino: | Página de relatos de outros clientes na TripTrouve. |
| Ação: | O sistema disponibiliza uma aba na TripTrouve onde os clientes podem visualizar relatos e experiências compartilhadas por outros clientes que visitaram o mesmo destino, oferecendo insights e informações úteis para suas próprias viagens. |
| Pré-condição: | Cliente autenticado na TripTrouve e navegando na plataforma. |
| Pós-condição: | Os clientes têm acesso a relatos de outros clientes, o que contribui para uma decisão mais informada e uma experiência de viagem mais satisfatória. |
| Efeitos colaterais: | Nenhum. |

| RQF - 22 | Suporte para Dúvidas Específicas e Rápida Resolução |
|-|-|
| Função: | Implementar um suporte dedicado para sanar dúvidas específicas dos usuários com rápida resolução. |
| Descrição: | Esta função oferece aos usuários um canal de suporte dedicado, onde podem receber assistência para dúvidas específicas e obter uma rápida resolução de problemas ou questões relacionadas à plataforma. |
| Entradas: | Dúvidas específicas dos usuários. |
| Origem: | Usuário. |
| Saídas: | Resolução das dúvidas dos usuários. |
| Destino: | Canal de suporte da TripTrouve. |
| Ação: | O sistema disponibiliza um canal de suporte dedicado, como um chat ao vivo ou um sistema de tickets, onde os usuários podem enviar suas dúvidas específicas e receber respostas rápidas e precisas da equipe de suporte. |
| Pré-condição: | Usuário autenticado na TripTrouve e acessando o canal de suporte. |
| Pós-condição: | As dúvidas dos usuários são resolvidas de forma rápida e eficiente, garantindo uma experiência satisfatória e proporcionando maior confiança na plataforma. |
| Efeitos colaterais: | Nenhum. |

| RQF - 23 | Avaliação de Sugestões de Viagem |
|-|-|
| Função: | Permitir que os clientes avaliem cada sugestão de viagem recebida, influenciando as futuras sugestões com base em suas avaliações anteriores. |
| Descrição: | Esta função oferece aos clientes a capacidade de avaliar cada sugestão de viagem recebida, fornecendo feedback sobre sua relevância e satisfação, e utilizando essas avaliações para personalizar e aprimorar as futuras sugestões de viagem. |
| Entradas: | Avaliação de sugestões de viagem (por exemplo: classificação por estrelas, comentários). |
| Origem: | Cliente da TripTrouve. |
| Saídas: | Avaliação registrada e considerada para futuras sugestões de viagem. |
| Destino: | Sistema de recomendação de viagens da TripTrouve. |
| Ação: | O sistema permite que os clientes avaliem cada sugestão de viagem recebida, atribuindo uma classificação por estrelas e/ou deixando comentários, e utiliza essas avaliações para ajustar e personalizar as futuras sugestões de viagem de acordo com as preferências do cliente. |
| Pré-condição: | Cliente autenticado na TripTrouve e visualizando uma sugestão de viagem. |
| Pós-condição: | A avaliação da sugestão de viagem é registrada no sistema e considerada para futuras recomendações, garantindo que as sugestões sejam mais relevantes e alinhadas com as preferências do cliente ao longo do tempo. |
| Efeitos colaterais: | Nenhum. |

| RQF - 24 | Aplicativo de Design Minimalista e Intuitivo |
|-|-|
| Função: | Desenvolver um aplicativo com design minimalista e intuitivo para facilitar o uso e proporcionar métodos de pesquisa rápidos. |
| Descrição: | Esta função visa criar um aplicativo com uma interface limpa e intuitiva, facilitando a navegação e o uso para os usuários, além de oferecer métodos de pesquisa rápidos para uma experiência eficiente. |
| Entradas: | Interações do usuário com o aplicativo. |
| Origem: | Usuário. |
| Saídas: | Interface do aplicativo, resultados de pesquisa. |
| Destino: | Dispositivo móvel dos usuários. |
| Ação: | O sistema desenvolve um aplicativo com um design minimalista, usando elementos visuais simples e intuitivos, além de fornecer métodos de pesquisa eficazes que retornam resultados rapidamente. |
| Pré-condição: | Aplicativo instalado e aberto no dispositivo móvel. |
| Pós-condição: | Os usuários experimentam uma interface de usuário minimalista e intuitiva que facilita a navegação e o uso do aplicativo, além de permitir pesquisas rápidas e eficientes. |
| Efeitos colaterais: | Nenhum. |

## Requisitos não-funcionais:
> - RQNF-01 - Desempenho otimizado, garantindo tempos de carregamento rápidos e resposta ágil mesmo em períodos de alta demanda, como durante promoções ou períodos de férias. [Velocidade]
> - RQNF-02 - Segurança robusta, incluindo criptografia de dados sensíveis dos usuários, conformidade com padrões de segurança da indústria e proteção contra fraudes. [Robustez]
> - RQNF-03 - Usabilidade clara, a qual assegura que o software seja fácil de usar para uma ampla gama de usuários, independentemente de suas habilidades técnicas ou necessidades especiais. [Facilidade de uso] 
> - RQNF-04 - Escalabilidade flexível, permitindo que o sistema se ajuste facilmente a picos inesperados de tráfego e crescimento contínuo do número de usuários. [Confiabilidade] 
> - RQNF-05 - O app deve abrir em até 8 segundos. [Velocidade]
> - RQNF-06 - O software deve ser capaz de lidar com um aumento significativo no número de usuários e transações sem comprometer a qualidade do serviço. [Escalabilidade] 
> - RQNF-07 - O app deve ser em tons claros de laranja, azul e branco porque me lembram viagens. [Facilidade de uso]
> - RQNF-08 - O app deve pesar menos que 1GB. [Tamanho]
> - RQNF-09 - O app deve ficar sem cair 99.9% do tempo. [Confiabilidade]
> - RQNF-10 - O app deve abrir os pacotes em menos de 3 segundos. [Velocidade]
> - RQNF-11 - Os pacotes de viagens devem conter as informações corretas dadas pelo vendedor. [Confiabilidade]
> - RQNF-12 - Eu gostaria que o aplicativo tenha um design que seja com cores vivas. [Estética]
> - RQNF-13 - Eu quero que o aplicativo armazene os dados com a política de segurança de dados. [Segurança]
> - RQNF-14 - Eu quero que o aplicativo seja acessível para todos os tipos de usuários, do experiente ao mais novato em tecnologia. [Facilidade de uso]
> - RQNF-15 - Eu quero que o aplicativo tenha um bom desempenho e confiabilidade, para garantir uma experiência mais fluida. [Confiabilidade]
> - RQNF-16 - Eu quero que o app tenha transições de telas animadas, deixando esteticamente mais polido os acessos dentro da plataforma. [Estética]
> - RQNF-17 - Quero uma página de início com cores mais chamativas, com design baseado em simbologias de turismo. [Estética]
> - RQNF-18 - Quero que o aplicativo seja confidente com minhas escolhas, evitando a venda informações a terceiros. [Confiabilidade]
> - RQNF-19 - Quero que o aplicativo seja multiplataforma, abrangendo sistemas operacionais diferentes como iOS, Android, Mac, Windows, etc. [Postabilidade]
> - RQNF-20 - O sistema deve responder a consultas de usuários em menos de 1 segundo, mesmo sob carga máxima. [Desempenho]
> - RQNF-21 - Os dados dos usuários devem ser criptografados durante a transmissão e armazenamento, seguindo os padrões de segurança mais recentes da indústria. [Segurança]
> - RQNF-22 - O sistema deve estar disponível para uso 24 horas por dia, 7 dias por semana, com um tempo de inatividade planejado de no máximo 1 hora por mês para manutenção. [Disponibilidade]
> - RQNF-23 - O sistema deve ser capaz de lidar com um aumento de 100% na carga de trabalho sem comprometer significativamente o desempenho. [Escalabilidade]
> - RQNF-24 - Deve ser capaz de se adaptar a diferentes dispositivos e tamanhos de tela, garantindo uma experiência consistente em computadores, tablets e smartphones. [Adaptabilidade]

## Matriz de rastreabilidade

| | US001 | US002 | US003 | US004 | US005 | US006 | US007 | US008 | US009 | US010 | US011 | US012 | US013 | US014 | US015 | US016 | US017 | US018 | US019 | US020 | US021 | US022 | US023 | US024 |
|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|
| RQF-01 |X| | | | | | | | | | | | | | | | | | | | | | | |
| RQF-02 | | | |X| | | | | | | | | | | | | | | | | | | | |
| RQF-03 | | | | |X| | | | | | | | | | | | | | | | | | | |
| RQF-04 | | | | | |X| | | | | | | | | | | | | | | | | | |
| RQF-05 | | | | | | | | |X| | | | | | | | | | | | | | | |
| RQF-06 | | | | | | | | | |X| | | | | | | | | | | | | | |
| RQF-07 | | | | | | | | | | |X| | | | | | | | | | | | | |
| RQF-08 | | | | | | | | | | | |X| | | | | | | | | | | | |
| RQF-09 | |X| | | | | | | | | | | | | | | | | | | | | | |
| RQF-10 | | | | | | |X| | | | | | | | | | | | | | | | | |
| RQF-11 | | |X| | | | | | | | | | | | | | | | | | | | | |
| RQF-12 | | | | | | | |X| | | | | | | | | | | | | | | | |
| RQF-13 | | | | | | | | | | | | |X| | | | | | | | | | | |
| RQF-14 | | | | | | | | | | | | | |X| | | | | | | | | | |
| RQF-15 | | | | | | | | | | | | | | |X| | | | | | | | | |
| RQF-16 | | | | | | | | | | | | | | | |X| | | | | | | | |
| RQF-17 | | | | | | | | | | | | | | | | |X| | | | | | | |
| RQF-18 | | | | | | | | | | | | | | | | | |X| | | | | | |
| RQF-19 | | | | | | | | | | | | | | | | | | |X| | | | | |
| RQF-20 | | | | | | | | | | | | | | | | | | | |X| | | | |
| RQF-21 | | | | | | | | | | | | | | | | | | | | |X| | | |
| RQF-22 | | | | | | | | | | | | | | | | | | | | | |X| | |
| RQF-23 | | | | | | | | | | | | | | | | | | | | | | |X| |
| RQF-24 | | | | | | | | | | | | | | | | | | | | | | | |X|
| RQNF-01 | | | | | | | | | | | | | | | | | | | | | | | | |
| RQNF-02 | | | | | | | | | | | | | | | | | | | | | | | | |
| RQNF-03 | | | | | | | | | | | | | | | | | | | | | | | | |
| RQNF-04 | | | | | | | | | | | | | | | | | | | | | | | | |
| RQNF-05 | | | | | | | | | | | | | | | | | | | | | | | | |
| RQNF-06 | | | | | | | | | | | | | | | | | | | | | | | | |
| RQNF-07 | | | | | | | | | | | | | | | | | | | | | | | | |
| RQNF-08 | | | | | | | | | | | | | | | | | | | | | | | | |
| RQNF-09 | | | | | | | | | | | | | | | | | | | | | | | | |
| RQNF-10 | | | | | | | | | | | | | | | | | | | | | | | | |
| RQNF-11 | | | | | | | | | | | | | | | | | | | | | | | | |
| RQNF-12 | | | | | | | | | | | | | | | | | | | | | | | | |
| RQNF-13 | | | | | | | | | | | | | | | | | | | | | | | | |
| RQNF-14 | | | | | | | | | | | | | | | | | | | | | | | | |
| RQNF-15 | | | | | | | | | | | | | | | | | | | | | | | | |
| RQNF-16 | | | | | | | | | | | | | | | | | | | | | | | | |
| RQNF-17 | | | | | | | | | | | | | | | | | | | | | | | | |
| RQNF-18 | | | | | | | | | | | | | | | | | | | | | | | | |
| RQNF-19 | | | | | | | | | | | | | | | | | | | | | | | | |
| RQNF-20 | | | | | | | | | | | | | | | | | | | | | | | | |
| RQNF-21 | | | | | | | | | | | | | | | | | | | | | | | | |
| RQNF-22 | | | | | | | | | | | | | | | | | | | | | | | | |
| RQNF-23 | | | | | | | | | | | | | | | | | | | | | | | | |
| RQNF-24 | | | | | | | | | | | | | | | | | | | | | | | | |
