# Relatório — Assistente 1 · v3 (versão final após audit_v2)

- **Ferramenta:** ChatGPT 5.5 (Deep Research)
- **Data:** 2026-06-02
- **Link da conversa:** https://chatgpt.com/share/6a1e3f38-0d78-83e9-b528-cc32853085f7

---

# Jornada do cidadão no atendimento ao Seguro-Desemprego com foco na URA da Caixa — v3 final

> Versão final consolidada após a segunda auditoria — audit_v2.  
> Data de consolidação: 2026-06-02.  
> Observação metodológica central: as fontes públicas oficiais documentam com robustez o ecossistema digital, normativo e de pagamento do Seguro-Desemprego, mas não documentam publicamente a arquitetura de uma URA específica da Caixa para esse serviço. Por isso, a v3 separa o que é confirmado, indireto, inferido e pendente.

---

## Mudanças da v2 -> v3

| mudança | gatilho na audit_v2 | o que foi feito |
|---|---|---|
| Unificação dos atores telefônicos pendentes da Caixa | N-01, N-02, P-03, F-12 | As duas linhas “URA específica da Caixa para seguro-desemprego” e “canal telefônico da Caixa para benefícios ao cidadão” foram fundidas em um único ator: **canal telefônico/URA da Caixa para Seguro-Desemprego ou pagamento do benefício**. Como não foi confirmada fonte oficial da Caixa com número específico para a URA do Seguro-Desemprego, o ator permanece como **pendente**. |
| Remoção de números 0800 não verificados | N-03, P-03, F-12 | A v3 remove qualquer menção a números candidatos não confirmados. O relatório passa a registrar apenas a lacuna: não foi localizada fonte pública oficial que identifique o número da Caixa para URA específica do Seguro-Desemprego. |
| Eliminação da categoria híbrida “humano/IA” | N-02 | A tabela não usa mais “humano/IA”. O tipo foi padronizado em categorias não híbridas: **humano**, **IA/sistema**, **documento/instrumento** ou **fundo/instrumento financeiro**. |
| Padronização dos níveis de evidência | N-06 | Foram eliminados rótulos ad hoc como “fato comprovado indiretamente” e “evidência normativa”. A v3 usa apenas quatro níveis: **fato comprovado**, **evidência indireta**, **inferido** e **pendente**. |
| Delimitação entre MTE e Secretaria de Trabalho | N-05 | O MTE foi mantido como ator institucional responsável pelo serviço. A “Secretaria de Trabalho/instância julgadora” não aparece mais como ator autônomo separado, pois a fonte pública consultada não delimita claramente essa unidade operacional. A função de recurso/revisão foi incorporada ao ator MTE/sistema de recurso administrativo. |
| Correção temporal sobre GFIP e eSocial | N-04, F-09, P-05 | A v3 registra que a Resolução CODEFAT nº 957/2022 ainda menciona GFIP, mas ressalva que, no contexto operacional de 2026, o eSocial tende a ser o meio dominante para a maior parte dos empregadores. A GFIP permanece como ator documental/histórico ou residual, não como canal primário presumido. |
| Esclarecimento sobre GRF | F-09, P-05 | A v3 evita dizer que o GRF é uma “base consultável em tempo real”. O texto agora explica que a resolução cita a Guia de Recolhimento do FGTS como meio/sistema acessível, mas o mecanismo operacional pode ser: consulta a histórico/registro no sistema FGTS da Caixa ou apresentação documental. Como a fonte não detalha o mecanismo, a evidência foi rebaixada para **evidência indireta**. |
| Rebaixamento da conta gov.br Bronze/Prata/Ouro | F-10, P-01 | A exigência “Bronze, Prata ou Ouro” deixou de ser tratada como fato operacional comprovado. A v3 a classifica como **evidência indireta**, pois está no cadastro oficial do serviço no gov.br, mas não foi confirmada em teste de produção. |
| Reclassificação do SINE-Fácil | N-07, P-02 | O SINE-Fácil foi mantido como item citado pela FAQ oficial, mas com status operacional **não confirmado em 2026**. Ele não é tratado como canal ativo comprovado; passa a ser evidência de possível desalinhamento documental entre FAQ e canais atuais. |
| Ressalva de vigência da Resolução CODEFAT nº 957/2022 | P-04 | A v3 registra que a página oficial do serviço ainda lista a Resolução CODEFAT nº 957/2022 como legislação aplicável. Não foi confirmada, nesta etapa, resolução superveniente que a substitua integralmente; por cautela, a vigência é tratada como **fato comprovado quanto à citação no serviço**, mas com ressalva de verificação jurídica final. |
| Recalibração do escopo do relatório | F-02 | O título e o resumo deixam claro que o produto é um mapa de jornada com **foco pretendido na URA da Caixa**, mas, pela falta de evidência pública sobre a URA, o resultado final é principalmente um **mapa do ecossistema do Seguro-Desemprego e da camada de pagamento da Caixa**, com lacuna explícita sobre a URA. |

---

# 1. Resumo executivo

Esta v3 final consolida a pesquisa sobre a jornada do cidadão no atendimento ao Seguro-Desemprego com foco pretendido na URA da Caixa. O principal achado é negativo, mas metodologicamente importante: **as fontes públicas oficiais consultadas não documentam uma URA específica da Caixa para Seguro-Desemprego**, nem número, menu, árvore de decisão, fila, fornecedor, uso de reconhecimento de voz, classificador de intenção, NLP ou transbordo para atendente.

A página oficial do serviço “Solicitar o Seguro-Desemprego”, no gov.br, identifica o serviço como pertencente ao **Ministério do Trabalho e Emprego (MTE)**, informa o **telefone 158** como teleatendimento para dúvidas, reclamações e sugestões, e lista canais digitais como Portal de Serviços e Carteira de Trabalho Digital. A mesma página informa que o recebimento do benefício pode ocorrer por conta bancária informada pelo trabalhador, conta poupança CAIXA, poupança social digital CAIXA, terminais de autoatendimento, lotéricas, casas de conveniência e agências da CAIXA.

Assim, a Caixa aparece com evidência pública direta sobretudo como **agente pagador e rede de pagamento**, e não como operadora pública comprovada de uma URA específica para habilitação, deferimento, recurso ou análise do Seguro-Desemprego. A separação institucional é central: o **158 é canal do MTE/Alô Trabalho**, enquanto a **Caixa participa da etapa de pagamento**.

A meta de “100% de resolução remota” é tratada como **premissa estratégica do enunciado do trabalho**, não como meta oficial localizada em documento público. As fontes oficiais mostram que o serviço já possui forte digitalização, mas ainda preserva exceções presenciais: impossibilidade de uso das plataformas digitais, atendimento em SRT/SINE, divergências de dados, empregado doméstico em certos fluxos, ausência de internet e falhas de pagamento.

A Resolução CODEFAT nº 957/2022 é a principal fonte normativa usada nesta pesquisa, pois está listada como legislação aplicável na página oficial do serviço. A resolução estabelece que os critérios de habilitação são aferidos automaticamente pelo sistema seguro-desemprego com base em informações prestadas por empregadores e acessíveis em meios e sistemas como CNIS, Guia de Recolhimento do FGTS, GFIP, eSocial e documento judicial.

A DATAPREV é incorporada como ator relevante porque sua página institucional informa que a empresa é responsável pela guarda e gestão do CNIS, que é base central para concessão automática de direitos sociais.

A tabela principal desta v3 deve ser lida como um **mapa de atores do ecossistema do serviço**, com uma camada telefônica/URA explicitamente incompleta. O resultado mais útil para desenho de serviço é justamente a identificação da lacuna: antes de redesenhar uma URA da Caixa para Seguro-Desemprego, é necessário confirmar se ela existe como canal próprio, qual número a aciona, qual escopo resolve e quais demandas ficam com MTE/158.

---

# 2. Metodologia e fontes consultadas

## 2.1 Fontes priorizadas

Foram priorizadas fontes públicas oficiais brasileiras:

1. Página gov.br “Solicitar o Seguro-Desemprego”.  
   URL: https://www.gov.br/pt-br/servicos/solicitar-o-seguro-desemprego

2. FAQ gov.br “Perguntas Frequentes — Seguro-Desemprego”.  
   URL: https://www.gov.br/pt-br/temas/perguntas-frequentes-seguro-desemprego

3. Resolução CODEFAT nº 957, de 21 de setembro de 2022.  
   URL: https://portalfat.mte.gov.br/wp-content/uploads/2022/09/Resolucao-no-957-de-21-de-setembro-de-2022.pdf

4. Página institucional da DATAPREV.  
   URL: https://www.dataprev.gov.br/conheca-dataprev-quem-somos/empresa

## 2.2 Níveis de evidência

A v3 usa exclusivamente os quatro níveis abaixo:

| nível de evidência | significado |
|---|---|
| fato comprovado | ator, canal, regra ou sistema explicitamente citado em fonte pública oficial consultada |
| evidência indireta | a fonte pública cita o item, mas não comprova integralmente seu funcionamento operacional na jornada |
| inferido | ator plausível em arquitetura de atendimento, mas sem fonte pública direta |
| pendente | item central para o objeto da pesquisa, mas não confirmado nas fontes consultadas |

## 2.3 Tipos de ator

Para evitar a inconsistência “humano/IA”, a v3 usa tipos não híbridos:

| tipo | significado |
|---|---|
| humano | cidadão, atendente, equipe, órgão, conselho, unidade administrativa ou organização composta por pessoas |
| IA/sistema | sistema digital, canal automatizado, base de dados, integração, motor de regra, infraestrutura ou canal não humano |
| documento/instrumento | documento jurídico, guia, formulário ou evidência documental usada no processo |
| fundo/instrumento financeiro | fundo financeiro ou mecanismo orçamentário-contábil |

## 2.4 Escopos usados na tabela

Para resolver a deriva de escopo apontada na auditoria, cada ator é descrito por camada:

| camada | significado |
|---|---|
| URA/telefonia | canal telefônico, URA, teleatendimento, roteamento ou atendimento por voz |
| programa | habilitação, requerimento, recurso, legislação, bases e gestão do Seguro-Desemprego |
| pagamento | crédito, saque, conta, Cartão Cidadão, rede Caixa |
| controle | ouvidoria, fiscalização, auditoria, reclamação ou controle social |
| exceção | documento judicial, AGU, Judiciário ou comprovação excepcional |

---

# 3. Delimitação institucional: MTE, Caixa e 158

O **158** é tratado nesta v3 como canal telefônico do **MTE/Alô Trabalho**, não como canal da Caixa. A página oficial do serviço informa “Telefone 158” como canal de prestação e, em outra seção, orienta que dúvidas, reclamações ou sugestões sejam encaminhadas ao teleatendimento no número 158. A própria página identifica o serviço como sendo do Ministério do Trabalho e Emprego.

A **Caixa Econômica Federal** aparece na página oficial principalmente na etapa de recebimento: depósito em conta poupança de titularidade do trabalhador identificada na CAIXA, depósito em conta poupança social digital da CAIXA, terminais de autoatendimento, lotéricas, casas de conveniência e agências da CAIXA.

O **canal telefônico/URA da Caixa para Seguro-Desemprego ou pagamento do benefício** permanece como lacuna. Esta v3 não informa números candidatos não verificados. Para projeto real, a primeira ação de pesquisa operacional deve ser obter, em fonte oficial da Caixa ou por interlocução institucional, o número correto, a árvore de URA, o escopo de atendimento e a taxa de resolução.

---

# 4. Jornada do cidadão

## 4.1 Antes do atendimento

O cidadão entra na jornada após dispensa involuntária, normalmente em situação de urgência financeira. Suas perguntas principais são:

- Tenho direito ao Seguro-Desemprego?
- Como solicito?
- Qual documento preciso?
- Onde acompanho?
- Quando recebo?
- Por que minha parcela não caiu?
- Preciso ir presencialmente?

A página oficial informa que o trabalhador precisa do Documento do Requerimento do Seguro-Desemprego, recebido do empregador no momento da dispensa sem justa causa, e do CPF.

Pontos de contato antes da ligação ou solicitação:

| ponto de contato | papel | nível de evidência |
|---|---|---|
| empregador | entrega requerimento e transmite dados necessários | fato comprovado |
| Portal de Serviços do MTE | entrada web para solicitar e acompanhar | fato comprovado |
| Carteira de Trabalho Digital | canal móvel para solicitar e acompanhar | fato comprovado |
| FAQ gov.br | orientação geral e dúvidas recorrentes | fato comprovado |
| telefone 158/MTE | teleatendimento para dúvidas e orientações | fato comprovado |
| SRT/SINE | fallback presencial quando digital não resolve | fato comprovado |
| Caixa | rede de pagamento após deferimento | fato comprovado |
| URA Caixa específica para Seguro-Desemprego | possível canal pretendido no enunciado, mas não documentado publicamente | pendente |

## 4.2 Durante o atendimento

A jornada digital confirmada ocorre pelo Portal de Serviços do MTE ou pelo aplicativo Carteira de Trabalho Digital. O cidadão autentica-se com conta gov.br, informa ou confirma dados do requerimento e acompanha a liberação.

A página oficial informa que a conta gov.br pode ser Bronze, Prata ou Ouro. Nesta v3, porém, isso é classificado como **evidência indireta**, porque é informação do cadastro oficial do serviço, mas não foi validada em ambiente de produção com conta Bronze real.

A decisão de habilitação é fortemente automatizada. A Resolução CODEFAT nº 957/2022 estabelece que os critérios exigidos para habilitação serão aferidos de forma automática pelo sistema seguro-desemprego com base em informações prestadas pelos empregadores e acessíveis por CNIS, Guia de Recolhimento do FGTS, GFIP, eSocial ou documento judicial.

Quando há inconsistência de dados, a resolução assegura revisão mediante solicitação por recurso.

## 4.3 Depois do atendimento

Depois do deferimento, a jornada migra para pagamento. A página oficial informa a seguinte ordem de recebimento:

1. depósito em conta e banco informados pelo trabalhador;
2. depósito em conta poupança de titularidade do trabalhador identificada na CAIXA;
3. depósito em conta poupança social digital da CAIXA;
4. terminais de autoatendimento, lotéricas e casas de conveniência da CAIXA com Cartão Cidadão;
5. agências da CAIXA com documento de identificação e CPF.

Se a conta está incorreta, é conjunta, é conta salário, não é de titularidade do trabalhador ou apresenta impedimento, a Caixa é autorizada a disponibilizar o benefício pelas rotas seguintes. Isso mostra que a camada de pagamento é uma importante fonte de fricção.

---

# 5. Tabela principal de atores

| ator | tipo | papel na jornada | ponto de entrada | ponto de saída | evidência/fonte |
|---|---|---|---|---|---|
| cidadão trabalhador requerente | humano | Usuário central da jornada; solicita, acompanha, recorre e recebe o benefício. Camada: cidadão. | dispensa sem justa causa | resolução remota, resolução parcial ou presencial | fato comprovado — página oficial do serviço |
| empregador | humano | Entrega requerimento e transmite informações trabalhistas que alimentam a decisão automática. Camada: programa. | desligamento do trabalhador | transmissão/entrega do requerimento | fato comprovado — página oficial e Resolução CODEFAT nº 957/2022 |
| MTE — Ministério do Trabalho e Emprego | humano | Órgão responsável pelo serviço, seus canais oficiais, orientação e governança administrativa. Camada: programa/telefonia. | desenho e prestação do serviço | orientação, decisão, recurso ou encaminhamento | fato comprovado — página oficial identifica o serviço como do MTE |
| 158 / Alô Trabalho / teleatendimento do MTE | humano | Canal telefônico oficial do MTE para dúvidas, reclamações e sugestões; não é canal da Caixa. Camada: URA/telefonia MTE. | ligação do cidadão ao 158 | orientação, agendamento, encaminhamento ou encerramento | fato comprovado — página oficial cita “Telefone 158” |
| canal telefônico/URA da Caixa para Seguro-Desemprego ou pagamento do benefício | IA/sistema | Canal pretendido pelo objeto da pesquisa, mas sem número, menu ou arquitetura confirmados em fonte pública. Camada: URA/telefonia Caixa. | suposta ligação para canal Caixa | desconhecido | pendente — não localizado em fonte pública oficial consultada; números não verificados foram removidos |
| Portal de Serviços do MTE | IA/sistema | Canal web para solicitar e acompanhar o Seguro-Desemprego. Camada: programa/digital. | acesso web pelo cidadão | solicitação, acompanhamento, recurso ou erro | fato comprovado — página oficial |
| conta gov.br | IA/sistema | Autenticação para acesso ao serviço digital. Camada: identidade digital. | início do acesso digital | autenticação ou falha | evidência indireta — página oficial informa Bronze/Prata/Ouro, mas produção não foi testada |
| Carteira de Trabalho Digital | IA/sistema | Canal móvel oficial para solicitação e acompanhamento. Camada: programa/digital. | acesso pelo app | solicitação, acompanhamento, notificação | fato comprovado — página oficial e Resolução CODEFAT nº 957/2022 |
| SINE-Fácil | IA/sistema | Canal citado pela FAQ, mas com status operacional não confirmado em 2026. Camada: programa/digital. | eventual acesso pelo cidadão | indeterminado | evidência indireta — FAQ cita, mas operação atual não confirmada |
| sistema seguro-desemprego | IA/sistema | Motor de habilitação, notificação, impedimento e revisão. Camada: decisão automática. | requerimento e dados do empregador | deferimento, impedimento, notificação, recurso ou pagamento | fato comprovado — Resolução CODEFAT nº 957/2022 |
| CNIS | IA/sistema | Base/meio de dados usado para aferição automática de critérios. Camada: dados. | consulta pelo sistema seguro-desemprego | retorno de vínculos/salários/dados | fato comprovado — art. 4º, §1º, da Resolução CODEFAT nº 957/2022 |
| DATAPREV | IA/sistema | Empresa pública responsável pela guarda e gestão do CNIS; ator crítico para qualidade dos dados. Camada: dados/infraestrutura. | manutenção e disponibilização do CNIS | dados usados em concessão automática | fato comprovado — página institucional da DATAPREV |
| Guia de Recolhimento do FGTS | documento/instrumento | Meio citado na resolução para acesso a informações do empregador; mecanismo operacional de consulta não detalhado. Pode envolver histórico no sistema FGTS da Caixa ou apresentação documental. Camada: dados/documentos. | aferição de informações do vínculo | retorno informacional/documental | evidência indireta — resolução cita o meio, mas não detalha o mecanismo |
| GFIP | documento/instrumento | Meio declaratório citado na resolução; em 2026 deve ser lido com ressalva temporal, pois o eSocial substituiu majoritariamente a GFIP para grande parte dos empregadores. Camada: dados/documentos. | aferição de dados históricos/residuais | retorno documental/informacional | evidência indireta — resolução cita GFIP, mas operação corrente em 2026 exige ressalva |
| eSocial | IA/sistema | Sistema de escrituração digital usado para dados fiscais, previdenciários e trabalhistas. Camada: dados. | consulta pelo sistema seguro-desemprego | retorno de dados trabalhistas | fato comprovado — Resolução CODEFAT nº 957/2022 |
| documento judicial | documento/instrumento | Evidência documental de vínculo, datas, remuneração e ocupação em situações excepcionais. Camada: exceção. | inconsistência ou disputa de vínculo | aceitação, exigência ou rejeição | fato comprovado — Resolução CODEFAT nº 957/2022 |
| Poder Judiciário | humano | Origem de sentença, decisão liminar, antecipação de tutela ou documento judicial de igual valor. Camada: exceção. | litígio ou disputa de vínculo | documento judicial usado no processo | evidência indireta — resolução cita documentos judiciais, mas não detalha interação direta do Judiciário com o sistema |
| AGU / órgão jurídico competente | humano | Atesta força executória de documento judicial quando aplicável. Camada: exceção jurídica. | apresentação de documento judicial | atesto de força executória | fato comprovado — art. 7º da Resolução CODEFAT nº 957/2022 |
| Superintendências Regionais do Trabalho — SRT | humano | Atendimento presencial, correção de casos, suporte por e-mail e fallback quando digital não resolve. Camada: programa/presencial. | impossibilidade digital, divergência, doméstico ou recurso | protocolo, correção, orientação ou encaminhamento | fato comprovado — página oficial e Resolução CODEFAT nº 957/2022 |
| e-mails corporativos das SRT | humano | Canal assíncrono operado por equipes/servidores das SRT. Camada: atendimento assíncrono. | envio de e-mail pelo cidadão | resposta, orientação ou encaminhamento | fato comprovado — página oficial lista e-mails das SRT |
| unidades SINE | humano | Atendimento presencial/conveniado para requerimento quando digital é inviável e para suporte em divergências. Camada: programa/presencial. | impossibilidade digital ou divergência | protocolo, correção ou orientação | fato comprovado — Resolução CODEFAT nº 957/2022 |
| telefone de agência do trabalho estadual | humano | Canal telefônico local complementar listado no serviço. Camada: telefonia local. | dúvida do cidadão | orientação local | fato comprovado — página oficial lista telefone de agência do trabalho |
| recurso administrativo do Seguro-Desemprego | IA/sistema | Fluxo digital/presencial de contestação de indeferimento, suspensão ou cancelamento. Camada: revisão. | decisão desfavorável ou inconsistência | deferimento, indeferimento ou manutenção da decisão | fato comprovado — Resolução CODEFAT nº 957/2022 |
| CODEFAT | humano | Conselho deliberativo que edita normas do programa. Camada: governança. | formulação normativa | resolução e diretrizes | fato comprovado — Resolução CODEFAT nº 957/2022 |
| FAT — Fundo de Amparo ao Trabalhador | fundo/instrumento financeiro | Fundo que financia o programa e estrutura a camada financeira do benefício. Camada: financiamento. | disponibilidade orçamentária | repasse/pagamento/restituição | fato comprovado — Lei nº 7.998/1990 e Resolução CODEFAT nº 957/2022 |
| Caixa Econômica Federal — agente pagador | humano | Executa a etapa de pagamento do benefício, disponibilizando crédito ou canais de saque. Camada: pagamento. | benefício deferido | crédito, saque, devolução ou orientação | fato comprovado — página oficial descreve rotas de pagamento via CAIXA |
| conta bancária indicada pelo trabalhador | IA/sistema | Primeira rota de pagamento remoto. Camada: pagamento. | deferimento com dados bancários válidos | crédito ou falha de depósito | fato comprovado — página oficial |
| conta poupança CAIXA | IA/sistema | Rota de pagamento quando há poupança CAIXA de titularidade do trabalhador. Camada: pagamento. | ausência ou falha de conta informada | crédito em poupança CAIXA | fato comprovado — página oficial |
| poupança social digital CAIXA | IA/sistema | Rota de pagamento digital quando aplicável. Camada: pagamento. | ausência/falha de outras contas | crédito em poupança social digital | fato comprovado — página oficial |
| Cartão Cidadão | documento/instrumento | Instrumento de saque físico em terminais, lotéricas e conveniências. Camada: pagamento. | ausência de crédito em conta | saque ou falha de saque | fato comprovado — página oficial |
| terminais de autoatendimento da CAIXA | IA/sistema | Canal físico/sistêmico de saque. Camada: pagamento físico. | uso do Cartão Cidadão | saque ou necessidade de agência | fato comprovado — página oficial |
| lotéricas e casas de conveniência da CAIXA | IA/sistema | Canais físicos/conveniados de saque. Camada: pagamento físico. | uso do Cartão Cidadão | saque ou necessidade de agência | fato comprovado — página oficial |
| agências da CAIXA | humano | Fallback presencial para saque, pagamento ou orientação quando canais digitais/físicos falham. Camada: pagamento presencial. | falha de crédito/saque ou ausência de rota digital | pagamento, orientação ou nova tentativa | fato comprovado — página oficial |
| Fala.BR / Ouvidoria / CGU | humano | Canal de reclamação, denúncia, elogio e sugestão. Camada: controle. | insatisfação ou irregularidade | manifestação registrada e tratada | fato comprovado — página oficial lista links de ouvidoria |
| motor de roteamento telefônico / ACD | IA/sistema | Distribuiria chamadas em uma central telefônica, caso a URA Caixa específica exista. Camada: URA/telefonia. | chamada telefônica | fila, atendente, autosserviço ou abandono | inferido — típico de call center, sem fonte pública no objeto |
| reconhecimento automático de fala / ASR | IA/sistema | Capturaria fala do cidadão em URA moderna, se adotado. Camada: URA/IA. | fala do cidadão | transcrição, erro ou transferência | inferido — não comprovado em fonte pública |
| classificador de intenção / NLP | IA/sistema | Classificaria motivo de contato para autosserviço ou roteamento, se adotado. Camada: URA/IA. | fala/texto do cidadão | resposta, transbordo ou erro | inferido — não comprovado em fonte pública |
| atendente humano da Caixa em central telefônica | humano | Poderia orientar sobre pagamento, conta, Cartão Cidadão ou saque, mas não foi confirmado como célula do Seguro-Desemprego. Camada: pagamento/telefonia. | chamada ou transferência | orientação ou encaminhamento | inferido — sem documentação pública específica localizada |
| supervisor/gerente de fila/qualidade | humano | Geriria fila, qualidade e supervisão de central telefônica, se houver operação específica. Camada: bastidor. | operação de central | ajuste, auditoria ou melhoria | inferido — típico de call center, sem fonte pública direta |
| fornecedor de URA/telefonia/IA | humano | Poderia prover tecnologia de telefonia, URA, speech, CRM ou IA, se contratado. Camada: bastidor tecnológico. | contratação/implantação | operação/suporte | inferido — contratos específicos não localizados nesta etapa |

---

# 6. Desfechos da jornada

| desfecho | descrição | atores-chave | evidência |
|---|---|---|---|
| resolução remota | O cidadão solicita pelo portal/app, autentica-se, dados são consistentes, sistema habilita e pagamento ocorre por conta ou poupança digital. | cidadão, gov.br, Portal MTE, Carteira de Trabalho Digital, sistema seguro-desemprego, CNIS, eSocial, Caixa agente pagador | fato comprovado |
| resolução parcial | O cidadão registra solicitação ou recurso, mas depende de análise, correção de dados, documentos ou atualização de bases. | cidadão, MTE, sistema seguro-desemprego, SRT, SINE, DATAPREV, documentos | fato comprovado |
| encaminhamento presencial | O atendimento remoto não resolve e o cidadão precisa ir à SRT, SINE, agência do trabalho ou agência da Caixa. | cidadão, SRT, SINE, agências Caixa, 158/MTE | fato comprovado |
| lacuna de telefonia Caixa | O cidadão tenta ou poderia tentar contato telefônico com a Caixa sobre pagamento, mas não há fonte pública confirmando número ou URA específica do Seguro-Desemprego. | cidadão, Caixa, eventual central telefônica Caixa | pendente |

---

# 7. Pontos de fricção, falhas e gargalos

## 7.1 Opacidade da URA da Caixa

A principal fricção do objeto original é a ausência de documentação pública da URA da Caixa para Seguro-Desemprego. Não há número oficial confirmado nesta pesquisa, nem descrição da arquitetura telefônica.

**Impacto:** impede desenhar com precisão a jornada de voz, identificar menus, medir abandono, avaliar resolutividade ou separar demandas da Caixa e do MTE.

## 7.2 Confusão institucional MTE x Caixa

O cidadão tende a associar o Seguro-Desemprego à Caixa porque a Caixa paga. Porém, habilitação, requerimento, recurso e análise pertencem ao ecossistema MTE/sistema seguro-desemprego.

**Impacto:** chamadas podem ser direcionadas ao ator errado, gerando frustração, transferência e encaminhamento presencial.

## 7.3 Dependência de bases administrativas

A habilitação automática depende de dados do empregador e de sistemas/meios como CNIS, GRF, GFIP, eSocial e documentos judiciais.

**Impacto:** qualquer divergência ou atraso de dados pode gerar impedimento, notificação, recurso ou comparecimento.

## 7.4 Qualidade e governança do CNIS

A DATAPREV deve ser considerada ator crítico porque guarda e gere o CNIS. Se o CNIS não reflete corretamente vínculos, salários ou datas, a decisão automática pode falhar.

**Impacto:** a fricção de dados deixa de ser abstrata e passa a ter endereço institucional.

## 7.5 GFIP em transição histórica

A resolução ainda cita GFIP, mas, em 2026, a arquitetura real tende a estar muito mais apoiada no eSocial para empregadores correntes.

**Impacto:** projetos de integração não devem assumir GFIP como meio primário sem validação operacional.

## 7.6 GRF como mecanismo pouco claro

A Guia de Recolhimento do FGTS é citada na norma, mas a norma não esclarece se a aferição ocorre por histórico do sistema FGTS, base da Caixa, documento apresentado ou outra integração.

**Impacto:** a expressão “consulta automática” deve ser usada com cautela.

## 7.7 Conta gov.br: nível formal vs. produção

O cadastro oficial do serviço informa Bronze, Prata ou Ouro, mas a v3 não confirma em produção se Bronze de fato permite todas as transações.

**Impacto:** eventual exigência real superior criaria barreira de acesso remoto.

## 7.8 SINE-Fácil com status operacional não confirmado

A FAQ cita SINE-Fácil, mas a página principal enfatiza Carteira de Trabalho Digital. A v3 não confirma se SINE-Fácil está ativo em 2026.

**Impacto:** pode haver desalinhamento documental ou referência a canal obsoleto.

## 7.9 Última milha do pagamento

Mesmo com requerimento digital, o cidadão pode terminar em terminal, lotérica, correspondente ou agência da Caixa se houver problema de conta.

**Impacto:** a resolução remota pode falhar depois do deferimento, na etapa de pagamento.

---

# 8. Oportunidades de melhoria para 100% de resolução remota

Como “100% remoto” é premissa do trabalho, não meta oficial localizada, as oportunidades abaixo são propostas analíticas.

| fricção | oportunidade | atores envolvidos | contribuição para resolução remota |
|---|---|---|---|
| URA Caixa não documentada | Levantar e publicar internamente/externamente número, árvore de URA, escopo e taxa de resolução | Caixa, MTE, fornecedor de telefonia | permite redesenhar o canal com base real |
| MTE x Caixa confundidos | Separar roteiros: 158/MTE para habilitação e recurso; Caixa para pagamento e saque | MTE, Caixa | reduz transferência e orientação errada |
| divergência de dados | Informar ao cidadão qual dado diverge, de qual base vem e quem pode corrigir | MTE, DATAPREV, empregador | transforma erro genérico em ação remota específica |
| CNIS/DATAPREV | Criar governança de qualidade de dados com trilha de correção remota | DATAPREV, MTE, empregador | reduz necessidade de recurso presencial |
| GRF/GFIP/eSocial | Documentar a arquitetura real de dados em 2026 | MTE, Caixa, DATAPREV, Receita/eSocial | evita integração com fonte obsoleta ou mal definida |
| conta gov.br | Testar e comunicar nível mínimo real de autenticação | gov.br, MTE | evita barreira inesperada |
| SINE-Fácil | Atualizar FAQ e remover canal obsoleto, se confirmado | MTE, gov.br | reduz orientação errada |
| falha de pagamento | Permitir correção remota da conta e aviso ativo de falha de crédito | Caixa, MTE | evita ida à agência |
| exceções documentais | Criar esteira digital para documentos judiciais e análise remota | MTE, AGU, SRT | reduz presencial em casos complexos |
| falta de acesso digital | Oferecer videoatendimento ou atendimento assistido remoto | MTE, SRT, Caixa | substitui parte do presencial |

---

# 9. Lacunas de evidência

1. **Número e arquitetura da URA da Caixa:** não confirmados em fonte pública oficial nesta pesquisa.

2. **Canal telefônico da Caixa para pagamento do Seguro-Desemprego:** não confirmado com URL oficial específica. A v3 remove números não verificados.

3. **Status operacional do SINE-Fácil em 2026:** não confirmado. A FAQ o cita, mas isso não prova que o aplicativo esteja ativo.

4. **Nível real da conta gov.br em produção:** a página oficial informa Bronze/Prata/Ouro, mas a v3 não testou conta Bronze real.

5. **Vigência plena da Resolução CODEFAT nº 957/2022:** a página oficial ainda a lista como legislação do serviço; não foi localizada nesta etapa resolução superveniente que substitua integralmente seu conteúdo, mas a verificação jurídica definitiva permanece recomendada.

6. **Mecanismo operacional da GRF:** a resolução cita a Guia de Recolhimento do FGTS, mas não detalha se a aferição ocorre por base/histórico da Caixa, documento apresentado ou integração específica.

7. **Uso de IA, NLP, ASR ou roteamento algorítmico na Caixa:** não comprovado em fonte pública para Seguro-Desemprego.

---

# 10. Hipóteses para investigação futura

1. A jornada telefônica oficialmente documentada do Seguro-Desemprego está concentrada no **MTE/158**, enquanto a Caixa atua na etapa de pagamento.

2. A Caixa pode receber demandas telefônicas de cidadãos sobre Seguro-Desemprego por associação com o pagamento, mas provavelmente não resolve habilitação, deferimento ou recurso.

3. O maior obstáculo ao 100% remoto não é a solicitação inicial, mas a resolução de exceções: divergência de dados, falhas de conta, documentos judiciais, empregado doméstico, acesso gov.br e bases inconsistentes.

4. A DATAPREV é ator indispensável para qualquer melhoria de qualidade de dados porque guarda e gere o CNIS.

5. A referência a GFIP na norma deve ser interpretada como componente histórico/residual em 2026, com validação operacional antes de qualquer desenho técnico.

6. A referência ao SINE-Fácil na FAQ pode representar desalinhamento documental, canal obsoleto ou manutenção parcial não evidenciada.

---

# 11. Referências

1. Brasil. gov.br. **Solicitar o Seguro-Desemprego**.  
   https://www.gov.br/pt-br/servicos/solicitar-o-seguro-desemprego

2. Brasil. gov.br. **Perguntas Frequentes — Seguro-Desemprego**.  
   https://www.gov.br/pt-br/temas/perguntas-frequentes-seguro-desemprego

3. CODEFAT. **Resolução nº 957, de 21 de setembro de 2022**.  
   https://portalfat.mte.gov.br/wp-content/uploads/2022/09/Resolucao-no-957-de-21-de-setembro-de-2022.pdf

4. DATAPREV. **Empresa — Quem somos**.  
   https://www.dataprev.gov.br/conheca-dataprev-quem-somos/empresa

---

# 12. Nota final de uso

Esta v3 deve ser usada como insumo de desenho de serviço com uma cautela explícita: ela **não comprova a existência pública de uma URA específica da Caixa para Seguro-Desemprego**. Para avançar em projeto operacional, a próxima etapa recomendada é obter, por fonte oficial da Caixa, contrato, manual interno, teste de chamada ou entrevista com gestores, a arquitetura real do atendimento telefônico relacionado ao pagamento do Seguro-Desemprego.
