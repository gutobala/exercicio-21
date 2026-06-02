# Relatório — Assistente 1 · v1 (pesquisa inicial)

- **Ferramenta:** ChatGPT 5.5 (Deep Research)
- **Data:** 2026-06-02
- **Prompt usado:** ver `A_meta_prompt.md`
- **Link da conversa:** https://chatgpt.com/share/6a1e3f38-0d78-83e9-b528-cc32853085f7

---

# Jornada do cidadão no atendimento ao Seguro-Desemprego pela URA da Caixa

## Resumo executivo

A evidência pública disponível em 2026 descreve com boa precisão a **porta de entrada digital** do seguro-desemprego e o **fluxo normativo de habilitação, recurso e pagamento**, mas **não detalha publicamente a arquitetura da URA da Caixa**, seus modelos de IA, regras de roteamento telefônico, fornecedores, SLAs, taxonomia de intents ou desenho de fila. Por isso, este relatório separa o que é **fato comprovado**, o que é **evidência indireta** e o que é **inferência operacional**.

No caminho oficialmente comprovado, o trabalhador formal solicita o benefício por **web** ou **Carteira de Trabalho Digital**, autentica-se com conta gov.br, tem seus requisitos avaliados automaticamente pelo **sistema seguro-desemprego** com base em dados vindos de **CNIS, FGTS, GFIP e eSocial**, acompanha o andamento digitalmente e recebe, preferencialmente, por depósito em conta. Esse é o núcleo do cenário de **resolução remota** hoje observável nas fontes oficiais.

Também há um caminho comprovado de **resolução parcial remota**: quando a parcela não é liberada, o trabalhador pode, em muitos casos, cadastrar **recurso administrativo** no portal/aplicativo, anexar documentos e acompanhar a análise sem ir ao posto; o julgamento do recurso cabe à **Secretaria de Trabalho** em instância única.

Ao mesmo tempo, as próprias fontes oficiais preservam diversos gatilhos de **encaminhamento presencial**, o que mostra que a meta estratégica de **100% de resolução remota** ainda não foi atingida no desenho público atual. Os gatilhos mais claros são: **impossibilidade de uso das plataformas digitais**, **ausência de internet**, **divergência de dados no requerimento**, alguns casos em que **“a solução digital orientará o comparecimento”**, e, em certas orientações oficiais, o caso do **empregado doméstico**.

Há ainda forte evidência de que a automação pública hoje comprovada é, sobretudo, **automação baseada em regras e integração de bases**, e não IA conversacional comprovada em fonte pública. A Resolução CODEFAT nº 957/2022 fala expressamente em aferição **automática** dos critérios pelo sistema seguro-desemprego a partir de bases administrativas; não encontrei, nas fontes públicas consultadas, comprovação direta de uso de **LLM, NLP, reconhecimento de voz, classificador de intenção ou analytics de voz** especificamente no atendimento do seguro-desemprego da Caixa.

Um achado prático importante é a **inconsistência documental entre canais oficiais**. A página atual do serviço prioriza **Portal de Serviços + Carteira de Trabalho Digital + e-mail das SRT + telefone 158 + telefone da agência do trabalho**, enquanto a FAQ de seguro-desemprego ainda fala em **SINE-Fácil** e afirma que o empregado doméstico só pode solicitar presencialmente; já a própria página do serviço recomenda um serviço relacionado para **“solicitar seguro-desemprego empregado doméstico”**. Essa descoordenação de conteúdo é, por si só, uma fricção relevante.

Do ponto de vista de desenho de jornada, o maior gargalo não é apenas “ter um canal digital”, mas sim **resolver exceções remotamente**. Hoje, o desenho público já digitaliza o caso padrão; o que continua levando o cidadão ao físico são exceções de **identidade**, **qualidade cadastral**, **interpretação de regras**, **submissão de prova**, **integração entre bases** e **fallback de pagamento**.

Para a meta de 100% remoto, as melhorias mais críticas são: **governança única de conteúdo e canal**, **pré-validação de dados antes do protocolo**, **tratamento remoto das divergências cadastrais**, **resolução assistida por voz/humano sem ida ao posto**, **comunicação proativa de pendências**, **recuperação simplificada de acesso gov.br** e **eliminação progressiva dos pontos de saque/encaminhamento físico como última milha obrigatória**. Essas recomendações decorrem diretamente das fricções explicitadas nas normas e páginas oficiais.

A tabela principal abaixo, portanto, foi construída com três níveis de confiança: **fato comprovado** quando o ator ou sistema é explicitamente citado em fonte oficial; **evidência indireta** quando o ator aparece como canal, link ou instância correlata sem descrição funcional completa; e **inferido** quando a presença do ator é operacionalmente plausível no atendimento telefônico, mas sem prova pública direta da arquitetura da URA.

## Metodologia e fontes consultadas

A pesquisa priorizou **fontes oficiais brasileiras**: páginas do serviço “Solicitar o Seguro-Desemprego” no gov.br; página temática do MTE sobre seguro-desemprego; FAQ oficial; páginas do **Sine**, da **Casa do Trabalhador** e de **Gestão e Padronização da Rede Sine**; e a **Resolução CODEFAT nº 957/2022**, que é a peça normativa mais importante para concessão, processamento, recurso e pagamento. Também foram usados elementos oficiais de governança e transparência, como a página do MTE que lista **Painel de Informações do Seguro-Desemprego**, **Sineatende**, **Ouvidoria** e conexões com o **Fala.BR/CGU**.

O critério analítico foi o seguinte:
**fato comprovado** = ator, canal, sistema ou regra explicitamente nomeado em fonte oficial;
**evidência indireta** = ator listado como link, canal ou instância correlata, mas sem descrição funcional suficiente para afirmar sua operação detalhada;
**inferido** = ator necessário para explicar a operação telefônica/omnichannel descrita no problema, porém sem documentação pública específica da arquitetura no corpus localizado. Esse tratamento foi necessário porque as fontes oficiais descrevem com clareza a **camada transacional e normativa**, mas não a **camada interna de telefonia/IA da Caixa**.

O relatório foi organizado em quatro camadas, como solicitado: **jornada do cidadão**, **arquitetura de atores**, **pontos de decisão/transferência** e **fricções/oportunidades**. Como a tabela exigida só admite `humano/IA`, usei **“IA” como guarda-chuva para atores não humanos/sistêmicos**, inclusive automações baseadas em regras, integrações, portais e instrumentos digitais.

## Jornada do cidadão

As perguntas que mais aparecem nas páginas oficiais revelam os **motivos de busca** mais prováveis do cidadão: saber se tem direito, qual é o prazo, onde solicitar, por que as parcelas não foram liberadas, como revisar a decisão, como anexar documentos, como proceder quando não consegue criar a conta ou quando há divergência de dados, e como receber as parcelas. Isso permite reconstruir a jornada “antes do atendimento” com alto grau de confiança.

```mermaid
flowchart LR
A[Antes<br/>Demissão, dúvida, busca por canal] --> B[Durante<br/>Solicitação digital ou contato telefônico]
B --> C{Dados consistentes?}
C -->|Sim| D[Deferimento e acompanhamento digital]
C -->|Não| E[Exigência, recurso ou correção]
E --> F{Exceção tratável remotamente?}
F -->|Sim| G[Resolução parcial remota]
F -->|Não| H[Encaminhamento presencial]
D --> I[Pagamento em conta]
I --> J[Resolução remota]
G --> K[Dependência de análise posterior]
H --> L[SRT / SINE / agência / CAIXA]
```

### Antes do atendimento

| fase | ações do cidadão | pensamentos prováveis | sentimentos prováveis | pontos de contato | pontos de decisão/transferência |
|---|---|---|---|---|---|
| antes | recebe a demissão, obtém o requerimento com o empregador, busca saber se tem direito, prazo e canal de solicitação | “Tenho direito?”, “Preciso ir a algum lugar?”, “Consigo resolver pelo celular?” | ansiedade, urgência financeira, insegurança | empregador; gov.br; páginas do MTE; FAQ; telefone 158; e-mail da SRT; telefone da agência do trabalho | decide entre digital, telefone ou presencial conforme acesso, confiança digital e urgência. |

### Durante o atendimento

| fase | ações do cidadão | pensamentos prováveis | sentimentos prováveis | pontos de contato | pontos de decisão/transferência |
|---|---|---|---|---|---|
| durante | autentica-se com gov.br, solicita o benefício via web/app, informa o número do requerimento, acompanha o status, consulta notificações, eventualmente cadastra recurso com anexos | “Meu pedido entrou?”, “Por que a parcela não liberou?”, “Que documento falta?”, “Preciso me deslocar?” | expectativa, alívio quando deferido, frustração quando há óbice | Portal de Serviços MTE; Carteira de Trabalho Digital; sistema seguro-desemprego; telefone 158; FAQ; canais presenciais de exceção | se os dados fecham, há deferimento automático; se há inconsistência, o sistema gera impedimento/notificação, abre espaço para recurso ou orienta comparecimento. |

### Depois do atendimento

| fase | ações do cidadão | pensamentos prováveis | sentimentos prováveis | pontos de contato | pontos de decisão/transferência |
|---|---|---|---|---|---|
| depois | acompanha liberação das parcelas, verifica conta/CAIXA/poupança social digital, saca ou recebe crédito, pode registrar reclamação, sugestão ou denúncia | “O dinheiro caiu onde?”, “Por que foi para a CAIXA e não para meu banco?”, “Se eu discordar, onde reclamo?” | alívio quando recebe; irritação quando precisa sacar fisicamente ou abrir nova tratativa | gov.br; Carteira de Trabalho Digital; conta bancária; poupança CAIXA; poupança social digital; Cartão Cidadão; agências/lotéricas; Fala.BR/CGU | em caso de sucesso, a jornada termina remotamente; em caso de falha de crédito, segue para saque físico/orientação na CAIXA; em caso de insatisfação, segue para ouvidoria. |

O principal **ponto de decisão estrutural** está entre a **habilitação automática** e a **quebra por inconsistência**. A Resolução CODEFAT afirma que os critérios são aferidos automaticamente a partir das bases administrativas e assegura revisão por recurso quando a inconsistência impede a habilitação; ao mesmo tempo, a FAQ oficial reconhece casos em que a própria solução digital orienta o cidadão a comparecer fisicamente. Isso indica que o verdadeiro “abismo da jornada” está no tratamento de exceções, e não no protocolo inicial.

## Arquitetura de atores

Na coluna `tipo (humano/IA)`, **“IA”** foi usado como rótulo operacional para qualquer ator não humano ou sistêmico, inclusive automações baseadas em regras, porque o esquema pedido da tabela é binário.

| ator | tipo (humano/IA) | papel na jornada | ponto de entrada | ponto de saída | evidência/fonte |
|---|---|---|---|---|---|
| cidadão trabalhador requerente | humano | inicia a demanda, autentica-se, solicita, acompanha, recorre e recebe o benefício | demissão e busca de orientação | deferimento, recurso, recebimento ou encaminhamento presencial | **Fato comprovado** — a página oficial descreve o trabalhador como usuário do serviço e a FAQ organiza toda a jornada a partir de suas dúvidas. |
| empregador | humano | entrega o requerimento ao trabalhador e alimenta bases usadas na habilitação automática | desligamento e emissão do requerimento | após envio dos dados às bases oficiais | **Fato comprovado** — o requerimento é recebido do empregador; os critérios são aferidos automaticamente com informações prestadas pelos empregadores. |
| portal gov.br e conta gov.br | IA | autenticação e acesso ao serviço digital | login do cidadão | autenticação concluída ou falha de acesso | **Fato comprovado** — a Resolução exige cadastro no portal gov.br; a página do serviço exige conta Bronze, Prata ou Ouro. |
| Portal de Serviços do MTE / servicos.mte.gov.br | IA | canal web para solicitar e acompanhar o benefício | acesso via navegador | protocolo e consulta de status | **Fato comprovado** — o serviço oficial lista o portal como canal de prestação e acompanhamento. |
| aplicativo Carteira de Trabalho Digital | IA | canal móvel para solicitar e acompanhar o benefício | acesso pelo celular | protocolo, acompanhamento e notificações | **Fato comprovado** — a Resolução e a página do serviço citam expressamente a Carteira de Trabalho Digital. |
| sistema seguro-desemprego | IA | motor transacional de habilitação, notificação, impedimento e revisão | recebimento do requerimento digital ou presencial | deferimento, indeferimento, exigência, suspensão ou cancelamento | **Fato comprovado** — a Resolução menciona o “sistema seguro-desemprego” na aferição automática e nas notificações. |
| CNIS | IA | base consultada para aferição automática dos requisitos | consulta automática pelo sistema | retorno de dados para decisão | **Fato comprovado** — explicitamente listado no art. 4º da Resolução CODEFAT nº 957/2022. |
| Guia de Recolhimento do FGTS | IA | base/documento consultado para aferição automática | consulta automática pelo sistema | retorno de dados para decisão | **Fato comprovado** — explicitamente listado no art. 4º da Resolução CODEFAT nº 957/2022. |
| GFIP | IA | base/documento consultado para aferição automática | consulta automática pelo sistema | retorno de dados para decisão | **Fato comprovado** — explicitamente listado no art. 4º da Resolução CODEFAT nº 957/2022. |
| eSocial | IA | base de vínculos e obrigações trabalhistas usada na habilitação | consulta automática pelo sistema | retorno de dados para decisão | **Fato comprovado** — explicitamente listado no art. 4º da Resolução CODEFAT nº 957/2022. |
| documentos judiciais e interface com AGU/Poder Judiciário | humano | tratam exceções quando a comprovação depende de decisão judicial ou documento executivo | inconsistência ou disputa sobre vínculo/dados | comprovação excepcional aceita ou negada | **Fato comprovado** — a Resolução admite documento judicial e referência a atesto do órgão jurídico competente da AGU. |
| central 158 e teleatendimento oficial | humano | orientação, dúvidas, reclamações e, em algumas orientações, agendamento para presencial | dúvida do cidadão por telefone | orientação, agendamento ou redirecionamento | **Fato comprovado** — o serviço oficial informa “Telefone 158” e “teleatendimento”; a FAQ vincula o 158 ao agendamento presencial. |
| e-mails corporativos das Superintendências Regionais do Trabalho | IA | canal assíncrono oficial de contato | envio de e-mail pelo cidadão | resposta/orientação da SRT | **Fato comprovado** — a página do serviço lista e-mails corporativos das SRT como canal de prestação. |
| telefone da agência do trabalho estadual | humano | canal telefônico complementar ao 158 | contato com agência estadual | orientação local | **Fato comprovado** — a página do serviço lista o telefone de agência do trabalho do estado como canal. |
| Superintendências Regionais do Trabalho | humano | atendimento presencial de fallback, inclusive em impossibilidade digital e em recursos | impossibilidade de uso do digital, empregado doméstico em certas orientações, recurso, correção | habilitação, orientação, recebimento de documentos ou decisão | **Fato comprovado** — citadas na Resolução e na FAQ como canal presencial. |
| postos SINE / unidades conveniadas | humano | habilitação, correção de divergências, recurso e atendimento de quem não tem internet | sem internet, divergência de dados, atendimento presencial | protocolo/correção/orientação | **Fato comprovado** — a FAQ e as páginas do Sine citam habilitação ao seguro-desemprego e atendimento nessas unidades. |
| Casa do Trabalhador | humano | ponto físico integrado para serviços de trabalho, inclusive requerer o benefício | busca presencial por serviços de trabalho | orientação, protocolo ou encaminhamento | **Fato comprovado** — a página oficial da Casa do Trabalhador inclui requerer o seguro-desemprego entre os serviços. |
| Secretaria de Trabalho do MTE | humano | julga recursos administrativos em única instância | recurso administrativo do cidadão | decisão do recurso | **Fato comprovado** — a Resolução atribui o julgamento em única instância à Secretaria de Trabalho. |
| CAIXA como agente pagador | humano | recebe os repasses do FAT e executa o pagamento das modalidades do programa | lote/processamento do benefício deferido | crédito em conta, conta digital, saque físico ou restituição | **Fato comprovado** — a Resolução diz expressamente que a Caixa é o agente pagador. |
| conta bancária indicada pelo trabalhador | IA | rota prioritária de pagamento | informação bancária no requerimento | crédito bem-sucedido ou erro de depósito | **Fato comprovado** — a forma de pagamento prioritária é o depósito em conta informada pelo trabalhador. |
| conta poupança CAIXA do trabalhador | IA | fallback de pagamento quando aplicável | ausência de conta válida informada ou política de fallback | crédito do benefício | **Fato comprovado** — a ordem oficial de pagamento inclui poupança de titularidade na CAIXA. |
| poupança social digital da CAIXA | IA | fallback adicional de pagamento | ausência de conta válida prévia | crédito do benefício | **Fato comprovado** — a ordem oficial de pagamento inclui a poupança social digital da CAIXA. |
| Cartão Cidadão | IA | instrumento para saque físico em canal CAIXA | ausência de crédito em conta recebida digitalmente | saque nos canais físicos | **Fato comprovado** — FAQ e página do serviço listam o Cartão Cidadão para saque em autoatendimento, lotéricas e conveniências. |
| terminais de autoatendimento, lotéricas e casas de conveniência da CAIXA | humano | rede física de saque/fallback | ausência de crédito em conta ou uso do Cartão Cidadão | saque efetuado ou necessidade de agência | **Fato comprovado** — oficialmente listados como formas de recebimento presenciais. |
| agências da CAIXA | humano | último fallback para pagamento e orientação de saque | falha nas rotas anteriores de crédito/saque | pagamento presencial ou orientação | **Fato comprovado** — FAQ e serviço oficial citam agências CAIXA para apresentação de documento e CPF. |
| Fala.BR / ouvidoria com CGU | humano | recebe denúncia, reclamação, elogio e sugestão sobre o serviço | insatisfação, irregularidade ou proposta de melhoria | registro e tramitação de manifestação | **Fato comprovado** — a página do serviço aponta manifestação via Fala.BR nas modalidades denúncia, reclamação, elogio e sugestão. |
| CODEFAT | humano | formula normas do programa | deliberação regulatória | resolução normativa | **Fato comprovado** — a Resolução nº 957/2022 é editada pelo CODEFAT. |
| FAT | humano | financia o pagamento do benefício e repassa recursos ao agente pagador | disponibilização orçamentário-financeira | repasse à CAIXA e restituições | **Fato comprovado** — a Resolução trata do repasse do FAT ao agente pagador. |
| Painel de Informações do Seguro-Desemprego / Observatório do Mercado de Trabalho | IA | monitoramento estatístico e transparência para gestão | consulta gerencial/analítica | visualização de indicadores | **Evidência indireta** — o MTE lista oficialmente o painel sob o Observatório, mas a função operacional na jornada do cidadão não é descrita na página consultada. |
| Sineatende | IA | sistema ou ferramenta digital vinculada ao ecossistema Sine | entrada não explicitada nas fontes consultadas | saída não explicitada nas fontes consultadas | **Evidência indireta** — o MTE lista oficialmente “Sineatende” sob Sistema Nacional de Emprego, sem detalhar sua função na página consultada. |
| URA telefônica do atendimento | IA | triagem inicial, menu, autenticação e autosserviço telefônico | chamada telefônica | autosserviço, transferência ou abandono | **Inferido** — há canal telefônico oficial (158 e telefones de agência), mas não foi localizada documentação pública que exponha a URA; a presença de uma camada IVR/URA é inferência operacional plausível. |
| atendente humano telefônico | humano | atendimento de casos não resolvidos em autosserviço telefônico | transferência da URA ou ligação dirigida | orientação, abertura de demanda ou encaminhamento | **Inferido** — não há prova pública direta da célula telefônica do seguro-desemprego da Caixa/MTE no corpus localizado; inferência baseada no canal oficial de teleatendimento. |
| roteador de chamadas / ACD / fila algorítmica | IA | distribui chamadas por skill, assunto ou congestionamento | entrada da chamada | fila, atendimento humano ou encerramento | **Inferido** — não localizado em fonte pública específica do serviço; inferido como componente típico de teleatendimento oficial. |
| reconhecimento de voz / ASR | IA | captura fala do cidadão quando há navegação por voz | interação na URA | transcrição ou erro de captura | **Inferido** — nenhuma fonte pública comprovou reconhecimento de voz neste serviço; incluído apenas como hipótese operacional plausível para URA moderna. |
| classificador de intenção / NLP | IA | classifica o motivo de contato para roteamento | fala ou texto do cidadão | autosserviço, transferência ou resposta | **Inferido** — não encontrei prova pública direta de NLP/LLM/classificador no seguro-desemprego; inferência operacional, não fato comprovado. |
| CRM, base de conhecimento e tela unificada do atendente | IA | dá contexto ao agente humano e reduz repetição de narrativa | transferência para atendimento humano | resolução, anotação ou escalonamento | **Inferido** — nenhuma fonte pública do corpus descreve o desktop do atendente; incluído por necessidade operacional do desenho multicanal. |
| supervisor de fila, qualidade e workforce management | humano | gere capacidade, escalonamento, aderência e qualidade do atendimento | congestionamento, escalonamento ou monitoria | redistribuição, reforço ou auditoria operacional | **Inferido** — não há fonte pública direta sobre a governança interna da central; inferido como ator invisível típico de operação de atendimento. |
| fornecedor de tecnologia de telefonia e automação | humano | provê infraestrutura e camada técnica do atendimento | contratação/implantação do serviço | operação/atualização técnica | **Inferido** — não localizei contratos ou documentos públicos específicos da stack da URA no corpus consultado. Sem prova pública direta. |
| sistemas de notificação digital | IA | informam deferimento, indeferimento, exigência e motivo de não liberação | alteração de status do requerimento ou recurso | ciência do cidadão ou perda de prazo | **Fato comprovado** quanto à existência da notificação digital; **evidência indireta** quanto aos canais exatos, que não são detalhados em todas as fontes. |

## Desfechos, fricções e gargalos

### Desfechos

| desfecho | como acontece | exemplo operacional | evidência |
|---|---|---|---|
| resolução remota | dados consistentes, autenticação válida, protocolo digital, acompanhamento digital e crédito em conta | trabalhador formal entra no portal/app, solicita, tem deferimento automático e recebe por conta informada ou conta CAIXA sem ir a posto | o serviço oficial prevê solicitação e acompanhamento digitais; a Resolução prevê aferição automática e pagamento em conta. |
| resolução parcial | o cidadão protocola, mas ainda depende de análise posterior ou de ação de outro ator | sistema bloqueia parcela, cidadão anexa documentos em recurso e aguarda julgamento da Secretaria de Trabalho | FAQ e Resolução preveem recurso digital e julgamento administrativo em única instância. |
| encaminhamento presencial | exceção não absorvida remotamente obriga ida a SRT, SINE, agência do trabalho ou CAIXA | sem internet; divergência de dados; caso em que a solução digital manda comparecer; saque/remediação em agência CAIXA | as próprias fontes oficiais preservam esses caminhos presenciais. |

### Principais fricções

A fricção mais forte e com maior impacto estratégico é a **persistência do presencial como mecanismo de exceção**. O desenho atual já resolve remotamente o caso simples, mas não absorve integralmente o caso com impedimento cadastral, baixa conectividade ou necessidade de prova adicional; isso contradiz a ambição de 100% remoto.

A segunda fricção é a **dependência de identidade e fluência digital**. O serviço exige conta gov.br e uso de portal/app; quando o cidadão não consegue criar cadastro, as próprias páginas oficiais mandam usar terminais bancários ou pontos presenciais conveniados. Em outras palavras, o acesso remoto hoje ainda depende de mediações externas para parte do público.

A terceira fricção é a **qualidade e sincronização das bases**. O núcleo decisório do benefício é automático e depende de CNIS, FGTS, GFIP e eSocial; quando esses dados não “fecham”, o sistema gera impedimento, notificação e, em alguns casos, desloca o problema para recurso ou presencial. Isso transforma erro de integração em fricção de jornada.

A quarta fricção é a **governança fragmentada de conteúdo e canal**. O serviço oficial atual destaca Carteira de Trabalho Digital, mas a FAQ ainda referencia SINE-Fácil; a FAQ afirma que empregado doméstico só solicita presencialmente, enquanto a página do serviço aponta um serviço relacionado específico para empregado doméstico. Para o cidadão, isso é ruído, ambiguidade e retrabalho.

A quinta fricção é a **última milha do pagamento**. Se os dados bancários estiverem errados, faltarem, ou a conta apresentar impedimentos, o fluxo oficial pode empurrar o cidadão para poupança CAIXA, poupança social digital e, depois, saque físico com Cartão Cidadão ou agência. Esse desenho ainda contém uma dependência física explícita.

### Gargalos sistêmicos

- **Tratamento de exceções ainda não plenamente remoto**: sem internet, divergência de dados e alguns impedimentos continuam gerando comparecimento.
- **Arquitetura pública pouco transparente para o canal telefônico**: há teleatendimento oficial, mas não há documentação pública suficiente da URA, da árvore de menus ou do que o telefone efetivamente resolve.
- **Conteúdo oficial desalinhado entre canais**: CTD versus SINE-Fácil; empregado doméstico presencial versus serviço relacionado digital.
- **Dependência de múltiplas bases administrativas**: o valor do digital cai quando a qualidade cadastral do ecossistema cai.
- **Fallback físico de pagamento**: lotérica, conveniência, terminal e agência CAIXA ainda fazem parte do desenho oficial.

## Oportunidades de melhoria

A prioridade estrutural deve ser a criação de uma **esteira de exceções 100% remota**. Isso significa que os casos hoje desviados para SRT/SINE/CAIXA precisariam ganhar equivalente remoto autenticado: captura documental, correção assistida, validação por humano especialista e fechamento sem ida a posto. Essa oportunidade está diretamente ligada às fricções de internet, divergência cadastral e solução digital insuficiente.

A segunda oportunidade é implantar **pré-validação e explicabilidade de impedimentos** antes do protocolo definitivo. Como a decisão hoje depende de bases administrativas cruzadas, o cidadão deveria ver, ainda no pré-atendimento, quais campos e vínculos estão íntegros, qual base está divergente e quem é o “dono” do dado a corrigir. Isso reduziria recurso desnecessário e encaminhamento presencial.

A terceira oportunidade é unificar a **governança de conteúdo de todos os canais** em uma única árvore de decisão oficial, publicada e versionada. Em um serviço com impacto de renda imediata, a divergência entre FAQ, página do serviço, app e canais telefônicos é, por si, defeito de serviço. O objetivo deve ser “uma regra, uma linguagem, um status code, um motivo de impedimento” para todos os canais.

A quarta oportunidade é redesenhar o telefone para ser um **canal de resolução assistida**, não apenas de orientação. Como há teleatendimento oficial, a meta estratégica deveria ser que a ligação autenticada pudesse abrir, acompanhar, complementar prova documental, esclarecer impedimento e acionar célula especialista. Nas fontes públicas, isso ainda não é comprovado; por isso, a recomendação aqui é propositalmente prospectiva e está ligada às linhas hoje não resolvidas remotamente.

A quinta oportunidade é atacar a **última milha financeira** com validação proativa de conta, confirmação de sucesso de crédito e recuperação remota de rota de pagamento. Enquanto o serviço ainda depender de saque físico via Cartão Cidadão ou agência, a jornada remota continuará incompleta.

A sexta oportunidade é tornar as **notificações digitais** mais visíveis, multicanal e em linguagem simples. A norma permite notificações exclusivamente digitais, e a FAQ manda o cidadão consultar notificações para entender por que a parcela não foi liberada. Isso é compatível com um desenho remoto robusto, mas exige comunicação clara, rastreável e acessível.

## Lacunas, hipóteses e referências

### Lacunas de evidência

A principal lacuna é a **ausência de documentação pública específica da URA da Caixa para seguro-desemprego**. Não localizei, nas fontes públicas priorizadas, árvore de navegação, mapa de intents, regras de transferência, fornecedores de speech/NLP, SLAs, abandono, TMA, FCR, ou materiais técnicos que descrevam a operação telefônica do serviço. Isso limita qualquer afirmação categórica sobre IA conversacional, reconhecimento de voz ou roteamento algorítmico no canal telefônico.

Também não localizei, no corpus efetivamente recuperado, **acórdãos ou relatórios específicos do TCU/CGU sobre a URA** do seguro-desemprego da Caixa. O que aparece de forma oficial é a camada de ouvidoria/manifestações e a governança geral do MTE, não uma auditoria pública detalhada da jornada telefônica.

### Hipóteses operacionais para investigação futura

A hipótese mais provável é que o canal telefônico, se hoje operado com URA/IA, atue mais como **triagem, orientação e transbordo** do que como canal pleno de saneamento de exceções. Isso decorre do fato de que as fontes oficiais seguem remetendo divergências cadastrais e falta de acesso digital para canais físicos. **Essa é uma inferência operacional, não um fato comprovado.**

Outra hipótese é que o serviço já tenha maturidade tecnológica suficiente para o caso simples, mas ainda sofra com um “**déficit de absorção de exceções**”: quando a base é íntegra, o sistema resolve; quando a base diverge, o cidadão vira integrador manual de dados entre empregador, MTE, SINE e CAIXA. **Também é inferência analítica apoiada nas normas e FAQs, não evidência direta de produção.**

### Referências

As fontes mais relevantes para este relatório foram: a página oficial do serviço **Solicitar o Seguro-Desemprego** no gov.br, que detalha canais, etapas, recebimento, tratamento ao usuário e ouvidoria; a página temática do MTE sobre **Seguro-Desemprego**; a **FAQ oficial de Seguro-Desemprego**; a **Resolução CODEFAT nº 957/2022**; as páginas do **Sine**, **Sine e os serviços oferecidos**, **Gestão e Padronização da Rede Sine** e **Casa do Trabalhador**; e a página do MTE que lista **Painel de Informações do Seguro-Desemprego**, **Sineatende** e **Ouvidoria**.

Em síntese, o estado público do serviço em 2026 pode ser descrito assim: **a jornada digital já existe e resolve o caso padrão; a arquitetura telefônica específica da Caixa permanece opaca nas fontes públicas; e o principal obstáculo para a meta de 100% remoto é o tratamento remoto das exceções, não a existência do canal digital em si**.
