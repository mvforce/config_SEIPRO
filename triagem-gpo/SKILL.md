---
name: triagem-gpo
description: "Triar processos na caixa da GPO da ANTAQ no SEI. Levantar vermelhos sem atribuição, entradas e retornos, classificar NUPs, organizar marcadores, tags e blocos, distribuir processos e preparar minutas. Distinguir pedido de autorização para celebrar contratos de transição, passagem e uso temporário, conferência da via assinada, aditivos e cadastro. Acompanhar instrumentos das regionais e da SFC, inclusive privados, da remessa à conclusão. Tratar cadastro no Arrendamento V2, planilha e DOU conforme o escopo solicitado."
---

# Triagem da caixa da GPO

Tratar o pedido como uma rodada delimitada. Respeitar o escopo indicado pelo usuário e executar as etapas independentes mesmo se uma delas ficar pendente. Distinguir a providência recomendada da ação praticada.

## 1. Definir a seleção e o alcance

| Pedido | Como agir |
|---|---|
| “O que chegou em vermelho e sem atribuição?” | Listar somente os recebidos ainda não lidos pela unidade **e** sem responsável na GPO. Preservar a lista original antes de abrir autos. |
| “O que está sem atribuição?” | Incluir também os já lidos que permanecem sem responsável. Se o pedido mencionar dois conjuntos separados, apresentar os dois e destacar as interseções. |
| “Triar a caixa” | Na ausência de outro recorte, levantar os vermelhos sem atribuição e, em quadro separado, acompanhar as remessas para cadastro, inclusive pendências já lidas e atribuídas. |
| “O que entrou desde...” ou “atualizar acompanhamento” | Usar o período em Brasília e a data da efetiva remessa à GPO. Abranger retornos, processos lidos e atribuídos. Examinar histórico para identificar saídas posteriores. Explicitar se só a caixa atual pôde ser verificada. |
| NUP ou carga de servidor | Limitar ao NUP ou à carga indicada, independentemente da cor. Na retomada, verificar também os NUPs pendentes da rodada anterior dentro do escopo. |
| “Organize este processo na GPO” | Aplicar o marcador, a tag e os blocos pertinentes. Atribuir se houver indicação ou regra de distribuição aplicável. |
| “Acompanhe os contratos das regionais” | Conferir o fluxo do item 6, da origem à conclusão, sem alterar cadastros, processos ou atribuições. |
| “Rode a rotina de cadastro” | Aplicar o item 6.4 a cada instrumento. Só cadastrar se o próprio V2 localizar a empresa pelo CNPJ. Incluir pendências sob supervisão cadastral e distinguir as entradas novas. |
| “Faça a triagem completa” | Examinar a seleção, acompanhar as remessas para cadastro do item 6, classificar, organizar no SEI e relatar. Para transição, passagem e uso temporário, incluir a guia de acompanhamento desde o pedido, conforme os itens 3 e 7. Executar os demais módulos conforme o pedido e as autorizações vigentes. |

Se o pedido for de consulta, limitar a atuação ao levantamento. Não converter um pedido de classificação em movimentação, cadastro, criação de documento, ciência ou concessão de acesso. Se o usuário solicitar apenas uma operação específica, respeitar esse limite. Não agendar repetições, enviar mensagens nem reutilizar destinatários ou autorizações de uma rodada pontual.

## 2. Fixar a lista antes de abrir os autos

1. Preferir o SEI Pro. Conferir a unidade **GPO, Gerência de Portos Organizados**, inclusive antes de escrever. Ler todas as páginas pertinentes. Registrar a hora de corte de Brasília, a seleção inicial de NUPs e as pendências anteriores.
2. Cruzar `lido_unidade` e `atribuido` em `sei_resumo_processos`. Conferir a origem e a lista em `sei_listar_processos` e no Controle de Processos. Distinguir leitura pela unidade, leitura pessoal e documento novo. Uma atribuição nula sem unidade resolvida exige conferência. Se houver divergência entre unidades, verificar a linha da GPO e a última remessa. Filtrar o resultado pelo NUP exato, ainda que a busca devolva a caixa inteira.
3. Em consulta de cor ou quantidade, evitar abrir o processo quando a lista for suficiente. Se a análise mudar a identificação de leitura, manter a lista inicial e informar o efeito observado. Não usar “marcar como não lido” para simular o estado original da unidade.
4. Antes de gravar, conferir novamente NUP, IdProcedimento, unidade, responsável e registros existentes. Se outra pessoa assumiu o caso durante a rodada, preservar a atribuição e reavaliar as ações que dependiam da ausência de responsável.

## 3. Identificar o trabalho que cabe à GPO

Ler a peça que motivou a remessa, o pedido e a manifestação acolhida quando pertinente. Verificar anexos decisivos, andamentos posteriores e eventuais processos relacionados. Para simples organização, usar os metadados quando forem suficientes. Respeitar o nível de acesso e as exigências de autorização das ferramentas. Não inferir teor de peça inacessível.

Extrair porto, interessado, área ou contrato, objeto atual, fase, unidade de origem, documento SEI que sustenta a providência, responsável e prazo. Separar o prazo expresso do prazo calculado e indicar o evento inicial. Para dúvidas sobre o tratamento, consultar o RAG GPO Análises, conferir precedentes no SEI e verificar qual versão ou deliberação prevaleceu. A ausência de resultado no RAG não exclui peças dos autos.

| Situação encontrada | Providência |
|---|---|
| Transição, passagem ou uso temporário, inclusive minuta, aditivo ou retorno | Aplicar o fluxo comum e o item 3.1, 3.2 ou 3.3 correspondente. Definir a fase antes de distribuir, atualizar a planilha ou incluir na fila de cadastro. |
| Novo pleito ou consulta | Delimitar o pedido e a análise necessária. Separar pedido principal, cautelar e recurso. |
| Retorno de diligência | Comparar cada quesito com a resposta e os anexos. Identificar o que pode ser resolvido nos autos antes de sugerir nova diligência. |
| Nota técnica concluída | Verificar se há decisão ou peça superveniente, ressalva ou divergência material. Identificar a autoridade competente e propor encaminhamento. |
| Pedido de acesso externo | Conferir requerente, representação, poderes, alcance e registro de concessão. Se o usuário informou que já concedeu, conferir o registro disponível e preparar apenas o despacho solicitado. Não duplicar a concessão nem inventar beneficiário, prazo ou ato. |
| Ciência, cópia ou resposta de outro setor | Identificar eventual obrigação residual. Distinguir ciência sugerida de ciência lançada no SEI. Conferir se há instrumento assinado a cadastrar. |
| Instrumento celebrado, aditivo ou rescisão | Aplicar o exame de elegibilidade do item 6. Separar pedido, autorização, assinatura, publicação e cadastro. |
| Prazo, ordem, cautelar ou órgão de controle | Destacar a urgência comprovada, a providência, a autoridade e o prazo. Preservar o marcador de mérito. |
| Processo administrativo ou de pessoal | Separar das demandas portuárias. Evitar expor dados pessoais em descrições, blocos e relatórios. |

### Fluxo comum aos contratos de transição, passagem e uso temporário

1. **Identificar a demanda atual.** Ler o pedido e a última remessa em cada ingresso ou retorno. Identificar área ou trajeto, empresa, decisão e versão do instrumento. Classificar cada objeto separadamente, inclusive se o NUP contiver contrato antigo e pedido novo. Indicar fase, providência e números SEI que as comprovam.
2. **Separar mérito de cadastro.** Pedido de autorização, minuta, alteração ainda sujeita a decisão e resposta a diligência permanecem com o técnico responsável pela instrução. Indicar se cabe nota técnica ou diligência. Havendo autorização sem instrumento celebrado, acompanhar as condições e a apresentação da via assinada. Em ambas as fases, manter o caso fora do V2 e da fila de supervisão cadastral.
3. **Conferir o primeiro contrato na GPO.** Comparar o instrumento assinado com a decisão final, a minuta examinada e os anexos. Conferir cada condicionante e o momento do cumprimento, ainda que o instrumento chegue por intermédio da fiscalização ou em outro NUP. Se faltar decisão identificável ou prova essencial, buscar nos autos relacionados e apontar a lacuna. Se houver divergência material, indicar o efeito e a correção específica antes de cadastrar. Quando solicitado, registrar o resultado em despacho.
4. **Examinar retornos.** Distinguir nova contratação, aditivo, retificação, transferência, comunicação e mera cópia. Verificar alcance da decisão e exame regional quando aplicável. Para passagem e uso temporário, examinar a autorização de cada nova contratação sem presumir que se admite a mesma sucessão prevista em certas transições. Se a remessa contiver dois pedidos, separar o que exige decisão do registro independente já apto.
5. **Organizar no SEI e na planilha.** Na triagem completa, conferir o marcador verde 78, o bloco do porto e o bloco temático. Aplicar uma tag legível com porto, fase e objeto e repeti-la nas anotações dos dois blocos. Em retorno, preservar informações úteis. Incluir ou atualizar o pedido desde a entrada na guia da modalidade. Evitar duplicidade mesmo se o instrumento chegar sob outro NUP. Preservar o histórico, destacar em azul apenas as células alteradas e reler os registros. Em consulta ou pedido limitado ao SEI, apenas informar eventual providência de planilha.
6. **Distribuir e acompanhar.** Respeitar o item 5. Após a conferência favorável, seguir ao item 6.4 para cadastro e supervisão pela pessoa designada pela GPO conforme o pedido. Distinguir “apto a cadastrar” de “cadastrado e conferido”. Manter em acompanhamento as obrigações posteriores ainda pendentes.

Conferir a redação aplicável da [Resolução ANTAQ nº 127/2025](https://sophia.antaq.gov.br/Terminal/acervo/detalhe/38950), a data dos atos, a poligonal, o regime do porto e a decisão específica. Em portos concedidos, verificar o art. 1º, § 2º, o contrato de concessão e o item 6.3 antes de definir o fluxo.

### 3.1. Transição em porto organizado

| Fase comprovada | Providência da GPO | Tratamento no V2 |
|---|---|---|
| Pedido de autorização para celebrar, inclusive minuta ou resposta a diligência antes da decisão | Direcionar à instrução técnica. Verificar o fundamento da transição, o interesse público, a ocupação, o PDZ, a seleção quando cabível, a habilitação, a licitação definitiva, a minuta e os anexos. Identificar lacunas, separar ajustes prévios à assinatura de impedimentos à autorização e indicar nota técnica ou diligência conforme o caso. | Manter fora do cadastro e da fila de supervisão cadastral. |
| Celebração autorizada, sem instrumento assinado apresentado | Ler o dispositivo da decisão vigente. Registrar condições, prazos, evento inicial e responsável. Acompanhar a apresentação do instrumento e dos anexos exigidos. | Aguardar o instrumento. O acórdão, por si só, não comprova celebração. |
| Primeiro contrato celebrado após autorização | A própria GPO localiza o processo autorizativo e confronta o instrumento assinado com a decisão final, a versão da minuta examinada e os anexos. Verificar as condições na data em que deveriam ter sido cumpridas. Registrar a conclusão do cotejo em despacho, quando solicitado. | Apto ao cadastro somente após a GPO confirmar a aderência. Se houver divergência material ou prova essencial ausente, identificar a correção necessária. |
| Segundo contrato ou posterior encaminhado para registro | Conferir se a autorização originária alcança novas celebrações e em quais condições. Localizar o contrato anterior, a análise regional e o despacho que a acolheu. Verificar a manutenção das condições e eventual questão remetida à GPO. | Seguir ao cadastro se comprovadas a cobertura e a compatibilidade. Se houver alteração relevante, falta de exame necessário ou dúvida sobre o alcance da decisão, separar para análise. |

No primeiro contrato, conferir partes, área e planta, cargas, prazo, remuneração, investimentos, inventário de bens, desocupação e demais pontos determinantes. Para cada condicionante, identificar o comando, a cláusula ou documento que comprova o atendimento, a diferença e sua consequência. Distinguir a decisão final das recomendações técnicas não acolhidas. Se chegar instrumento assinado sem decisão identificada, pesquisar autos relacionados e apontar a lacuna antes de classificá-lo como apto. Não presumir autorização pelo número do contrato ou por remessa da regional.

**Organização e acompanhamento.** Na execução da rotina completa de transição, conferir o marcador verde 78, o bloco 3043 e o bloco do porto. Manter uma tag e repeti-la nas anotações dos dois blocos conforme o item 4. Usar, por exemplo, `[Porto] Pedido de autorização para celebrar contrato de transição | Área | Empresa` ou `[Porto] Conferência do primeiro contrato de transição | Número | Empresa`. Para os subsequentes, indicar a finalidade atual da remessa. Preservar informação anterior útil. O marcador 1814 é específico do acompanhamento na Diretoria. Evitar confundir autorização para celebrar contrato de transição com autorização especial ou autorização de uso.

Na guia **Contratos de Transição**, pesquisar a linha pelo NUP, porto, área e empresa, inclusive em retornos sob outro NUP. Incluir o pedido desde a entrada ou atualizar a linha correspondente. Na fase inicial, identificar a solicitação em análise e o processo de origem. Preencher a deliberação apenas quando proferida e o primeiro cadastro apenas depois de verificado no V2. Preservar o NUP originário, atualizar o último processo cadastrado quando couber e manter o histórico nas observações. Destacar em azul somente as células alteradas, conforme o item 7. Em consulta ou pedido limitado ao SEI, apenas informar a providência de planilha que couber.

### 3.2. Contrato de passagem

Aplicar o fluxo comum e os arts. 27 a 36. Identificar a passagem por área de uso comum ou ocupada por terceiros. Uma menção à passagem em outro processo não basta para abrir um pedido.

| Fase | Providência |
|---|---|
| Autorização para celebrar ou alterar | Instruir o mérito. Conferir requerimento, processo integral e parecer conclusivo da administração do porto. Verificar direito sobre a área associada, equipamentos, operação, memorial e planta KML/KMZ ou formato exigido. Examinar alternativas de trajeto, PDZ, interferência em terceiros, anuência e interveniência quando cabíveis, viabilidade de compartilhar o berço e expansões aprovadas. Avaliar remuneração, duplicidade com tarifas, investimentos, cláusulas e prazo. |
| Autorizado, aguardando contrato | Acompanhar as condições da decisão. Distinguir o envio da cópia à ANTAQ em até 30 dias da celebração (art. 31, § 2º) da comunicação ao poder concedente em até 30 dias da assinatura (art. 36). Não contar da data do acórdão. |
| Primeiro contrato assinado | A GPO confronta a via celebrada e a planta com a decisão, a minuta e os anexos. Verificar intervenientes, trajeto, áreas, berços, cargas, prioridade de atracação quando aplicável, obras, remuneração, início da cobrança e vigência. Confirmada a aderência, seguir ao cadastro como **Contrato de Passagem**. |
| Novo contrato, aditivo ou prorrogação | Reconstruir a cadeia contratual. Se mudar trajeto, área, carga, infraestrutura, remuneração, prazo ou objeto, examinar a necessidade de autorização específica. Distinguir o prazo inicial de até 35 anos das prorrogações sucessivas condicionadas à manutenção do objeto e a investimentos de modernização (art. 32). Se houver decisão pendente, encaminhar ao mérito. Se o aditivo assinado estiver amparado e conferido, vinculá-lo ao original. Tratar transferência de titularidade pelo regime próprio. |

**SEI.** Usar marcador 78, bloco **3084, Contrato de Passagem**, e bloco do porto. Adaptar a tag à fase, por exemplo, `[Porto] Pedido de autorização para celebrar contrato de passagem | Empresa e trajeto` ou `[Porto] Conferência do contrato de passagem | Número e empresa`.

**Planilha.** Na guia **Contratos de Passagem**, localizar a linha por NUP, porto, empresa, contrato e trajeto. Registrar o pedido na entrada, o técnico ou a área quando conhecidos e a fase em observações. Preencher a deliberação quando proferida. Atualizar número e vencimento com o instrumento comprovado. Preservar o vencimento vigente enquanto houver apenas proposta de alteração. Registrar o resultado da conferência e o ID do V2 em observações quando verificado.

### 3.3. Contrato de uso temporário

Aplicar o fluxo comum e os arts. 2º, VI, e 19 a 26. Identificar a movimentação e armazenagem de carga com mercado não consolidado no porto. Distinguir o uso temporário de autorização de uso de área não operacional, transição e autorização especial. A curta duração ou a palavra “temporário” no ofício não define a modalidade.

| Fase | Providência |
|---|---|
| Autorização para celebrar | Instruir o mérito. Conferir a série de cinco anos de todo o porto organizado para cada carga, com fonte, período e lacunas. Se os dados cobrirem apenas o terminal ou parte do período, buscar a série completa e indicar a insuficiência remanescente. Examinar cumulativamente ausência de movimentação regular e média inferior a uma atracação mensal. Verificar PDZ, disponibilidade e publicidade da área, extrato no DOU e no sítio do porto, habilitação, operador, planta, projeto, volumes, tarifas, bens, investimentos, desmobilização e minuta. Havendo mais de um interessado e espaço insuficiente para todos ao mesmo tempo, conferir a seleção simplificada. Examinar impugnações, recursos e decisões. |
| Autorizado, aguardando contrato | Acompanhar a área, a carga e as condições autorizadas. Controlar a apresentação da cópia à ANTAQ em até 30 dias da celebração, inclusive dos aditamentos cabíveis (arts. 22, § 2º, e 25, VII, f). Distinguir decisão, celebração e início da vigência. |
| Primeiro contrato assinado | A GPO confere a via celebrada, a decisão, a minuta e os anexos. Verificar especialmente carga, área, prazo, início e término, tarifas, investimentos e devolução. Confirmada a aderência, seguir ao cadastro como **Contrato de Uso Temporário**. Acompanhar as medidas para licitação aos 24 meses do início ou antes, a pedido do contratado, se verificada a viabilidade. Controlar a entrega dos estudos em 36 meses da celebração (art. 23, §§ 1º e 4º). |
| Novo pedido, aditivo ou tentativa de prorrogação | No regime do art. 23, o prazo máximo é de 48 meses, sem prorrogação, mesmo quando o prazo original for menor. Direcionar o pedido de extensão à análise técnica sem alterar o vencimento no V2. Em nova contratação, reexaminar pressupostos e autorização. Para mudança do tipo de carga, verificar autorização prévia da autoridade portuária e o rito do art. 19, § 5º. Tratar transferência de titularidade pelo regime próprio. Vincular ao original apenas aditivo assinado, admissível e conferido. |

**SEI.** Usar marcador 78, bloco **3335, Contrato de Uso Temporário**, e bloco do porto. Adaptar a tag à fase, por exemplo, `[Porto] Pedido de autorização para celebrar contrato de uso temporário | Área, carga e empresa` ou `[Porto] Conferência do contrato de uso temporário | Número e empresa`. Reservar o bloco 4920 aos termos de autorização de uso.

**Planilha.** Na guia **Uso Temporário**, pesquisar por NUP, porto, empresa, área e carga. Registrar o pedido na entrada, preservar o processo de origem e anotar retornos e prazos em observações. Completar o ato quando proferido. Preencher o primeiro contrato cadastrado somente após confirmação no V2. Preservar esse registro quando houver aditivo.

## 4. Aplicar marcador, tag e blocos

Conferir o catálogo ativo da GPO. Escolher pelo objeto efetivo e pelos casos semelhantes, pois o tipo de autuação pode ser genérico. Usar os números abaixo como referências verificadas em 20/12/2026. Confirmar nomes e disponibilidade na rodada.

| Matéria | Marcador da GPO | Bloco temático de referência |
|---|---|---|
| Licitação de área ou acesso aquaviário | 83, preto, Licitação e outras demandas | 3039, Licitações de áreas e de acessos aquaviários portuários |
| Passagem, transição ou uso temporário | 78, verde | 3084, passagem · 3043, transição · 3335, uso temporário |
| Reequilíbrio ou EVTEA | 69, ciano | 3087, reequilíbrios · 3443, EVTEAs |
| Projeto executivo | 74, rosa | 3286, projetos executivos |
| Autorização especial | 2250, bege | 30299, pedidos de autorização especial |
| Cessão de uso ou autorização de uso | 2239, verde Amazonas, para contratos não operacionais | 5386, cessão onerosa · 3482, cessão não onerosa · 4920, autorização de uso |
| Cautelares administrativas e denúncias | 2238, laranja | Pesquisar pelo objeto e pelo porto |
| Fala.BR ou pedido de acesso externo | 72, cinza | 3040 |
| Outros órgãos e PFA | 73, roxo | 3751, TCU · 3306, PFA · 3934, Ministério Público |
| REIDI ou debêntures | 80, azul | 3242, REIDI · 10185, debêntures |
| Garantias contratuais | Verificar a matéria de origem e precedentes da GPO | 30697, seguros e garantias contratuais |
| Recurso de reconsideração | Conferir o marcador da matéria de origem | Localizar o bloco correspondente à matéria, com identificação do ato recorrido |
| Instalações sob o regime de direito privado | 82, amarelo | Conferir o fluxo do item 6.3 para portos concedidos |
| Demanda administrativa não finalística | 71, branco | 6503, comunicações internas e demandas administrativas, quando aplicável |
| Acompanhamento de transição na Diretoria | 1814, verde água | Conferir a etapa e o bloco de transição aplicável |
| Urgência comprovada | 70, vermelho | Conferir se cabe o bloco 25756, controle de prazos |

Distinguir a cor vermelha de processo ainda não recebido do marcador vermelho de urgência. Verificar o motivo da urgência antes de aplicar o marcador 70.

Usar uma tag na descrição do marcador, com o porto primeiro e o assunto depois. Incluir empresa, área, contrato ou ato quando distinguir o caso. Seguir o padrão dos exemplos abaixo.

- `[Porto] Licitação de arrendamento | Área`
- `[Porto] Contrato de passagem | Empresa e trajeto`
- `[Porto] Recurso de reconsideração | Ato recorrido | Empresa`

Ler a descrição atual antes de reaplicar o marcador. Conservar a tag adequada e completar o que faltar, preservando informações úteis. Manter marcadores independentes. Para casos sem porto, identificar o assunto sem inventar localização.

1. Localizar o bloco do porto e o bloco temático pertinente. Usar somente os que se aplicarem. O marcador 83 também atende outras demandas e, isoladamente, não justifica o bloco 3039. Uma referência incidental a EVTEA não justifica cadastrar o processo como estudo autônomo.
2. Se o SEI Pro não listar o catálogo, consultar **Blocos > Internos** no navegador. Conferir todas as páginas. Usar blocos internos existentes e distinguir blocos de assinatura e de reunião.
3. Localizar o NUP em cada bloco. Incluir apenas os vínculos ausentes com o IdProcedimento correto. Repetir a tag nas **Anotações da linha do processo** em cada bloco. Preservar conteúdo adicional preexistente. Evitar post-it avulso para reproduzir a tag.
4. Reler a descrição do marcador e as linhas de cada bloco. Se a operação indicar sucesso com a anotação vazia, abrir **Processos/Documentos do Bloco > linha do NUP > Anotações** no navegador. Preencher o campo, salvar e confirmar o texto na linha exata. Retomar apenas a etapa faltante.

## 5. Distribuir e preparar minutas

Resolver a pessoa indicada pelo nome e login da GPO. Em pedidos como “coloque na minha carga”, confirmar o usuário autenticado. Atribuir somente no escopo indicado ou no fluxo de supervisão autorizado. Preservar o responsável existente na ausência de ordem para redistribuir. Confirmar a carga na GPO. Não generalizar uma atribuição pontual como regra de distribuição de licitações. Identificar no contexto da unidade quem exerce a supervisão cadastral. Se houver dúvida, manter a atribuição atual e sinalizar a pendência.

Quando houver pedido de minuta, pesquisar documentos já existentes e preservar os úteis. Distinguir elaboração em conversa de criação no SEI. Conferir modelo vigente, tipo, acesso, NUP, teor e número SEI após criar. Preparar despacho breve de registro, de acesso ou de encaminhamento quando cabível. Em despacho à SOG, explicitar a posição da Gerência, ressalvas e providência, sem reproduzir toda a nota técnica. Reservar ofício para diligência ou comunicação efetivamente necessária. Indicar análise técnica específica se o mérito depender de instrução adicional.

Manter minutas sem assinatura e processo aberto na GPO. Exigir pedido próprio para assinatura, expedição, tramitação, encerramento, ciência, concessão de acesso e demais atos autônomos. Não generalizar uma autorização concedida para outro NUP.

## 6. Acompanhar os instrumentos encaminhados para cadastro

### 6.1. Identificar a remessa e manter o acompanhamento

Em toda triagem geral ou completa, apresentar também os contratos recebidos para cadastro e as pendências do fluxo. Separar a lista de entradas vermelhas sem atribuição da lista de instrumentos em acompanhamento. Respeitar recortes expressos, como “só os vermelhos”, um único NUP ou determinada carga.

1. Levantar os encaminhamentos das Unidades Regionais, Gerências Regionais e SFC. Incluir remessa via SOG. Verificar também arrendamentos remetidos pela autoridade portuária, DDCP ou SOG. Buscar pela origem e pelo conteúdo, inclusive quando a remessa mencionar apenas ciência, conhecimento ou providências cabíveis.
2. Conferir o histórico, o despacho da origem, a manifestação acolhida e o instrumento identificado. Localizar o comando de cadastro mesmo quando estiver apenas na conclusão da nota técnica. Aceitar análise conclusiva no próprio despacho. Identificar separadamente remessa para análise, diligência, fiscalização, consulta e comunicação de rescisão sem instrução concluída.
3. Registrar uma linha por NUP, instrumento e versão. Indicar último ingresso na GPO, origem efetiva, intermediária, porto, empresa, número, natureza, SEI do instrumento e da análise, responsável, pendência e próxima providência. Distinguir a data da remessa, o recebimento e a conclusão. Acompanhar contratos já lidos, atribuídos ou com vigência encerrada. Incluir a carga da pessoa responsável pela supervisão cadastral e pendências previamente identificadas, sem restringir a busca a essa carga.
4. Retomar pelo último resultado confirmado no relatório anterior e conferir a situação atual no SEI e no V2. Em nova remessa do mesmo NUP, procurar novo termo, correção ou questão residual. Distinguir cadastro anterior de instrumento novo. Se a lista anterior estiver indisponível, reconstruir a cobertura possível e indicar o limite.

### 6.2. Distinguir a providência de cada modalidade

Consultar os despachos da SOG e da SFC de 2018 sobre o fluxo regional como referências históricas. Conferir eventuais orientações posteriores e o encaminhamento do caso. Não transportar automaticamente as normas materiais citadas em 2018 para o caso atual.

| Modalidade | Exame antes do registro |
|---|---|
| Arrendamento e aditivos | A GPO faz o confronto direto entre o termo e a decisão, inclusive em remessa para conhecimento. Dispensar parecer regional prévio nesse fluxo. Confrontar cláusulas, valores, data-base, índice, prazos, condições, publicações e obrigações de outros autos. Verificar se resta apenas cadastrar a nova versão do contrato original. |
| Contrato de transição | Aplicar o item 3.1. Exigir a conferência da GPO para o primeiro instrumento celebrado e verificar a análise regional nos subsequentes. Manter o pedido de autorização e a espera pela assinatura fora da fila de cadastro. |
| Contrato de passagem | Aplicar o item 3.2. Conferir autorização, trajeto, intervenientes e condições. Distinguir alteração pretendida de aditivo já assinado e apto ao registro. |
| Contrato de uso temporário | Aplicar o item 3.3. Verificar carga, área, prazo e decisão. Separar a nova contratação, a mudança de carga e o pleito de prorrogação do registro documental. |
| Cessão onerosa ou não onerosa de área não operacional | Conferir o regime aplicável, a análise da regional, a finalidade, o caráter gratuito ou oneroso, a comunicação e a vigência. Preservar condições como extinção por conclusão antecipada das atividades. A recomendação pode constar em despacho remetido à SOG. |
| Autorização de uso | Identificar o autorizatário do termo, área, finalidade, início e fim do uso, contraprestação, dias de utilização e devolução. Separar uso, desmobilização e pagamento. No V2 usar Autorização de Uso, sem confundir com contrato de uso temporário. Conferir cadastro mesmo após o evento. |
| Regime de Direito Privado | Identificar a concessionária, a contraparte, o contrato de concessão e o enquadramento reconhecido pela regional. Aplicar o item 6.3. A denominação “cessão” e a onerosidade, isoladamente, não determinam a modalidade. |
| Outras modalidades ou encerramentos | Localizar o exame de origem e a providência expressamente indicada. Distinguir nova contratação, aditivo, rescisão, alteração e simples ciência. Registrar pendência se faltar conclusão necessária ou se houver matéria a decidir. |

Separar ressalvas formais que a autoridade competente considerou não impeditivas de divergências que comprometem a identificação das partes, a obrigação ou os campos essenciais. Indicar a fonte de cada data e a limitação da cópia. Se admitida data de assinatura disponível como referência cadastral, dizê-lo expressamente. Não atestar a assinatura de todos nem inferir a tempestividade a partir de assinatura parcial. Evitar nova diligência sobre falha já tratada sem identificar uma razão material.

### 6.3. Tratar especificamente os instrumentos privados

Em porto concedido, conferir se o termo se enquadra no regime privado à luz do contrato de concessão, da análise regional e da manifestação que a acolheu. Identificar se a remessa à GPO se limita ao registro cadastral.

- Confirmar a modalidade **Regime de Direito Privado** no V2. Preservar o título do instrumento. Informar separadamente se a utilização é operacional ou não operacional, a partir do objeto.
- Para instrumentos privados de Vitória, verificar a equivalência com os precedentes da GPO de cessão provisória antes de aplicar o padrão a seguir. Selecionar **Não Publicar**, vincular o NUP e a referência SEI, manter o instrumento no SEI e dispensar a cópia no V2. Em Observações, indicar que o instrumento permanece no processo em razão do regime privado e informar NUP e número SEI. Considerar a ausência do PDF regular nesse fluxo. Para outros regimes ou orientações específicas, verificar o padrão aplicável.
- Tratar o nível de acesso do SEI e a opção de publicação do V2 como atributos independentes. Não inferir a opção do V2 a partir do acesso no SEI. A existência de PDF no V2 com a opção Publicar e de peça restrita no SEI, por si só, não constitui pendência. Respeitar as autorizações próprias de cada sistema.
- Na rotina de Vitória, conferir o marcador 82 e os blocos internos 3109 e 22538. Conferir o precedente antes de estender o bloco 22538 a outro caso. A classificação privada decorre do regime do negócio.
- Após verificar a gravação, usar despacho breve. Identificar o termo, regime, empresa e porto no assunto. Registrar a inserção dos dados para fins meramente cadastrais e propor arquivamento se a providência estiver esgotada. Evitar renovar o exame regional ou atribuir autorização à GPO.

### 6.4. Verificar o V2 e acompanhar até a conclusão

**Condição obrigatória para qualquer cadastro no V2.** Aplicar a todas as modalidades, inclusive instrumentos privados, aditivos e novas versões. Não presumir que o vínculo da empresa poderá ser corrigido após a gravação. Manter a regra até nova orientação.

* Antes de preparar a inclusão de cada instrumento, extrair do documento o CNPJ completo da contratada e, quando aplicável, o da instalação. Preservar zeros à esquerda e distinguir matriz e filial. Consultar cada CNPJ no próprio V2 com `arrendamento_consultar_cnpj` ou pela busca automática do respectivo campo na tela. Aguardar o fim da busca. Prosseguir somente se o sistema localizar a empresa e a razão social retornada corresponder à parte do instrumento em cada campo. A pesquisa de contratos, os dados herdados de versão anterior e as consultas externas não substituem essa verificação.
* Se o V2 não localizar o CNPJ, **não gravar o instrumento, nem parcialmente**. Não criar a empresa, digitar a razão social manualmente, substituir o CNPJ por outro ou deixar o vínculo para depois. Informar no relatório “Cadastro pendente por CNPJ não localizado no V2”, com NUP, instrumento, empresa e CNPJ consultado.
* Se faltar o CNPJ nos autos, a consulta falhar ou o resultado for inconclusivo ou divergente, suspender igualmente a inclusão e apontar a causa exata. Em qualquer desses casos, manter o item pendente, sem emitir despacho de cadastro realizado. Prosseguir com os demais instrumentos independentes. Ao retomar, consultar novamente o CNPJ no V2.

1. Consultar sessão, ambiente e perfil. Pesquisar o instrumento pelo número com variações de pontuação, porto, empresa e CNPJ, incluindo encerrados. Localizar a sequência do original e aditivos. Abrir a versão correta e verificar o vínculo ao NUP. Um cadastro na versão anterior não resolve a entrada de novo aditivo.
2. Conferir contrato, tipo de outorga, tipo operacional, parte e instalação, datas, prazo, identificação da área, operação, valores, vínculos, observações e documentos previstos para a modalidade. Conferir a cláusula do instrumento quando a análise trouxer datas conflitantes. Distinguir data do texto, assinatura, operação e vigência. Identificar eventual convenção de preenchimento do campo de ato. O rótulo “Acórdão” associado a número SEI de instrumento, por si, não demonstra decisão autorizativa.
3. Em acompanhamento, informar o estado sem gravar. Na execução de cadastro abrangida pelo pedido, ler o instrumento até a última página e aplicar a verificação obrigatória de CNPJ acima. Só após o retorno positivo, conferir o vínculo da empresa e os campos herdados na prévia da operação apropriada. Observar as confirmações exigidas e evitar duplicidade. Reabrir o registro e verificar ID, versão, contrato pai, processos, anexos aplicáveis e observações. Se houver lacuna contratual ou divergência material, indicar o campo, a fonte e sua consequência e prosseguir nos itens independentes.
4. Distinguir os estados do **V2** (a conferir, não localizado, incompleto, cadastrado e conferido) e do **SEI** (instrução, minuta, supervisão, assinatura, concluído na GPO). Para registro existente, verificar despacho efetivamente assinado e última movimentação, mesmo se restar minuta antiga. Evitar recriar registro ou despacho já concluído. Se o V2 estiver indisponível, informar o que o despacho atesta e o que resta conferir.
5. No fluxo completo, depois de conferir o V2, aproveitar a minuta adequada ou preparar despacho sem assinatura. Em arrendamentos, registrar o resultado do confronto. Em cessões e autorizações, mencionar o exame regional, o objeto e as ressalvas pertinentes. Para os privados, seguir o item 6.3. Manter o processo aberto para supervisão da pessoa designada pela GPO, ressalvada indicação específica ou atribuição superveniente. Reservar a assinatura à autoridade competente após revisão.
6. No relatório, separar novos, já cadastrados, pendentes de instrução, pendentes de cadastro, em revisão e concluídos. Indicar próxima ação e responsável. Só retirar da lista de acompanhamento quando conferidos o registro aplicável, o despacho assinado e a conclusão na GPO ou outra destinação final comprovada. A perda da cor vermelha, a atribuição e a minuta isoladamente não encerram o acompanhamento.

### 6.5. Seis exemplos de classificação

| Remessa | Providência |
|---|---|
| Aditivo de arrendamento remetido pela área de concessões | Conferir o aditivo com a decisão e localizar a versão correta do original. |
| Termo de cessão provisória em regime privado com divergência sobre a vigência | Conferir a data na cláusula do termo e aplicar o item 6.3. |
| Cessão não onerosa com término antecipado previsto | Registrar a data limite e a condição de encerramento anterior. |
| Autorização de uso com minuta e despacho assinado | Conferir a autorizatária no termo e identificar o despacho efetivamente assinado. |
| Autorização de uso com datas de assinatura incompletas | Identificar a referência cadastral admitida e explicitar a limitação da cópia. |
| Autorização de uso cujo evento já ocorreu | Conferir o cadastro e verificar se o exame regional resolveu as ressalvas formais. |

## 7. Atualizar o acompanhamento na rotina completa ou quando solicitado

Usar a planilha original **Acompanhamento - Processos.xlsx** da GPO no SharePoint. Confirmar o arquivo e os cabeçalhos atuais. Pesquisar inclusive linhas filtradas e preservar a visualização compartilhada. Distinguir pedidos do mesmo NUP por porto, contrato, interessado, objeto e, em recurso, recorrente e ato recorrido. Preservar o histórico, a ordenação, as fórmulas e as validações. Aplicar fundo azul apenas às células cujo conteúdo mudar, inclusive em linhas novas. Na ausência de padrão, usar `#BDD7EE`. Conferir valores e cores depois de salvar.

| Guia | Conteúdo essencial |
|---|---|
| Reequilíbrios | Conferir B, C, D, G e H. Atualizar J, situação efetiva, K, ano de conclusão comprovado da GPO, L, deliberações e AE, histórico datado. |
| Contratos de Transição | Seguir o item 3.1 desde o pedido. Conferir A e B, porto e empresa, C a E, tipo, número e data do ato, F, situação, G, primeiro contrato cadastrado, H e I, processo originário e último processo cadastrado, J, observações. |
| Contratos de Passagem | Seguir o item 3.2 desde a entrada. A e B, porto e empresa. C e D, contrato e processo. E, vencimento do último instrumento. F, técnico ou área. G, deliberação. H, observações. |
| Uso Temporário | Seguir o item 3.3 desde a entrada. A e B, porto e empresa. C a E, tipo, número e data do ato. F, primeiro contrato cadastrado. G, processo. H, observações. |
| Recurso de Reconsideração | NUP principal, porto, contrato, vencimento, protocolo, arrendatário, tipo, técnico, situação e deliberação. |

Se a rodada incluir o DOU, consultar na Imprensa Nacional as edições ordinárias, extras, suplementos e retificações do intervalo. Registrar edição, seção, página e corte. Ler o dispositivo, conferir o SEI do ato, identificar o alcance de cada item e a providência residual. Distinguir publicação, ciência e evento inicial de prazo. Manter números e datas não comprovados em aberto.

## 8. Entregar e retomar

Para um NUP, informar o link conferido, o objeto, o responsável e os registros verificados. Para lotes, começar pelo resultado e pelas pendências urgentes. Organizar a síntese em **Resultado da rodada**, **Processos e providências**, **Pendências** e **Cobertura da consulta**. Para relatório em arquivo, seguir o modelo visual Modelo_Relatorio_Acompanhamento_GPO.html quando disponível. Apresentar tabela por NUP, com porto e objeto, peça SEI determinante, situação, ação confirmada, próxima providência, responsável e prazo. Separar itens novos, preexistentes, fora do escopo e pendentes. Indicar horário e cobertura, inclusive falhas e consultas parciais. Distinguir “zero encontrados” de “não verificado”.

Em falha de sessão, acesso, prazo incerto, anotação vazia ou gravação parcial, registrar NUP, etapa concluída e ação que falta. Continuar os demais casos. Ao retomar, reler o estado atual antes de repetir qualquer gravação.

## Índice de blocos internos por porto

Números consultados na GPO em 20/12/2026. Conferir a identificação vigente no SEI antes da inclusão. Para portos ausentes da relação, pesquisar os blocos internos da unidade pelo nome.

| Porto | Bloco | Porto | Bloco |
|---|---:|---|---:|
| Angra dos Reis | 6255 | Manaus | 3305 |
| Antonina | 3130 | Natal | 19925 |
| Aratu | 3127 | Niterói | 3131 |
| Areia Branca | 21808 | Paranaguá | 3119 |
| Barra do Riacho | 20918 | Pelotas | 5791 |
| Belém | 3126 | Porto Alegre | 4134 |
| Cabedelo | 3125 | Porto Velho | 3118 |
| Estrela | 5629 | Recife | 3117 |
| Forno | 16989 | Rio de Janeiro | 3116 |
| Fortaleza (Mucuripe) | 4296 | Rio Grande | 3115 |
| Ilhéus | 7028 | Salvador | 3114 |
| Imbituba | 3124 | Santana | 3128 |
| Itaguaí | 3123 | Santarém | 3113 |
| Itajaí | 4779 | Santos | 3112 |
| Itaqui | 3122 | São Francisco do Sul | 3111 |
| Ladário | 11879 | São Sebastião | 3132 |
| Laguna | 22502 | Suape | 3110 |
| Maceió | 3120 | Vila do Conde | 5215 |
| | | Vitória | 3109 |
