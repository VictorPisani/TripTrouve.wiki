
## A.1.

> - Requisito A.1: O sistema TripTrouve permitirá que um Usuário personalize filtros de busca para encontrar pacotes de viagem, desde que os critérios selecionados sejam validados e cruzados com as ofertas disponíveis no Banco de Dados de Pacotes.

### Caso de uso para Requisito A.1: Personalização de Filtros e Locais para Viajar.

| Campo | Descrição |
|-|-|
| Requisitos Relacionados | Requisito A.1 |
| Descrição Detalhada | O sistema TripTrouve permitirá que um Usuário personalize filtros de busca para encontrar pacotes de viagem, desde que os critérios selecionados sejam validados e cruzados com as ofertas disponíveis no Banco de Dados de Pacotes. |
| Pré-Condições | - O Usuário deve estar autenticado na plataforma TripTrouve.<br>- O Banco de Dados de Pacotes deve estar atualizado com as ofertas disponíveis. |
| Pós-Condição de Sucesso| O sistema exibe uma lista de pacotes de viagem que correspondem aos filtros definidos pelo Usuário. |
| Pós-Condição de Falha | Caso os critérios selecionados pelo Usuário não correspondam a nenhuma oferta disponível, o sistema exibe uma mensagem informando que não há pacotes disponíveis para os filtros selecionados. |
| Atores Principais | Usuário |
| Atores Secundários | Sistema TripTrouve |
| Gatilho | O Usuário acessa a página de busca de viagens e seleciona a opção de personalização de filtros. |
| Casos Incluídos| - O Usuário seleciona os filtros desejados (destino, preço máximo, tipo de viagem, etc.).<br>- O sistema valida os critérios selecionados pelo Usuário.<br>- O sistema busca no Banco de Dados de Pacotes as ofertas que correspondem aos filtros selecionados. |

### Fluxo Principal para Requisito A.1: Personalização de Filtros e Locais para Viajar.

| Passo | Ação |
|-|-|
| 1 | O Usuário acessa a plataforma TripTrouve (Web, Android ou iOS) e faz login. |
| 2 | O Usuário navega até a página de busca de viagens. |
| 3 | O Usuário seleciona a opção de personalização de filtros de viagem. |
| 4 | O Usuário escolhe os filtros desejados, como destino, preço máximo, tipo de viagem, data de viagem, duração da viagem, tipo de acomodação, e atividades incluídas. |
| 5 | O Sistema valida os critérios selecionados pelo Usuário. |
| 6 | O Sistema busca no Banco de Dados de Pacotes as ofertas que correspondem aos filtros definidos pelo Usuário. |
| 7 | O Sistema exibe uma lista de pacotes de viagem que atendem aos critérios selecionados pelo Usuário. |
| 8 | O Usuário visualiza os resultados e pode optar por comparar as opções, ver detalhes ou efetuar a compra de um pacote. |

### Fluxos Alternativos para Requisito A.1: Personalização de Filtros e Locais para Viajar.

| Passo | Ação |
|-|-|
| 5.1 | O Sistema identifica que um ou mais filtros selecionados pelo Usuário são inválidos ou incompletos. |
| 5.2 | O Sistema exibe uma mensagem de erro ao Usuário, indicando quais filtros precisam ser corrigidos. |
| 5.3 | O Usuário corrige os filtros e tenta novamente. |
| 6.1 | O Sistema não encontra nenhuma oferta que corresponda aos filtros selecionados pelo Usuário. |
| 6.2 | O Sistema exibe uma mensagem informando que não há pacotes disponíveis para os filtros selecionados e sugere ajustar os filtros. |
| 6.3 | O Usuário ajusta os filtros de busca e realiza uma nova pesquisa. |

## A.2.

> - Requisito A.2: O sistema de recomendação de viagens permitirá que um Usuário obtenha uma lista de destinos recomendados com base em suas preferências de viagem, desde que os dados de preferência do usuário sejam verificados e processados pelo Algoritmo de Recomendação.

### Caso de uso para Requisito A.2: Sistema de Recomendação de Viagens.

| Campo | Descrição |
|-|-|
| Requisitos Relacionados | Requisito A.2 |
| Descrição Detalhada | O sistema de recomendação de viagens permitirá que um Usuário obtenha uma lista de destinos recomendados com base em suas preferências de viagem, desde que os dados de preferência do usuário sejam verificados e processados pelo Algoritmo de Recomendação. |
| Pré-Condições | - O Usuário deve estar autenticado na plataforma TripTrouve.<br>- O Usuário deve ter preenchido seu perfil de preferências de viagem.<br>- O Algoritmo de Recomendação deve estar operacional e ter acesso ao Banco de Dados de Preferências do Usuário e ao Banco de Dados de Pacotes. |
| Pós-Condição de Sucesso | O sistema exibe uma lista de destinos recomendados que correspondem às preferências de viagem do Usuário. |
| Pós-Condição de Falha | Caso o Algoritmo de Recomendação não encontre destinos que correspondam às preferências do Usuário, o sistema exibe uma mensagem informando que não há recomendações disponíveis no momento. |
| Atores Principais | Usuário |
| Atores Secundários | Sistema TripTrouve |
| Gatilho | O Usuário acessa a página de recomendações de viagem e solicita uma lista de destinos recomendados. |
| Casos Incluídos | - O Usuário atualiza suas preferências de viagem (tipo de viagem, atividades preferidas, destinos de interesse, etc.).<br>- O Algoritmo de Recomendação verifica e processa as preferências do Usuário.<br>- O sistema busca no Banco de Dados de Pacotes as ofertas que correspondem às preferências do Usuário.<br>- O sistema exibe a lista de destinos recomendados ao Usuário. |

### Fluxo Principal para Requisito A.2: Sistema de Recomendação de Viagens.

| Passo | Ação |
|-|-|
| 1 | O Usuário acessa a plataforma TripTrouve (Web, Android ou iOS) e faz login. |
| 2 | O Usuário navega até a página de recomendações de viagem. |
| 3 | O Usuário solicita uma lista de destinos recomendados. |
| 4 | O Usuário atualiza suas preferências de viagem, se necessário, incluindo tipo de viagem, atividades preferidas, destinos de interesse, etc. |
| 5 | O Algoritmo de Recomendação verifica e processa as preferências do Usuário utilizando os dados disponíveis. |
| 6 | O Sistema busca no Banco de Dados de Pacotes as ofertas que correspondem às preferências do Usuário. |
| 7 | O Sistema exibe uma lista de destinos recomendados ao Usuário, baseando-se nas preferências processadas. |
| 8 | O Usuário visualiza as recomendações e pode optar por explorar os destinos sugeridos, comparar opções, ver detalhes ou efetuar a compra de um pacote recomendado. |

### Fluxos Alternativos para Requisito A.2: Sistema de Recomendação de Viagens.

| Passo | Ação |
|-|-|
| 5.1 | O Algoritmo de Recomendação não consegue processar as preferências do Usuário devido a dados incompletos ou inválidos. |
| 5.2 | O Sistema exibe uma mensagem ao Usuário solicitando que ele revise e atualize suas preferências de viagem. |
| 5.3 | O Usuário atualiza suas preferências e tenta novamente obter as recomendações. |
| 6.1 | O Algoritmo de Recomendação não encontra destinos que correspondam às preferências do Usuário. |
| 6.2 | O Sistema exibe uma mensagem informando que não há recomendações disponíveis no momento e sugere explorar outras opções ou ajustar as preferências. |
| 6.3 | O Usuário ajusta as preferências de viagem e solicita novamente as recomendações. |

## A.3.

> - Requisito A.3: O requisito funcional consiste na implementação de um sistema de reservas de hotel online que permita aos usuários realizar reservas de quartos de hotel de forma conveniente e eficiente. Os usuários poderão selecionar as datas de check-in e check-out desejadas, escolher o tipo de quarto e indicar o número de hóspedes para efetuar uma reserva.

### Caso de uso para Requisito A.3: Sistema de Reservas de Hotel.

| Campo | Descrição |
|-|-|
| Requisitos Relacionados | Requisito A.3 |
| Descrição Detalhada | O sistema permitirá aos usuários realizar reservas de quartos de hotel de forma online, selecionando dados de check-in e check-out, tipo de quarto e número de hóspedes. |
| Pré-Condições | - O Usuário deve estar autenticado na plataforma TripTrouve.<br>- O Banco de Dados de Hotéis deve estar atualizado com a disponibilidade de quartos. |
| Pós-Condição de Sucesso | A reserva do quarto de hotel é confirmada e o usuário recebe uma confirmação da reserva. |
| Pós-Condição de Falha | Caso a reserva não possa ser concluída, o sistema exibe uma mensagem de erro informando o motivo da falha (ex: falta de disponibilidade, erro de sistema). |
| Atores Principais | Usuário |
| Atores Secundários | Sistema TripTrouve |
| Gatilho | O Usuário acessa a página de reservas de hotel e inicia o processo de reserva. |
| Casos Incluídos | - O Usuário seleciona as datas de check-in e check-out.<br>- O Usuário escolhe o tipo de quarto.<br>- O Usuário informa o número de hóspedes.<br>- O Sistema verifica a disponibilidade dos quartos selecionados.<br>- O Sistema confirma a reserva e exibe os detalhes da mesma para o Usuário. |

### Fluxo Principal para Requisito A.3: Sistema de Reservas de Hotel.

| Passo | Ação |
|-|-|
| 1 | O Usuário acessa a plataforma TripTrouve (Web, Android ou iOS) e faz login. |
| 2 | O Usuário navega até a página de reservas de hotel. |
| 3 | O Usuário seleciona as datas de check-in e check-out. |
| 4 | O Usuário escolhe o tipo de quarto desejado. |
| 5 | O Usuário informa o número de hóspedes. |
| 6 | O Sistema verifica a disponibilidade dos quartos com base nos critérios selecionados. |
| 7 | O Sistema confirma a reserva e exibe os detalhes da mesma para o Usuário. |
| 8 | O Usuário finaliza a reserva e recebe uma confirmação da mesma via e-mail ou notificação no aplicativo. |

### Fluxos Alternativos para Requisito A.3: Sistema de Reservas de Hotel.

| Passo | Ação |
|-|-|
| 6.1 | O Sistema identifica que não há quartos disponíveis para as datas e critérios selecionados. |
| 6.2 | O Sistema exibe uma mensagem informando que não há disponibilidade para as datas e critérios selecionados, sugerindo outras datas ou tipos de quarto. |
| 6.3 | O Usuário ajusta as datas, tipo de quarto ou número de hóspedes e tenta novamente. |
| 7.1 | O Sistema encontra um erro ao tentar confirmar a reserva (ex: problema de conexão, erro no sistema). |
| 7.2 | O Sistema exibe uma mensagem de erro ao Usuário, informando que a reserva não pôde ser concluída e sugerindo tentar novamente mais tarde. |
| 7.3 | O Usuário pode optar por tentar novamente ou salvar a busca para concluir a reserva mais tarde. |

## A.4.

> - Requisito A.4: O Usuário logo quando efetuar o login no site ou aplicativo terá uma série de perguntas básicas para enfim começarmos a recomendar lugares que se adaptam ao gosto do usuário 

### Caso de uso para Requisito A.4: Sistema de Recomendação de Locais.

| Campo | Descrição |
|-|-|
| Requisitos Relacionados | Requisito A.4 |
| Descrição Detalhada | O Usuário, ao efetuar o login no site ou aplicativo, responderá a uma série de perguntas básicas para que o sistema possa recomendar lugares que se adaptem ao gosto do usuário. |
| Pré-Condições | O Usuário deve estar autenticado no sistema. |
| Pós-Condição de Sucesso | As respostas às perguntas são salvas e o sistema começa a gerar recomendações personalizadas. |
| Pós-Condição de Falha | As respostas às perguntas não são salvas e o sistema não gera recomendações personalizadas. |
| Atores Principais | Usuário |
| Atores Secundários | Sistema TripTrouve |
| Gatilho | O Usuário efetua login no site ou aplicativo. |
| Casos Incluídos | Autenticar Usuário, Responder Perguntas de Preferências, Salvar Respostas, Gerar Recomendações |

### Fluxo Principal para Requisito A.4: Sistema de Recomendação de Locais.

| Passo | Ação |
|-|-|
| 1 | O Usuário efetua login no site ou aplicativo. |
| 2 | O Sistema TripTrouve apresenta uma série de perguntas básicas sobre preferências de viagem ao Usuário. |
| 3 | O Usuário responde às perguntas apresentadas. |
| 4 | O Sistema TripTrouve valida as respostas fornecidas pelo Usuário. |
| 5 | As respostas são salvas no Banco de Dados de Preferências de Usuário. |
| 6 | O Sistema TripTrouve utiliza as respostas para gerar recomendações personalizadas de lugares. |
| 7 | As recomendações são apresentadas ao Usuário na página principal. |

### Fluxos Alternativos para Requisito A.4: Sistema de Recomendação de Locais.

| Passo | Ação |
|-|-|
| 4.1 | O Sistema TripTrouve detecta que uma ou mais respostas fornecidas pelo Usuário são inválidas ou incompletas. |
| 4.2 | O Sistema TripTrouve solicita ao Usuário que corrija ou complete as respostas. |
| 4.3 | O Usuário corrige ou completa as respostas e prossegue para o próximo passo. |

## A.5.

> - Requisito A.5: O sistema permite aos usuários visualizar e gerenciar seus pagamentos e faturas relacionados aos pacotes de viagens adquiridos.

### Caso de uso para Requisito A.5: Gerenciamento de Pagamentos e Faturas.

| Campo | Descrição |
|-------|-----------|
| Requisitos Relacionados | Requisito A.5. |
| Descrição Detalhada | Gerenciamento de Pagamentos e Faturas |
| Pré-Condições | O usuário deve estar autenticado no sistema.<br>O sistema deve ter histórico de pagamentos e faturas associados à conta do usuário. |
| Pós-Condição de Sucesso | O usuário pode visualizar suas faturas e informações de pagamento.<br>O usuário pode atualizar suas informações de pagamento.<br>O sistema armazena de forma segura quaisquer alterações nas informações de pagamento. |
| Pós-Condição de Falha | Se o usuário inserir credenciais inválidas, o sistema exibirá uma mensagem de erro e solicitará que o usuário tente novamente.<br>Se as novas informações de pagamento forem inválidas ou não puderem ser validadas, o sistema exibirá uma mensagem de erro e solicitará que o usuário corrija as informações. |
| Atores Principais | Usuário autenticado (cliente que adquiriu pacotes de viagens) |
| Atores Secundários | Empresa de Viagens |
| Gatilho | Usuário acessa o aplicativo de viagens e faz login. |
| Casos Incluídos | Notificação de pagamento pendente ou vencido: O sistema pode enviar notificações automáticas aos usuários sobre pagamentos pendentes ou vencidos. |

### Fluxo Principal para Requisito A.5: Gerenciamento de Pagamentos e Faturas.

| Passo | Ação |
|-------|------|
| 1 | O usuário acessa o aplicativo de viagens e faz login. |
| 2 | O sistema verifica as credenciais do usuário e autentica o login. |
| 3 | O usuário navega até a seção de "Pagamentos e Faturas" no aplicativo. |
| 4 | O sistema exibe uma lista de todas as faturas e pagamentos associados à conta do usuário. |
| 5 | O usuário seleciona uma fatura para visualizar os detalhes. |
| 6 | O sistema exibe os detalhes da fatura selecionada, incluindo data, valor, status do pagamento e métodos de pagamento disponíveis. |
| 7 | O usuário escolhe atualizar as informações de pagamento. |
| 8 | O sistema solicita as novas informações de pagamento do usuário. |
| 9 | O usuário insere as novas informações de pagamento e confirma a atualização. |
| 10 | O sistema valida as novas informações e atualiza o banco de dados. |
| 11 | O sistema confirma ao usuário que as informações de pagamento foram atualizadas com sucesso. |

## Fluxos Alternativos:

### Fluxos Alternativos para Requisito A.5: Gerenciamento de Pagamentos e Faturas.

| Passo | Ação |
|-------|------|
| 2.1 | O usuário insere credenciais inválidas. |
| 2.2 | O sistema exibe uma mensagem de erro e solicita que o usuário tente novamente. |
| 7.1 | O usuário insere novas informações de pagamento inválidas ou incompletas. |
| 7.2 | O sistema exibe uma mensagem de erro indicando quais informações precisam ser corrigidas. |
| 7.3 | O usuário corrige as informações de pagamento e tenta novamente. |

## Diagrama de Casos de Uso UML
![DiagramaUML drawio (1)](https://github.com/VictorPisani/TripTrouve/assets/162510692/38a1d180-ec67-4780-ad00-ea988d42af96)
