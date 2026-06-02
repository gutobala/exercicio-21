# Auditoria — Assistente 2 · audit_v1 (sobre a v1)

- **Ferramenta:** Claude (Sonnet 4.6) — **modelo diferente do Assistente 1 (requisito da rubrica)**
- **Data:** 2026-06-02
- **Link da conversa:** (https://claude.ai/share/ed610bd6-d5cc-4a4a-9e09-e3180fc827b5)

---

# Auditoria da Pesquisa sobre Jornada do Seguro-Desemprego pela URA da Caixa

## Falhas Identificadas

---

### F-01 — ATRIBUIÇÃO INCORRETA (grave)

**Trecho:**
> "central 158 e teleatendimento oficial | humano | orientação, dúvidas, reclamações e, em algumas orientações, agendamento para presencial | [...] **Fato comprovado** — o serviço oficial informa 'Telefone 158' e 'teleatendimento'; a FAQ vincula o 158 ao agendamento presencial."

**Tipo:** Atribuição incorreta + confusão de objeto

**Justificativa:** O 158 (Alô Trabalho) é operado pelo **MTE/Secretaria de Trabalho**, não pela Caixa Econômica Federal. É uma central de orientação trabalhista, não um canal de pagamento. A Caixa opera seus próprios canais telefônicos (centrais distintas com numeração própria, como o 0800 726 0101 para serviços ao cidadão). O objeto declarado da pesquisa é a "URA da Caixa" — mas o único canal telefônico analisado com evidência ("Fato comprovado") pertence ao MTE. A URA da Caixa, entidade que deveria ser o núcleo do trabalho, sequer é identificada por número ou descrição. A pesquisa confunde dois sistemas distintos, operados por instituições distintas, para finalidades distintas, e trata o canal do MTE como se fosse ou equivalesse ao canal da Caixa.

---

### F-02 — DERIVA DE ESCOPO (grave)

**Trecho:**
> "este relatório [...] **não detalha publicamente a arquitetura da URA da Caixa**, seus modelos de IA, regras de roteamento telefônico, fornecedores, SLAs, taxonomia de intents ou desenho de fila."

Combinado com o fato de que, dos 34 atores mapeados na tabela principal, apenas 6 têm qualquer relação com telefonia ou URA ("URA telefônica do atendimento", "atendente humano telefônico", "roteador de chamadas/ACD", "ASR", "classificador de intenção/NLP", "CRM e base de conhecimento do atendente") — e todos os seis são **"Inferido"**, sem fonte.

**Tipo:** Deriva de escopo

**Justificativa:** A pesquisa reconhece no parágrafo de abertura que a URA da Caixa é opaca nas fontes públicas, e então preenche o vácuo mapeando o ecossistema normativo, digital e presencial do Seguro-Desemprego (CODEFAT, FAT, CNIS, eSocial, GFIP, Portal MTE, SINE, SRT, Casa do Trabalhador, Fala.BR etc.). Esses atores são relevantes para o programa, mas estão a dois ou três graus de distância da interação telefônica com a URA da Caixa. A pesquisa entrega um mapeamento de ecossistema de programa social quando foi solicitado um mapeamento de jornada telefônica/URA. A substituição de objeto não é sinalizada com clareza suficiente para quem precisar usar o material como insumo de projeto de URA.

---

### F-03 — ERRO DE CLASSIFICAÇÃO (FAT como "humano")

**Trecho:**
> "FAT | **humano** | financia o pagamento do benefício e repassa recursos ao agente pagador | disponibilização orçamentário-financeira | repasse à CAIXA e restituições | **Fato comprovado** — a Resolução trata do repasse do FAT ao agente pagador."

**Tipo:** Erro de classificação incompatível com a própria metodologia

**Justificativa:** O FAT (Fundo de Amparo ao Trabalhador) é um **fundo financeiro**, não uma organização com quadro de pessoal humano. A metodologia da pesquisa define "IA" como "guarda-chuva para atores não humanos/sistêmicos, inclusive automações baseadas em regras, integrações, portais e instrumentos digitais." Um fundo financeiro é, por definição, um ator sistêmico/financeiro — enquadra-se em "IA" pela própria regra estabelecida, não em "humano". Pela mesma lógica, o CODEFAT (comitê de pessoas deliberando) pode ser "humano"; o FAT (mecanismo orçamentário) não pode.

---

### F-04 — ERRO DE CLASSIFICAÇÃO (terminais, lotéricas e casas de conveniência como "humano")

**Trecho:**
> "terminais de autoatendimento, lotéricas e casas de conveniência da CAIXA | **humano** | rede física de saque/fallback | ausência de crédito em conta ou uso do Cartão Cidadão | saque efetuado ou necessidade de agência"

**Tipo:** Erro de classificação incompatível com a metodologia

**Justificativa:** Terminais de autoatendimento (ATMs), casas lotéricas e casas de conveniência são canais físicos de infraestrutura financeira, não atores humanos no sentido em que a pesquisa usa o termo. Pela metodologia da própria pesquisa, deveriam ser "IA" (sistêmico/não humano), como foram classificados o Portal de Serviços do MTE, o aplicativo Carteira de Trabalho Digital e a poupança social digital — canais de natureza análoga. A inconsistência enfraquece a taxonomia da tabela.

---

### F-05 — ATRIBUIÇÃO INCORRETA (e-mails das SRT como "IA")

**Trecho:**
> "e-mails corporativos das Superintendências Regionais do Trabalho | **IA** | canal assíncrono oficial de contato | envio de e-mail pelo cidadão | resposta/orientação da SRT"

**Tipo:** Atribuição incorreta + inconsistência metodológica

**Justificativa:** O e-mail das SRT é lido e respondido por **servidores humanos** da Superintendência. A pesquisa lista separadamente as "Superintendências Regionais do Trabalho" como "humano" — mas então classifica seu canal de e-mail como "IA". Isso cria uma contradição interna: o mesmo ator institucional (SRT e seus servidores) aparece como "humano" em uma linha e "IA" em outra, dependendo do canal. O canal de e-mail não é um ator independente — é o modo de contato com a SRT humana. Para consistência, deveria ser integrado à linha da SRT ou classificado como "humano". Compare com "telefone da agência do trabalho estadual", corretamente classificado como "humano" por ser operado por pessoas.

---

### F-06 — ATOR RELEVANTE OMITIDO (DATAPREV)

**Trecho correlato:**
> "CNIS | IA | base consultada para aferição automática dos requisitos | consulta automática pelo sistema | retorno de dados para decisão | **Fato comprovado** — explicitamente listado no art. 4º da Resolução CODEFAT nº 957/2022."

**Tipo:** Ator relevante omitido

**Justificativa:** A **DATAPREV** (Empresa de Tecnologia e Informações da Previdência Social) é a empresa pública federal responsável por operar e manter o CNIS e outros sistemas de informações previdenciárias. O CNIS não é uma base que existe por si mesma — é gerida e fornecida pela DATAPREV. Ao listar o CNIS como ator ("Fato comprovado") mas omitir a DATAPREV, a pesquisa apresenta o dado sem o seu guardião institucional. Isso é crítico porque a pesquisa identifica "qualidade e sincronização das bases" como a terceira fricção mais importante da jornada: sem nomear a DATAPREV, a análise de fricção não tem um ator responsável pelo dado divergente do CNIS. A DATAPREV também interfere com eSocial, CNIS e outros sistemas citados — é o nó de integração de dados ausente do mapa.

---

### F-07 — INFERÊNCIA MAL SUPORTADA (Sineatende como "IA" sem evidência do que é)

**Trecho:**
> "Sineatende | **IA** | sistema ou ferramenta digital vinculada ao ecossistema Sine | **entrada não explicitada nas fontes consultadas** | **saída não explicitada nas fontes consultadas** | **Evidência indireta** — o MTE lista oficialmente 'Sineatende' sob Sistema Nacional de Emprego, sem detalhar sua função na página consultada."

**Tipo:** Inferência mal suportada

**Justificativa:** A pesquisa classifica o Sineatende como "IA" sem saber o que é, o que faz, como entra ou sai da jornada. A única evidência é que o nome aparece listado no site do MTE. Atribuir um tipo de ator a uma entidade desconhecida não é "evidência indireta" — é ausência total de evidência para a classificação. A classificação "IA" implica que é um sistema automático, mas poderia igualmente ser uma ferramenta de uso por atendentes humanos (humano). Incluir o ator com essa opacidade sem assumir a incerteza no campo "tipo" é uma inferência que ultrapassa o que as fontes permitem concluir.

---

### F-08 — ATOR CONCEITUALMENTE CONFUSO (AGU + Judiciário + documentos judiciais em uma linha)

**Trecho:**
> "documentos judiciais e interface com AGU/Poder Judiciário | humano | tratam exceções quando a comprovação depende de decisão judicial ou documento executivo | inconsistência ou disputa sobre vínculo/dados | comprovação excepcional aceita ou negada | **Fato comprovado** — a Resolução admite documento judicial e referência a atesto do órgão jurídico competente da AGU."

**Tipo:** Ator conceitualmente confuso + lacuna de evidência

**Justificativa:** Este campo agrega três entidades radicalmente distintas: (1) **documentos judiciais** (instrumentos documentais, não atores); (2) **AGU** (Advocacia-Geral da União — poder Executivo, corpo jurídico de representação da União); (3) **Poder Judiciário** (poder autônomo, separado do Executivo). Nenhum dos três pertence ao mesmo nível de análise. A AGU não julga casos; o Judiciário não emite atestados administrativos; os documentos não agem. Fundir os três em um único ator "humano" com entrada e saída unificadas é conceitualmente incorreto e impede o mapeamento preciso de responsabilidades. Adicionalmente, a afirmação "Fato comprovado" cita a Resolução sem indicar artigo específico para a menção à AGU — o que constitui também uma lacuna de evidência.

---

### F-09 — POSSÍVEL ERRO FACTUAL ("Guia de Recolhimento do FGTS" como ator separado e como "base")

**Trecho:**
> "Guia de Recolhimento do FGTS | IA | base/documento consultado para aferição automática | consulta automática pelo sistema | retorno de dados para decisão | **Fato comprovado** — explicitamente listado no art. 4º da Resolução CODEFAT nº 957/2022."
>
> (seguido da linha separada:)
>
> "GFIP | IA | base/documento consultado para aferição automática | [...] | **Fato comprovado** — explicitamente listado no art. 4º da Resolução CODEFAT nº 957/2022."

**Tipo:** Possível erro factual

**Justificativa:** O **GRF (Guia de Recolhimento do FGTS)** é um documento de pagamento preenchido pelo empregador para recolher contribuições do FGTS — não é uma "base" de dados no sentido em que o CNIS ou o eSocial são. O **GFIP (Guia de Recolhimento do FGTS e de Informações à Previdência Social)** é um instrumento declaratório distinto, também preenchido pelo empregador. A pesquisa cria dois atores separados para o art. 4º, rotulando um como "Guia de Recolhimento do FGTS" e outro como "GFIP". Se o art. 4º da Resolução menciona o **sistema FGTS** (da Caixa) como base de dados — e não especificamente o GRF — então o rótulo "Guia de Recolhimento do FGTS" é uma terminologia imprecisa que pode estar deslocando um documento de arrecadação para o papel de sistema de consulta. A verificação exige leitura direta do art. 4º, mas a inconsistência terminológica é real e merece nota.

---

### F-10 — LACUNA DE EVIDÊNCIA + POSSÍVEL ERRO FACTUAL (nível Bronze da conta gov.br)

**Trecho:**
> "portal gov.br e conta gov.br | IA | autenticação e acesso ao serviço digital | [...] | **Fato comprovado** — a Resolução exige cadastro no portal gov.br; a página do serviço exige conta **Bronze, Prata ou Ouro**."

**Tipo:** Lacuna de evidência + possível erro factual

**Justificativa:** A conta gov.br nível **Bronze** corresponde ao cadastro básico (validação por e-mail) e, em regra, não habilita serviços transacionais como solicitação de benefício previdenciário ou trabalhista — esses tipicamente exigem nível mínimo **Prata** (CPF validado com biometria ou cruzamento de bases). Se a pesquisa afirma que Bronze é suficiente com base na página do serviço, precisa citar a URL e data de acesso. Se a página do serviço de fato lista Bronze como aceitável mas a autenticação em produção requer Prata, há uma inconsistência entre o dado citado e a realidade operacional — que é exatamente o tipo de fricção que a pesquisa se propõe a mapear. A ausência de URL específica impede verificação.

---

### F-11 — LACUNA DE EVIDÊNCIA ("meta estratégica de 100% de resolução remota" sem fonte)

**Trecho:**
> "as próprias fontes oficiais preservam diversos gatilhos de encaminhamento presencial, o que mostra que a **meta estratégica de 100% de resolução remota** ainda não foi atingida no desenho público atual."

E também:

> "Para a **meta de 100% remoto**, as melhorias mais críticas são [...]"

**Tipo:** Lacuna de evidência / afirmação sem fonte

**Justificativa:** A pesquisa trata "100% de resolução remota" como uma meta estratégica estabelecida — mas não cita nenhum documento oficial (decreto, portaria, plano estratégico do MTE, plano de transformação digital do governo federal) que defina esse percentual como objetivo. A afirmação estrutura as recomendações da pesquisa inteira, mas é tratada como pressuposto, não como fato comprovado. Se essa meta não está documentada em fonte oficial, ela é uma inferência analítica da pesquisadora — e deveria ser marcada como tal.

---

### F-12 — ATOR OMITIDO + LACUNA DE EVIDÊNCIA (números e arquitetura da URA da Caixa)

**Trecho (ausência):**
A pesquisa não identifica em nenhum momento o(s) número(s) telefônico(s) que roteiam para a URA da Caixa no contexto do Seguro-Desemprego — nem o 0800, nem o DDG, nem qualquer entrada do canal telefônico da Caixa para esse serviço.

**Tipo:** Ator omitido + lacuna de evidência central para o objeto

**Justificativa:** O objeto declarado é a "URA da Caixa". Para que uma URA exista como ator mapeável, é necessário identificar pelo menos o ponto de entrada (número de telefone) que a aciona. A pesquisa infere a existência de "URA telefônica do atendimento" mas não tenta identificar o número específico por canais públicos (página da Caixa, PROCON, relatórios de transparência). Sem isso, o ator "URA telefônica do atendimento" permanece completamente hipotético — não há nem ponto de entrada validado. Isso aprofunda a deriva de escopo (F-02): a pesquisa não apenas deixa a URA sem arquitetura, como também sem endereço.

---

### F-13 — LACUNA DE EVIDÊNCIA (SINE-Fácil e doméstico presencial sem URL específica)

**Trecho:**
> "a FAQ de seguro-desemprego **ainda fala em SINE-Fácil** e afirma que **o empregado doméstico só pode solicitar presencialmente**"

**Tipo:** Lacuna de evidência

**Justificativa:** São duas afirmações factuais relevantes — que o SINE-Fácil ainda é mencionado (sendo que o app pode ter sido descontinuado ou renomeado) e que a FAQ restringe domésticos ao presencial — usadas como evidência de "inconsistência documental entre canais". Ambas deveriam ter URL, data de acesso e localização exata na FAQ. Sem isso, a afirmação de inconsistência fica sem âncora verificável. Caso a FAQ tenha sido atualizada após a consulta, a pesquisa poderia estar documentando uma fricção que já foi corrigida.

---

## As 3 Falhas Mais Graves (por prioridade)

### 🔴 1ª — F-01: Atribuição do 158 à Caixa

É a falha mais grave porque compromete a integridade do objeto central da pesquisa. O único canal telefônico documentado como "Fato comprovado" pertence ao MTE, não à Caixa. A URA da Caixa — que é o sujeito do trabalho — nunca é identificada por número, operador ou ponto de entrada. Qualquer decisão de projeto ou contratação baseada nesta pesquisa partiria de uma premissa institucional errada sobre quem opera o canal telefônico do Seguro-Desemprego.

---

### 🔴 2ª — F-02: Deriva de escopo (substituição de objeto)

A segunda falha mais grave porque o produto entregue não é o que o objeto pede. Uma pesquisa sobre a "URA da Caixa" que admite não ter encontrado documentação sobre ela e então mapeia 28 de 34 atores alheios à URA entrega um mapeamento de programa, não de canal. Isso é válido como produto derivado, mas precisa ser nomeado como tal — caso contrário, induz o uso incorreto dos resultados em projetos de redesenho de URA/telefonia.

---

### 🔴 3ª — F-06: Omissão da DATAPREV

A terceira falha mais grave porque afeta diretamente a qualidade analítica do diagnóstico de fricções. A pesquisa identifica corretamente que a "qualidade e sincronização das bases" é uma fricção sistêmica central, mas não nomeia a DATAPREV — a entidade operadora do CNIS e co-responsável pela qualidade dos dados que determinam deferimento ou impedimento. Sem a DATAPREV no mapa de atores, a análise de fricção de dados não tem endereço institucional, e as recomendações de melhoria carecem de um interlocutor primário para correção na fonte.
