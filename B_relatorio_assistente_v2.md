# Relatório — Assistente 1 · v2 (revisão após audit_v1)

- **Ferramenta:** ChatGPT 5.5
- **Data:** 2026-06-02
- **Link da conversa:** (https://chatgpt.com/share/6a1e3f38-0d78-83e9-b528-cc32853085f)

---

## Resposta à auditoria (v1 -> v2)

A auditoria enviada apontou falhas F-01 a F-13 na v1; esta v2 incorpora correções, defesas ou marcações de pendência para cada uma delas.

| falha | decisão (a/b/c) | o que mudou na v2 |
|---|---:|---|
| F-01 — atribuição incorreta do 158 à Caixa | (a) corrigir | O 158 passa a ser tratado explicitamente como **Alô Trabalho / MTE**, não como canal da Caixa. A Caixa aparece como agente pagador e rede de pagamento, mas a URA específica da Caixa permanece como lacuna quando não há fonte pública direta. |
| F-02 — deriva de escopo | (a) corrigir | O relatório separa três camadas: **canal telefônico/URA**, **ecossistema digital-normativo do seguro-desemprego** e **rede de pagamento da Caixa**. A tabela passa a indicar se o ator é “telefonia/URA”, “programa”, “pagamento” ou “controle”. |
| F-03 — FAT classificado como humano | (a) corrigir | O FAT foi reclassificado como **sistema/fundo financeiro**, não humano. |
| F-04 — terminais/lotéricas/conveniências como humano | (a) corrigir | Terminais, lotéricas e correspondentes foram reclassificados como **canais físicos/sistêmicos de pagamento**, não como atores humanos. |
| F-05 — e-mails das SRT como IA | (a) corrigir | Os e-mails das SRT foram tratados como **canal de contato operado por servidores/equipes humanas da SRT**, e não como IA. |
| F-06 — DATAPREV omitida | (a) corrigir | A DATAPREV foi incluída como ator institucional/sistêmico, responsável pela guarda e gestão do CNIS, conectada à fricção de qualidade e sincronização das bases. |
| F-07 — Sineatende como IA sem evidência | (a) corrigir | Sineatende foi removido da tabela principal como ator operacional confirmado e citado apenas em lacunas/pendências, pois a função na jornada não foi comprovada. |
| F-08 — AGU + Judiciário + documentos judiciais em uma linha | (a) corrigir | A linha foi desmembrada em: **documento judicial** como evidência documental, **Poder Judiciário** como origem de decisão judicial e **AGU** como órgão jurídico que atesta força executória, conforme art. 7º da Resolução CODEFAT nº 957/2022. |
| F-09 — GRF/GFIP como bases | (b) defender com ajuste terminológico | A Resolução de fato lista CNIS, Guia de Recolhimento do FGTS, GFIP, eSocial e documento judicial no art. 4º, §1º. A v2 mantém esses itens, mas deixa claro que GRF/GFIP são **meios/documentos/sistemas informacionais**, não “bases” equivalentes ao CNIS. |
| F-10 — nível Bronze da conta gov.br | (b) defender com evidência | A página oficial do serviço informa que é necessária conta gov.br nível **Bronze, Prata ou Ouro**. A v2 mantém a afirmação, mas registra como possível fricção se a exigência operacional real divergir do cadastro público do serviço. |
| F-11 — “100% remoto” sem fonte oficial | (a) corrigir | A meta de 100% remoto passa a ser tratada explicitamente como **premissa do enunciado do trabalho**, não como meta oficial documentada. |
| F-12 — número/arquitetura da URA da Caixa omitidos | (c) pendente/em aberto | Foram buscadas evidências públicas; a página oficial do serviço aponta 158/MTE e canais digitais, mas não identifica número de URA da Caixa para seguro-desemprego. A v2 marca como lacuna central. |
| F-13 — SINE-Fácil e doméstico presencial sem URL específica | (a) corrigir | A v2 ancora a inconsistência na FAQ oficial: ela cita SINE-Fácil, informa que o trabalhador doméstico deve agendar presencialmente pelo 158 e, em outro ponto, orienta comparecimento presencial em casos específicos. |

---

# RELATÓRIO REVISADO COMPLETO — v2

# Resumo executivo

Esta v2 corrige a principal fragilidade da versão anterior: o **158 não é canal da Caixa**. O número 158 é apresentado na página oficial do serviço como canal de teleatendimento para dúvidas, reclamações ou sugestões do serviço de seguro-desemprego, que é identificado na própria página como serviço do **Ministério do Trabalho e Emprego (MTE)**. Portanto, nesta versão, o 158 é tratado como **Alô Trabalho / MTE**, não como URA da Caixa. ([gov.br](https://www.gov.br/pt-br/servicos/solicitar-o-seguro-desemprego))

O objeto original do trabalho é o “Atendimento ao Seguro-Desemprego pela URA da Caixa”. Entretanto, as fontes públicas brasileiras localizadas documentam com boa precisão o **ecossistema do seguro-desemprego** — solicitação digital, Carteira de Trabalho Digital, portal gov.br, recurso, pagamento, SRT, SINE, FAT, CODEFAT, bases de dados e Caixa como agente pagador —, mas não documentam publicamente a **arquitetura da URA da Caixa** para esse serviço: árvore de menus, número específico, fornecedor, regras de roteamento, uso de ASR/NLP, transbordo para atendente, filas ou SLAs. Essa limitação é agora assumida como lacuna central, não como detalhe secundário.

Assim, este relatório separa três camadas analíticas: primeiro, a **camada telefônica/URA**, onde há evidência direta do 158/MTE e lacuna sobre uma URA específica da Caixa; segundo, a **camada digital-normativa do programa**, onde há evidência robusta sobre gov.br, Carteira de Trabalho Digital, sistema seguro-desemprego, SRT, SINE, CODEFAT e bases administrativas; terceiro, a **camada de pagamento**, onde a Caixa aparece com evidência direta como agente pagador e como rede de pagamento por conta, poupança, poupança social digital, Cartão Cidadão, terminais, lotéricas, correspondentes e agências. ([gov.br](https://www.gov.br/pt-br/servicos/solicitar-o-seguro-desemprego))

A meta de “100% de resolução remota” é tratada nesta v2 como **premissa estratégica do enunciado do trabalho**, e não como meta formal documentada em fonte oficial. As fontes oficiais mostram o contrário: o serviço já possui forte componente digital, mas ainda preserva pontos de atendimento presencial para impossibilidade de uso das plataformas digitais, ausência de internet, divergência de dados, empregado doméstico conforme FAQ, falhas de pagamento e saque físico. ([portalfat.mte.gov.br](https://portalfat.mte.gov.br/wp-content/uploads/2022/09/Resolucao-no-957-de-21-de-setembro-de-2022.pdf))

O fluxo oficialmente comprovado de maior maturidade remota é o do trabalhador formal que solicita o benefício via Portal de Serviços do MTE ou Carteira de Trabalho Digital, autentica-se com conta gov.br, informa o requerimento recebido do empregador, acompanha a liberação digitalmente e recebe por crédito em conta, conta poupança CAIXA ou poupança social digital. A página do serviço informa canais web, app, e-mail, telefone 158 e telefone de agência do trabalho, além das formas de recebimento. ([gov.br](https://www.gov.br/pt-br/servicos/solicitar-o-seguro-desemprego))

A Resolução CODEFAT nº 957/2022 é a principal fonte normativa para a camada de decisão automatizada. Ela afirma que os critérios de habilitação são aferidos automaticamente pelo sistema seguro-desemprego a partir de informações prestadas pelos empregadores, acessíveis por CNIS, Guia de Recolhimento do FGTS, GFIP, eSocial ou documento judicial. Quando há inconsistência de dados que impede a habilitação automática, é assegurada revisão por recurso. ([portalfat.mte.gov.br](https://portalfat.mte.gov.br/wp-content/uploads/2022/09/Resolucao-no-957-de-21-de-setembro-de-2022.pdf))

A DATAPREV foi incorporada como ator relevante nesta v2 porque sua própria página institucional informa que ela é responsável pela guarda e gestão do CNIS, base que permite a concessão automática de direitos sociais. Isso conecta diretamente a DATAPREV à fricção de qualidade e sincronização de dados, especialmente quando o CNIS alimenta a aferição automática do sistema seguro-desemprego. ([dataprev.gov.br](https://www.dataprev.gov.br/conheca-dataprev-quem-somos/empresa))

A tabela principal abaixo, portanto, não pretende fingir que existe evidência pública completa sobre a URA da Caixa. Ela entrega um mapa de atores com nível de evidência explícito: **fato comprovado**, **evidência indireta**, **inferido** ou **pendente/em aberto**. Onde o ator pertence ao ecossistema do programa, e não à URA, isso é declarado.

# Metodologia e fontes consultadas

A pesquisa priorizou fontes públicas brasileiras oficiais: página gov.br “Solicitar o Seguro-Desemprego”, FAQ oficial de seguro-desemprego, página temática do MTE, Resolução CODEFAT nº 957/2022, páginas institucionais da DATAPREV e referências oficiais do ecossistema SINE/SRT/CAIXA quando disponíveis. A página do serviço, modificada em 15/12/2025, lista os canais de prestação, etapas, canais de recebimento, 158, e-mails das SRT, telefone de agência do trabalho, formas de pagamento e ouvidoria/Fala.BR. ([gov.br](https://www.gov.br/pt-br/servicos/solicitar-o-seguro-desemprego))

A Resolução CODEFAT nº 957/2022 foi usada como base normativa para concessão, processamento, revisão e pagamento. A leitura direta do PDF mostra que o art. 4º, §1º, lista CNIS, Guia de Recolhimento do FGTS, GFIP, eSocial e documento judicial como meios/sistemas/documentos usados na aferição automática; o art. 5º prevê uso do gov.br e da Carteira de Trabalho Digital e, na impossibilidade de uso das plataformas digitais, requerimento presencial em SRT ou SINE; o art. 7º menciona documentos judiciais com força executória atestada pelo órgão jurídico competente da AGU. ([portalfat.mte.gov.br](https://portalfat.mte.gov.br/wp-content/uploads/2022/09/Resolucao-no-957-de-21-de-setembro-de-2022.pdf))

Critérios de classificação:

| classificação | significado |
|---|---|
| fato comprovado | ator, canal, regra ou sistema explicitamente citado em fonte pública oficial |
| evidência indireta | ator aparece em fonte oficial, mas sua função operacional exata na jornada não está detalhada |
| inferido | ator plausível ou necessário em uma arquitetura de atendimento, mas sem fonte pública direta |
| pendente/em aberto | ator ou canal central para o objeto, mas não confirmado nas fontes públicas consultadas |

Quanto ao campo `tipo (humano/IA)`, foi mantido o esquema solicitado originalmente, mas com correção conceitual: “humano” designa pessoas, equipes, órgãos deliberativos ou unidades atendidas por servidores; “IA” é usado como guarda-chuva para sistemas, canais digitais, bases, automações, infraestrutura, instrumentos financeiros e canais não humanos. Para reduzir ambiguidade, a coluna “papel na jornada” indica se o ator pertence à **URA/telefonia**, ao **programa**, ao **pagamento** ou ao **controle**.

# Jornada do cidadão

## Antes do atendimento

O cidadão normalmente inicia a jornada após dispensa sem justa causa, com urgência financeira e necessidade de saber se tem direito, qual prazo possui, como solicitar, onde acompanhar e como receber. A página oficial informa que o trabalhador deve ter o documento de requerimento recebido do empregador e o número do CPF. ([gov.br](https://www.gov.br/pt-br/servicos/solicitar-o-seguro-desemprego))

Pontos de contato anteriores à ligação ou ao atendimento digital:

| ponto de contato | papel | evidência |
|---|---|---|
| empregador | entrega o requerimento do seguro-desemprego | página oficial informa que o requerimento é recebido do empregador no momento da dispensa |
| gov.br / Portal de Serviços do MTE | entrada digital principal | página oficial lista o Portal de Serviços como canal web |
| Carteira de Trabalho Digital | entrada móvel | página oficial lista o aplicativo como canal móvel |
| FAQ gov.br | orientação sobre dúvidas recorrentes | FAQ lista perguntas sobre canal, recurso, doméstico, pagamento, divergência e internet |
| 158 / Alô Trabalho / MTE | teleatendimento de orientação e agendamento presencial em alguns casos | página oficial e FAQ citam o 158 |
| SRT/SINE | fallback presencial ou conveniado | Resolução e FAQ citam SRT/SINE para impossibilidade digital e divergência |

## Durante o atendimento

No fluxo digital comprovado, o cidadão acessa o serviço, autentica-se com conta gov.br, informa o número de requerimento, confirma dados e acompanha a habilitação. A página oficial informa que o serviço exige conta gov.br nível Bronze, Prata ou Ouro; isso é mantido como dado oficial da página, com ressalva de que eventual divergência operacional deve ser investigada em teste de campo. ([gov.br](https://www.gov.br/pt-br/servicos/solicitar-o-seguro-desemprego))

Na camada de decisão, o sistema seguro-desemprego aferirá automaticamente critérios com base em informações prestadas por empregadores e acessíveis nos meios/sistemas/documentos listados pela Resolução CODEFAT nº 957/2022. Quando os dados são consistentes, a jornada tende à resolução remota; quando há inconsistência, surgem recurso, notificação, exigência ou comparecimento presencial. ([portalfat.mte.gov.br](https://portalfat.mte.gov.br/wp-content/uploads/2022/09/Resolucao-no-957-de-21-de-setembro-de-2022.pdf))

No fluxo telefônico, há evidência pública clara do **158/MTE**, mas não foi localizada fonte pública direta que identifique número, menu, URA ou arquitetura de atendimento telefônico da **Caixa** especificamente para seguro-desemprego. Portanto, a URA da Caixa é tratada como **pendente/em aberto**, não como fato comprovado.

## Depois do atendimento

Após o deferimento, a jornada se desloca para pagamento. A página oficial informa que o recebimento segue esta ordem: depósito em conta e banco informados pelo trabalhador; depósito em conta poupança de titularidade do trabalhador identificada na CAIXA; depósito em poupança social digital da CAIXA; e, se necessário, canais presenciais/físicos da CAIXA como terminais, lotéricas, casas de conveniência com Cartão Cidadão ou agências da CAIXA. ([gov.br](https://www.gov.br/pt-br/servicos/solicitar-o-seguro-desemprego))

Se a parcela não for liberada, a FAQ informa que a liberação automática só ocorre para quem se enquadra nos requisitos; o cidadão pode solicitar revisão por recurso online, anexando documentos, mas há casos em que a solução digital orienta comparecimento a posto de atendimento. ([gov.br](https://www.gov.br/pt-br/temas/perguntas-frequentes-seguro-desemprego))

# Tabela principal de atores

| ator | tipo (humano/IA) | papel na jornada | ponto de entrada | ponto de saída | evidência/fonte |
|---|---|---|---|---|---|
| cidadão trabalhador requerente | humano | Usuário central da jornada; solicita, acompanha, recorre e recebe o benefício. Camada: cidadão. | dispensa sem justa causa e busca por benefício | resolução remota, resolução parcial ou encaminhamento presencial | Fato comprovado: página oficial define público-alvo e etapas do serviço. ([gov.br](https://www.gov.br/pt-br/servicos/solicitar-o-seguro-desemprego)) |
| empregador | humano | Entrega o requerimento e presta informações trabalhistas que alimentam bases usadas na decisão automática. Camada: programa. | desligamento do trabalhador | envio/entrega das informações e requerimento | Fato comprovado: página oficial cita requerimento recebido do empregador; Resolução cita informações prestadas por empregadores. ([gov.br](https://www.gov.br/pt-br/servicos/solicitar-o-seguro-desemprego)) |
| MTE / Ministério do Trabalho e Emprego | humano | Órgão responsável pelo serviço público, canais, orientação, normatização operacional e Secretaria de Trabalho. Camada: programa/telefone. | desenho e prestação do serviço | decisão, orientação, resposta ou encaminhamento | Fato comprovado: página oficial identifica o serviço como do MTE. ([gov.br](https://www.gov.br/pt-br/servicos/solicitar-o-seguro-desemprego)) |
| 158 / Alô Trabalho / teleatendimento do MTE | humano | Canal telefônico oficial do MTE para dúvidas, reclamações, sugestões e, conforme FAQ, agendamento presencial em determinados casos. Não é canal da Caixa. Camada: telefonia/MTE. | ligação do cidadão ao 158 | orientação, agendamento, redirecionamento ou encerramento | Fato comprovado: página oficial cita “Telefone 158”; FAQ vincula 158 ao agendamento presencial. ([gov.br](https://www.gov.br/pt-br/servicos/solicitar-o-seguro-desemprego)) |
| URA específica da Caixa para seguro-desemprego | IA | Seria o núcleo do objeto original, mas não foi localizado número, menu ou documentação pública confirmando essa URA específica. Camada: URA/Caixa. | suposta ligação para canal Caixa | desconhecido | **Pendente/em aberto**: a página oficial do serviço cita 158/MTE e canais digitais; não cita número de URA da Caixa para seguro-desemprego. ([gov.br](https://www.gov.br/pt-br/servicos/solicitar-o-seguro-desemprego)) |
| canal telefônico da Caixa para benefícios ao cidadão | humano/IA | Possível canal de orientação sobre pagamento/Cartão Cidadão/conta, mas não confirmado como URA do seguro-desemprego nas fontes consultadas. Camada: pagamento/telefonia Caixa. | dúvida sobre pagamento, saque ou conta | orientação ou encaminhamento | **Pendente/em aberto**: esta v2 não confirma número específico em fonte pública acessível. Números comumente associados à Caixa Cidadão, como 0800, devem ser verificados em fonte oficial antes de uso no projeto. |
| Portal de Serviços do MTE / servicos.mte.gov.br | IA | Canal web para solicitar e acompanhar o seguro-desemprego. Camada: digital/programa. | acesso web pelo cidadão | protocolo, acompanhamento ou erro | Fato comprovado: página oficial lista Portal de Serviços como canal web para solicitação e acompanhamento. ([gov.br](https://www.gov.br/pt-br/servicos/solicitar-o-seguro-desemprego)) |
| conta gov.br / login integrado | IA | Autentica o cidadão para acesso ao serviço digital. Camada: identidade digital. | início do acesso digital | autenticação bem-sucedida ou falha | Fato comprovado: página oficial informa uso de conta gov.br e níveis Bronze, Prata ou Ouro; Resolução exige cadastro no portal gov.br. ([gov.br](https://www.gov.br/pt-br/servicos/solicitar-o-seguro-desemprego)) |
| aplicativo Carteira de Trabalho Digital | IA | Canal móvel para solicitação e acompanhamento. Camada: digital/programa. | acesso pelo celular | protocolo, acompanhamento, notificações | Fato comprovado: página oficial e Resolução citam Carteira de Trabalho Digital. ([gov.br](https://www.gov.br/pt-br/servicos/solicitar-o-seguro-desemprego)) |
| aplicativo SINE-Fácil | IA | Aplicativo ainda citado na FAQ para solicitação, recurso e acompanhamento, embora a página principal atual destaque Carteira de Trabalho Digital. Camada: digital/programa. | acesso pelo aplicativo | acompanhamento, recurso ou inconsistência de canal | Fato comprovado na FAQ: cita SINE-Fácil como canal e em várias instruções de recurso/acompanhamento. Também gera fricção por desalinhamento com a página principal. ([gov.br](https://www.gov.br/pt-br/temas/perguntas-frequentes-seguro-desemprego)) |
| sistema seguro-desemprego | IA | Motor transacional que habilita, impede, notifica e permite revisão. Camada: decisão automática. | recebimento do requerimento | deferimento, impedimento, notificação, recurso ou pagamento | Fato comprovado: Resolução cita aferição automática pelo sistema seguro-desemprego e inconsistências que geram impedimento/notificação. ([portalfat.mte.gov.br](https://portalfat.mte.gov.br/wp-content/uploads/2022/09/Resolucao-no-957-de-21-de-setembro-de-2022.pdf)) |
| CNIS | IA | Meio/base consultada para aferição automática de critérios. Camada: dados. | consulta pelo sistema seguro-desemprego | retorno de dados para decisão | Fato comprovado: art. 4º, §1º, I, da Resolução. ([portalfat.mte.gov.br](https://portalfat.mte.gov.br/wp-content/uploads/2022/09/Resolucao-no-957-de-21-de-setembro-de-2022.pdf)) |
| DATAPREV | IA | Empresa pública responsável pela guarda e gestão do CNIS; ator crítico para qualidade de dados. Camada: dados/infraestrutura pública. | manutenção e disponibilização do CNIS | dados usados por sistemas de concessão | Fato comprovado: Dataprev informa ser responsável pela guarda e gestão do CNIS; Resolução lista CNIS na aferição automática. ([dataprev.gov.br](https://www.dataprev.gov.br/conheca-dataprev-quem-somos/empresa)) |
| Guia de Recolhimento do FGTS | IA | Meio/documento informacional usado na aferição automática; não deve ser tratado como “base” equivalente ao CNIS. Camada: dados/documentos. | consulta/verificação pelo sistema | retorno documental/informacional | Fato comprovado com ajuste terminológico: art. 4º, §1º, II, lista a Guia de Recolhimento do FGTS. ([portalfat.mte.gov.br](https://portalfat.mte.gov.br/wp-content/uploads/2022/09/Resolucao-no-957-de-21-de-setembro-de-2022.pdf)) |
| GFIP | IA | Meio/documento/sistema declaratório usado na aferição automática. Camada: dados/documentos. | consulta/verificação pelo sistema | retorno documental/informacional | Fato comprovado: art. 4º, §1º, III, lista GFIP. ([portalfat.mte.gov.br](https://portalfat.mte.gov.br/wp-content/uploads/2022/09/Resolucao-no-957-de-21-de-setembro-de-2022.pdf)) |
| eSocial | IA | Sistema de escrituração digital usado na aferição automática. Camada: dados. | consulta pelo sistema seguro-desemprego | retorno de vínculos/dados trabalhistas | Fato comprovado: art. 4º, §1º, IV, lista eSocial. ([portalfat.mte.gov.br](https://portalfat.mte.gov.br/wp-content/uploads/2022/09/Resolucao-no-957-de-21-de-setembro-de-2022.pdf)) |
| documento judicial | IA | Evidência documental que pode detalhar vínculo, datas, remuneração e ocupação. Não é ator humano. Camada: exceção documental. | inconsistência ou necessidade de comprovação | aceitação ou rejeição na análise | Fato comprovado: art. 4º, §1º, V, cita documento judicial; art. 7º menciona documentos judiciais com força executória. ([portalfat.mte.gov.br](https://portalfat.mte.gov.br/wp-content/uploads/2022/09/Resolucao-no-957-de-21-de-setembro-de-2022.pdf)) |
| Poder Judiciário | humano | Origem de sentença, decisão liminar, antecipatória ou documento judicial com força executória. Camada: exceção institucional. | litígio ou necessidade de decisão judicial | emissão de decisão/documento | Fato comprovado indiretamente pela Resolução ao citar sentença judicial, decisão liminar ou outro documento judicial. ([portalfat.mte.gov.br](https://portalfat.mte.gov.br/wp-content/uploads/2022/09/Resolucao-no-957-de-21-de-setembro-de-2022.pdf)) |
| AGU / órgão jurídico competente da Advocacia-Geral da União | humano | Atesta força executória de documento judicial, conforme art. 7º; não julga o caso administrativo. Camada: exceção jurídica. | apresentação de documento judicial | atesto de força executória | Fato comprovado: art. 7º da Resolução cita órgão jurídico competente da AGU. ([portalfat.mte.gov.br](https://portalfat.mte.gov.br/wp-content/uploads/2022/09/Resolucao-no-957-de-21-de-setembro-de-2022.pdf)) |
| Superintendências Regionais do Trabalho — SRT | humano | Atendimento presencial, recebimento/correção de casos, canal por e-mail e unidades de fallback. Camada: presencial/programa. | impossibilidade digital, doméstico conforme FAQ, divergência ou recurso | protocolo, correção, orientação ou encaminhamento | Fato comprovado: Resolução prevê SRT na impossibilidade digital; FAQ cita SRT em presencial e doméstico. ([portalfat.mte.gov.br](https://portalfat.mte.gov.br/wp-content/uploads/2022/09/Resolucao-no-957-de-21-de-setembro-de-2022.pdf)) |
| e-mails corporativos das SRT | humano | Canal assíncrono operado por equipes/servidores da SRT; não é IA. Camada: atendimento assíncrono. | envio de mensagem pelo cidadão | resposta/orientação/encaminhamento | Fato comprovado: página oficial lista e-mails corporativos das SRT. Classificação corrigida para humano. ([gov.br](https://www.gov.br/pt-br/servicos/solicitar-o-seguro-desemprego)) |
| unidades SINE | humano | Atendimento presencial/conveniado para requerimento quando não há acesso digital e para correção de divergências. Camada: presencial/programa. | impossibilidade digital, falta de internet ou divergência de dados | protocolo, correção ou orientação | Fato comprovado: Resolução e FAQ citam SINE. ([portalfat.mte.gov.br](https://portalfat.mte.gov.br/wp-content/uploads/2022/09/Resolucao-no-957-de-21-de-setembro-de-2022.pdf)) |
| telefone de agência do trabalho estadual | humano | Canal telefônico local complementar listado no serviço. Camada: telefone/programa local. | dúvida do cidadão | orientação local | Fato comprovado: página oficial lista telefone de agência do trabalho do estado. ([gov.br](https://www.gov.br/pt-br/servicos/solicitar-o-seguro-desemprego)) |
| Secretaria de Trabalho / instância julgadora de recurso | humano | Analisa/julga recurso administrativo quando a habilitação automática falha. Camada: revisão administrativa. | recurso do cidadão | deferimento ou indeferimento do recurso | Evidência normativa: Resolução prevê recurso e revisão por inconsistência; a versão anterior citava Secretaria de Trabalho como instância. Mantido com escopo administrativo. ([portalfat.mte.gov.br](https://portalfat.mte.gov.br/wp-content/uploads/2022/09/Resolucao-no-957-de-21-de-setembro-de-2022.pdf)) |
| CODEFAT | humano | Conselho deliberativo que edita normas do programa. Camada: governança normativa. | formulação normativa | resolução e diretrizes | Fato comprovado: Resolução nº 957/2022 é do CODEFAT. ([portalfat.mte.gov.br](https://portalfat.mte.gov.br/wp-content/uploads/2022/09/Resolucao-no-957-de-21-de-setembro-de-2022.pdf)) |
| FAT — Fundo de Amparo ao Trabalhador | IA | Fundo financeiro que sustenta o programa e recebe devoluções/repasses conforme regras; não é ator humano. Camada: financiamento. | disponibilidade orçamentária/financeira | repasse/pagamento/devolução | Fato comprovado quanto ao papel financeiro; classificação corrigida para sistema/fundo financeiro. ([portalfat.mte.gov.br](https://portalfat.mte.gov.br/wp-content/uploads/2022/09/Resolucao-no-957-de-21-de-setembro-de-2022.pdf)) |
| Caixa Econômica Federal — agente pagador | humano | Executa pagamento do benefício e disponibiliza valores em conta, conta digital ou outras formas. Camada: pagamento. | benefício deferido e lote financeiro | crédito, saque, devolução ou orientação | Fato comprovado: página oficial detalha rotas de pagamento via CAIXA; Resolução menciona agente pagador. ([gov.br](https://www.gov.br/pt-br/servicos/solicitar-o-seguro-desemprego)) |
| conta bancária indicada pelo trabalhador | IA | Primeira rota de pagamento remoto. Camada: pagamento. | requerimento com dados bancários | crédito ou falha por dados incorretos/impedimento | Fato comprovado: página oficial informa depósito em conta e banco informados pelo trabalhador. ([gov.br](https://www.gov.br/pt-br/servicos/solicitar-o-seguro-desemprego)) |
| conta poupança CAIXA | IA | Segunda rota de pagamento, quando identificada titularidade do trabalhador. Camada: pagamento. | ausência/falha de conta informada | crédito em poupança CAIXA | Fato comprovado: página oficial lista depósito em poupança de titularidade identificada na CAIXA. ([gov.br](https://www.gov.br/pt-br/servicos/solicitar-o-seguro-desemprego)) |
| poupança social digital CAIXA | IA | Terceira rota de pagamento remoto. Camada: pagamento. | falha/ausência de outras contas | crédito em poupança social digital | Fato comprovado: página oficial lista poupança social digital da CAIXA. ([gov.br](https://www.gov.br/pt-br/servicos/solicitar-o-seguro-desemprego)) |
| Cartão Cidadão | IA | Instrumento para saque em canais físicos quando não há crédito em conta. Camada: pagamento físico. | ausência de conta válida ou fallback de pagamento | saque ou falha de saque | Fato comprovado: página oficial e FAQ citam Cartão Cidadão. ([gov.br](https://www.gov.br/pt-br/servicos/solicitar-o-seguro-desemprego)) |
| terminais de autoatendimento da CAIXA | IA | Canal físico/sistêmico de saque, não ator humano. Camada: pagamento físico. | uso do Cartão Cidadão | saque ou necessidade de agência | Fato comprovado: página oficial cita terminais; classificação corrigida para sistema/canal físico. ([gov.br](https://www.gov.br/pt-br/servicos/solicitar-o-seguro-desemprego)) |
| lotéricas e casas de conveniência da CAIXA | IA | Canais físicos/conveniados de saque; podem envolver pessoas no balcão, mas na tabela são tratados como infraestrutura/canal. Camada: pagamento físico. | uso do Cartão Cidadão | saque ou necessidade de agência | Fato comprovado: página oficial e FAQ citam lotéricas e casas de conveniência. ([gov.br](https://www.gov.br/pt-br/servicos/solicitar-o-seguro-desemprego)) |
| agências da CAIXA | humano | Último fallback presencial de pagamento/orientação quando saque ou crédito falham. Camada: pagamento presencial. | falha em crédito/saque ou orientação de pagamento | pagamento, orientação ou nova tentativa | Fato comprovado: página oficial e FAQ citam agências da CAIXA com documento de identificação e CPF. ([gov.br](https://www.gov.br/pt-br/servicos/solicitar-o-seguro-desemprego)) |
| Fala.BR / Ouvidoria / CGU | humano | Canal de manifestação do cidadão: denúncia, reclamação, elogio e sugestão. Camada: controle social. | insatisfação ou irregularidade | manifestação registrada e tratada | Fato comprovado: página oficial lista links de ouvidoria via Fala.BR. ([gov.br](https://www.gov.br/pt-br/servicos/solicitar-o-seguro-desemprego)) |
| motor de roteamento telefônico / ACD | IA | Distribuiria chamadas por fila, assunto ou disponibilidade caso houvesse URA/central específica. Camada: URA/telefonia. | chamada telefônica | fila, atendente ou abandono | Inferido para arquitetura de call center; não há fonte pública específica da URA Caixa para seguro-desemprego. |
| reconhecimento de voz / ASR | IA | Capturaria fala do cidadão em URA moderna, se existente. Camada: URA/IA. | fala do cidadão | transcrição/intenção ou erro | Inferido; nenhuma fonte pública consultada comprovou ASR no seguro-desemprego da Caixa. |
| classificador de intenção / NLP | IA | Classificaria motivo de contato para autosserviço ou roteamento. Camada: URA/IA. | fala/texto do cidadão | resposta, transbordo ou erro | Inferido; nenhuma fonte pública consultada comprovou NLP/IA conversacional no canal Caixa para seguro-desemprego. |
| atendente humano de central telefônica Caixa | humano | Poderia orientar sobre pagamento/conta/Cartão Cidadão, mas não confirmado como célula dedicada ao seguro-desemprego. Camada: pagamento/telefonia. | chamada ou transferência | orientação/encaminhamento | Pendente/inferido: sem documentação pública específica localizada. |
| supervisor/gerente de fila/qualidade de atendimento | humano | Geriria operação de call center e qualidade, caso haja central específica. Camada: bastidor/telefonia. | operação da central | ajuste de fila, auditoria, melhoria | Inferido; ator típico de call center, sem fonte pública direta no objeto. |
| fornecedor de tecnologia de URA/telefonia/IA | humano | Proveria infraestrutura de URA, telefonia, speech ou CRM, se contratado. Camada: bastidor tecnológico. | contratação/implantação | operação/suporte | Inferido; não foram localizados contratos ou documentos públicos específicos neste levantamento. |

# Desfechos da jornada

| desfecho | descrição | atores-chave | evidência |
|---|---|---|---|
| resolução remota | O cidadão solicita pelo portal/app, os dados são consistentes, o sistema habilita automaticamente e o pagamento ocorre por conta bancária, poupança CAIXA ou poupança social digital. | cidadão, gov.br, Portal MTE, Carteira de Trabalho Digital, sistema seguro-desemprego, CNIS/FGTS/GFIP/eSocial, Caixa agente pagador | Página oficial e Resolução CODEFAT. ([gov.br](https://www.gov.br/pt-br/servicos/solicitar-o-seguro-desemprego)) |
| resolução parcial | O cidadão consegue registrar solicitação ou recurso, mas depende de análise, correção de dados, anexação de documentos ou decisão posterior. | cidadão, sistema seguro-desemprego, SRT, SINE, Secretaria de Trabalho, documentos, DATAPREV/bases | FAQ e Resolução preveem recurso, documentos e revisão por inconsistência. ([gov.br](https://www.gov.br/pt-br/temas/perguntas-frequentes-seguro-desemprego)) |
| encaminhamento presencial | O digital/telefone não resolve e o cidadão precisa ir à SRT, SINE, agência do trabalho ou CAIXA. | cidadão, SRT, SINE, agências CAIXA, 158/MTE como agendamento/orientação | FAQ cita doméstico presencial, divergência de dados, falta de internet, comparecimento quando a solução digital orientar e pagamento em canais físicos. ([gov.br](https://www.gov.br/pt-br/temas/perguntas-frequentes-seguro-desemprego)) |

# Pontos de fricção, falhas e gargalos

A primeira fricção é a **opacidade do canal telefônico da Caixa**. Para um projeto cujo objeto é a URA da Caixa, a ausência de fonte pública sobre número, menu, roteamento, capacidade de resolução e uso de IA impede afirmar como a jornada telefônica realmente funciona. A v2 não preenche essa lacuna com inferências fortes; marca-a como pendente.

A segunda fricção é a **confusão institucional entre MTE e Caixa**. O 158 é canal do MTE/Alô Trabalho no contexto do serviço, enquanto a Caixa aparece claramente como agente pagador e rede de pagamento. Misturar esses papéis pode levar a diagnóstico errado: problemas de habilitação e recurso pertencem ao ecossistema MTE/sistema seguro-desemprego; problemas de crédito, saque e conta recaem sobre a camada de pagamento CAIXA. ([gov.br](https://www.gov.br/pt-br/servicos/solicitar-o-seguro-desemprego))

A terceira fricção é a **dependência de bases administrativas**. A habilitação é automática e depende de informações prestadas pelos empregadores em meios como CNIS, Guia de Recolhimento do FGTS, GFIP e eSocial. Quando há inconsistência, o cidadão é deslocado para recurso ou atendimento presencial. ([portalfat.mte.gov.br](https://portalfat.mte.gov.br/wp-content/uploads/2022/09/Resolucao-no-957-de-21-de-setembro-de-2022.pdf))

A quarta fricção é a **qualidade e governança do CNIS**, agora ligada explicitamente à DATAPREV. A Dataprev informa ser responsável pela guarda e gestão do CNIS, que permite concessão automática de direitos sociais; logo, divergências do CNIS não são apenas problema abstrato de “base”, mas de governança de dados entre empregador, MTE, sistema seguro-desemprego e DATAPREV. ([dataprev.gov.br](https://www.dataprev.gov.br/conheca-dataprev-quem-somos/empresa))

A quinta fricção é a **persistência do presencial**. A Resolução prevê atendimento presencial em SRT/SINE na impossibilidade de uso das plataformas digitais; a FAQ prevê comparecimento para divergência de dados, falta de internet e certos casos em que a solução digital orienta ida a posto. ([portalfat.mte.gov.br](https://portalfat.mte.gov.br/wp-content/uploads/2022/09/Resolucao-no-957-de-21-de-setembro-de-2022.pdf))

A sexta fricção é a **inconsistência documental entre canais oficiais**. A página principal destaca Portal de Serviços e Carteira de Trabalho Digital, enquanto a FAQ ainda cita SINE-Fácil, trabalhador doméstico presencial e uso do SINE-Fácil para recurso/acompanhamento. Isso pode confundir o cidadão e comprometer a confiança no canal remoto. ([gov.br](https://www.gov.br/pt-br/servicos/solicitar-o-seguro-desemprego))

A sétima fricção é a **última milha do pagamento**. O pagamento pode ser remoto por conta ou poupança social digital, mas a jornada ainda pode terminar em terminais, lotéricas, conveniências ou agências da CAIXA, especialmente quando os dados bancários estão ausentes, incorretos ou a conta tem impedimento. ([gov.br](https://www.gov.br/pt-br/servicos/solicitar-o-seguro-desemprego))

# Oportunidades de melhoria para 100% de resolução remota

Como a meta de 100% remoto é premissa do trabalho, não meta oficial localizada, as oportunidades abaixo são recomendações analíticas para aproximar o desenho do serviço desse objetivo.

| fricção | oportunidade de melhoria | atores envolvidos |
|---|---|---|
| opacidade da URA da Caixa | Publicar ou levantar internamente o número, árvore de URA, menus, indicadores, taxa de resolução, motivos de transbordo e limites de atuação da Caixa no seguro-desemprego. | Caixa, MTE, fornecedor de telefonia, gestor de atendimento |
| confusão MTE x Caixa | Separar mensagens e roteiros: 158/MTE para habilitação, recurso e política; Caixa para pagamento, conta, Cartão Cidadão e saque. | MTE, Caixa, SRT, atendentes |
| divergência de dados | Criar diagnóstico remoto de divergências informando qual campo diverge, de qual base vem e qual ator pode corrigir. | sistema seguro-desemprego, DATAPREV, empregador, MTE |
| dependência presencial para exceções | Implantar esteira remota de exceções com anexação de documentos, videoatendimento, assinatura digital e célula especializada. | MTE, SRT, SINE, gov.br, sistema seguro-desemprego |
| inconsistência SINE-Fácil x CTD | Unificar linguagem e canais em FAQ, página do serviço, app e telefone, com versionamento e data de atualização visíveis. | MTE, gov.br, gestores de conteúdo |
| doméstico presencial | Investigar se a restrição ainda é regra operacional e criar fluxo digital equivalente para empregado doméstico. | MTE, SRT, sistema seguro-desemprego |
| falha de pagamento | Validar conta antes do deferimento, avisar erro de crédito de forma ativa e permitir correção remota da rota de pagamento. | Caixa, sistema seguro-desemprego, cidadão |
| falta de acesso gov.br | Oferecer recuperação assistida por telefone/videoatendimento sem obrigar comparecimento. | gov.br, MTE, SRT, canais telefônicos |
| baixa transparência da IA/automação | Declarar quais decisões são automáticas, quais dados foram usados e como contestar. | MTE, sistema seguro-desemprego, DATAPREV |

# Lacunas de evidência

A lacuna mais importante permanece sendo a **URA da Caixa**. Não foi localizada, nas fontes públicas consultadas, página oficial que identifique número específico, árvore de URA, arquitetura de menus, uso de IA, reconhecimento de voz, classificador de intenção, CRM, regras de roteamento, transbordo ou indicadores de resolução da Caixa para seguro-desemprego. A página oficial do serviço aponta o 158/MTE e canais digitais, e a Caixa aparece na etapa de pagamento. ([gov.br](https://www.gov.br/pt-br/servicos/solicitar-o-seguro-desemprego))

Também permanece pendente a verificação de eventual número oficial da Caixa para tratar especificamente de seguro-desemprego. A v2 não afirma que 0800 726 0101 ou 0800 726 0207 seja o canal correto para a URA do seguro-desemprego porque não foi possível confirmar isso nas fontes públicas acessadas nesta pesquisa.

O Sineatende foi retirado da tabela principal como ator operacional porque, embora tenha aparecido em navegação institucional anterior, não foi possível comprovar sua função específica na jornada do seguro-desemprego pela URA/atendimento.

A exigência de nível de conta gov.br é mantida conforme a página oficial do serviço: Bronze, Prata ou Ouro. Porém, como a auditoria observou, pode haver diferença entre cadastro público do serviço e exigência prática em produção; isso deve ser testado em laboratório de jornada ou consulta técnica ao MTE/gov.br. ([gov.br](https://www.gov.br/pt-br/servicos/solicitar-o-seguro-desemprego))

# Hipóteses para investigação futura

A primeira hipótese é que o atendimento telefônico efetivo do seguro-desemprego está mais concentrado no **MTE/158** do que na Caixa, enquanto a Caixa atua sobretudo na camada de pagamento. Essa hipótese é fortemente sugerida pela página oficial do serviço, mas precisa ser validada com chamadas reais, documentação interna ou entrevista com gestores.

A segunda hipótese é que a Caixa pode receber chamadas sobre seguro-desemprego em razão de problemas de pagamento, saque, Cartão Cidadão ou conta, mas não necessariamente resolver problemas de habilitação, deferimento, recurso ou divergência cadastral. Isso explicaria a confusão do cidadão entre “quem paga” e “quem decide”.

A terceira hipótese é que o maior obstáculo ao 100% remoto não é a solicitação inicial, já digitalizada, mas a **resolução remota de exceções**: divergência de dados, empregado doméstico, falta de acesso gov.br, ausência de internet, documentos judiciais, falha de pagamento e necessidade de correção em bases.

A quarta hipótese é que a DATAPREV deve ser tratada como ator de governança de dados em qualquer projeto de redução de fricção, pois o CNIS é explicitamente usado na aferição automática e a própria Dataprev declara ser responsável por sua guarda e gestão. ([dataprev.gov.br](https://www.dataprev.gov.br/conheca-dataprev-quem-somos/empresa))

# Referências

As principais fontes usadas nesta v2 foram: página oficial “Solicitar o Seguro-Desemprego”, FAQ oficial de seguro-desemprego, Resolução CODEFAT nº 957/2022 e página institucional da DATAPREV sobre a empresa e o CNIS. ([gov.br](https://www.gov.br/pt-br/servicos/solicitar-o-seguro-desemprego))
