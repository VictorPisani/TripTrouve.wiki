## Requisitos Funcionais:

> - Requisito A.1: O sistema TripTrouve permitirá que um Usuário personalize filtros de busca para encontrar pacotes de viagem, desde que os critérios selecionados sejam validados e cruzados com as ofertas disponíveis no Banco de Dados de Pacotes.
> - Requisito A.2: O sistema de recomendação de viagens permitirá que um Usuário obtenha uma lista de destinos recomendados com base em suas preferências de viagem, desde que os dados de preferência do usuário sejam verificados e processados pelo Algoritmo de Recomendação.

## Casos de Uso:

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

## Fluxo Principal:

### Requisito A.1: Personalização de Filtros e Locais para Viajar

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

### Requisito A.2: Sistema de Recomendação de Viagens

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

## Fluxos Alternativos:

### Fluxos Alternativos para Requisito A.1: Personalização de Filtros e Locais para Viajar

| Passo | Ação |
|-|-|
| 5.1 | O Sistema identifica que um ou mais filtros selecionados pelo Usuário são inválidos ou incompletos. |
| 5.2 | O Sistema exibe uma mensagem de erro ao Usuário, indicando quais filtros precisam ser corrigidos. |
| 5.3 | O Usuário corrige os filtros e tenta novamente. |
| 6.1 | O Sistema não encontra nenhuma oferta que corresponda aos filtros selecionados pelo Usuário. |
| 6.2 | O Sistema exibe uma mensagem informando que não há pacotes disponíveis para os filtros selecionados e sugere ajustar os filtros. |
| 6.3 | O Usuário ajusta os filtros de busca e realiza uma nova pesquisa. |

### Fluxos Alternativos para Requisito A.2: Sistema de Recomendação de Viagens

| Passo | Ação |
|-|-|
| 5.1 | O Algoritmo de Recomendação não consegue processar as preferências do Usuário devido a dados incompletos ou inválidos. |
| 5.2 | O Sistema exibe uma mensagem ao Usuário solicitando que ele revise e atualize suas preferências de viagem. |
| 5.3 | O Usuário atualiza suas preferências e tenta novamente obter as recomendações. |
| 6.1 | O Algoritmo de Recomendação não encontra destinos que correspondam às preferências do Usuário. |
| 6.2 | O Sistema exibe uma mensagem informando que não há recomendações disponíveis no momento e sugere explorar outras opções ou ajustar as preferências. |
| 6.3 | O Usuário ajusta as preferências de viagem e solicita novamente as recomendações. |