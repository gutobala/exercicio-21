# Auditoria — Assistente 2 · audit_v2 (sobre a v2)

- **Ferramenta:** Claude (Sonnet 4.6) — mesmo modelo do audit_v1, conversa continuada
- **Data:** 2026-06-02
- **Link da conversa:** https://claude.ai/share/ed610bd6-d5cc-4a4a-9e09-e3180fc827b5

---

# Audit_v2 — Segunda Auditoria da Pesquisa sobre URA da Caixa

---

## 1. Tabela de status das falhas F-01 a F-13

| Falha | Status | Justificativa |
|---|---|---|
| **F-01** — 158 atribuído à Caixa, não ao MTE | **RESOLVIDA** | O 158 passou a ser explicitamente identificado como "Alô Trabalho / MTE" com nota "Não é canal da Caixa". A URA da Caixa foi criada como ator separado, corretamente marcado como "Pendente/em aberto". A separação institucional agora está clara no texto e na tabela. |
| **F-02** — Deriva de escopo | **PARCIAL** | A criação de três camadas analíticas ("URA/telefonia", "programa", "pagamento") com rótulo por ator é uma melhoria real de transparência. Contudo, o produto entregue continua sendo essencialmente um mapa de ecossistema de programa: dos ~40 atores da tabela principal, apenas 6 pertencem à camada "URA/telefonia" e todos estão marcados como "inferido" ou "pendente". A camada que nomeia o objeto da pesquisa segue vazia de conteúdo confirmado. O título implícito da pesquisa ainda promete mais do que o corpo entrega. |
| **F-03** — FAT como "humano" | **RESOLVIDA** | FAT reclassificado como "IA" com justificativa explícita: "fundo financeiro/instrumento financeiro/sistêmico". |
| **F-04** — Terminais/lotéricas/conveniências como "humano" | **RESOLVIDA** | Reclassificados como "IA"; desmembrados em duas linhas com nota de que "podem envolver pessoas no balcão, mas tratados como infraestrutura/canal". Conceitualmente defensável e consistente com a metodologia corrigida. |
| **F-05** — E-mails das SRT como "IA" | **RESOLVIDA** | Reclassificados como "humano" com justificativa adequada: "canal assíncrono operado por equipes/servidores da SRT". |
| **F-06** — DATAPREV omitida | **RESOLVIDA** | DATAPREV incluída como ator com fonte própria (dataprev.gov.br) e papel explicitamente conectado à fricção de qualidade e sincronização do CNIS. |
| **F-07** — Sineatende como "IA" sem evidência | **RESOLVIDA** | Removido da tabela de atores operacionais; relegado à seção de lacunas com justificativa adequada. |
| **F-08** — AGU + Judiciário + documentos judiciais como ator único | **RESOLVIDA** | Desmembrado em três linhas distintas ("documento judicial / IA", "Poder Judiciário / humano", "AGU / humano") com referência específica ao art. 7º da Resolução para a AGU. |
| **F-09** — GRF/GFIP como bases separadas e terminologia imprecisa | **PARCIAL** | A v2 cita subsecções específicas (art. 4º, §1º, II e III) e ajusta o rótulo de "base" para "meio/documento informacional". Porém, não esclarece o mecanismo pelo qual o GRF — um documento de pagamento preenchido pelo empregador — é "consultado automaticamente" por um sistema, distinção que permanece operacionalmente obscura. Adicionalmente, a obsolescência prática do GFIP (substituído pelo eSocial para a maior parte dos empregadores antes de 2026) não é reconhecida. |
| **F-10** — Nível Bronze da conta gov.br | **PARCIAL** | A afirmação "Bronze, Prata ou Ouro" é mantida como "Fato comprovado" citando a página oficial, mas agora acompanhada de um caveat de teste de campo. O problema é que o nível de evidência não foi rebaixado: se há dúvida operacional real, a classificação correta seria "evidência indireta" ou "verificação pendente", não "Fato comprovado" com ressalva informal. |
| **F-11** — Meta de "100% remoto" sem fonte oficial | **RESOLVIDA** | Tratada explicitamente como "premissa estratégica do enunciado do trabalho, e não como meta formal documentada em fonte oficial." Correção direta e suficiente. |
| **F-12** — Número/arquitetura da URA da Caixa omitidos | **PARCIAL** | Dois atores "pendente" foram criados para representar a lacuna, o que é progresso honesto. Contudo, os números candidatos 0800 726 0101 e 0800 726 0207 são mencionados na seção de lacunas sem qualquer fonte que explique de onde vieram. Introduzir números não verificados — mesmo com a ressalva de não confirmá-los — é mais problemático do que simplesmente registrar a lacuna sem número. |
| **F-13** — SINE-Fácil e doméstico presencial sem URL | **RESOLVIDA** | A FAQ oficial ganhou URL específica; SINE-Fácil ganhou linha própria na tabela de atores com a FAQ como fonte; doméstico presencial foi ancorado na mesma URL. |

---

## 2. Falhas novas introduzidas na v2

---

### N-01 — Sobreposição de dois atores "pendente" para a mesma incógnita

**Trecho:**
> "URA específica da Caixa para seguro-desemprego | IA | Seria o núcleo do objeto original [...] **Pendente/em aberto**"
>
> "canal telefônico da Caixa para benefícios ao cidadão | humano/IA | Possível canal de orientação sobre pagamento [...] **Pendente/em aberto**"

**Tipo:** Redundância metodológica / ator duplicado

**Justificativa:** Ambas as linhas representam a mesma incógnita: o número e a arquitetura do canal telefônico da Caixa para o serviço. Criar dois atores sobrepostos para um único desconhecido não aumenta a informação — fragmenta o mapa sem critério. A distinção proposta ("URA específica" vs. "canal de orientação sobre pagamento") não está evidenciada: a v2 não possui fonte para afirmar que são dois canais separados. O correto seria uma única linha com escopo amplo e nível "pendente", não duas linhas com escopo especulativo.

---

### N-02 — Classificação híbrida "humano/IA" fora do esquema binário definido

**Trecho:**
> "canal telefônico da Caixa para benefícios ao cidadão | **humano/IA** |"

**Tipo:** Inconsistência metodológica

**Justificativa:** A própria v2 define, na seção de metodologia, um esquema **binário**: "humano" ou "IA". Introduzir uma terceira categoria "humano/IA" no meio da tabela viola a taxonomia estabelecida sem explicar nem rever essa taxonomia. Se a incerteza sobre a natureza do ator justifica uma categoria híbrida, então a metodologia precisaria ser reescrita para admitir esse terceiro estado — o que não acontece.

---

### N-03 — Números 0800 citados sem fonte

**Trecho:**
> "A v2 não afirma que **0800 726 0101** ou **0800 726 0207** seja o canal correto para a URA do seguro-desemprego porque não foi possível confirmar isso nas fontes públicas acessadas nesta pesquisa."

**Tipo:** Lacuna de evidência + risco de indução em erro

**Justificativa:** A v2 menciona dois números específicos da Caixa sem citar de onde os extraiu. Mesmo negando confirmá-los, inseri-los em documento de pesquisa sem fonte cria um risco real: um leitor pode tomar nota desses números e usá-los, presumindo que a pesquisa os levantou em alguma fonte confiável. O correto seria ou verificar e citar a fonte (página oficial da Caixa, por exemplo), ou simplesmente registrar a lacuna sem números. Mencionar sem confirmar e sem fonte é pior do que não mencionar.

---

### N-04 — Obsolescência do GFIP não reconhecida para 2026

**Trecho:**
> "GFIP | IA | Meio/documento/sistema declaratório usado na aferição automática [...] **Fato comprovado**: art. 4º, §1º, III, lista GFIP."

**Tipo:** Lacuna de evidência / imprecisão temporal

**Justificativa:** A pesquisa se situa em 2026. O GFIP foi progressivamente substituído pelo eSocial para a maioria das categorias de empregadores entre 2018 e 2023. Apresentar o GFIP como um meio corrente de aferição automática — sem nenhuma ressalva sobre seu status de substituição — pode dar ao leitor uma imagem defasada da arquitetura de dados. A v2 cita o eSocial separadamente mas não observa a transição entre os dois, que é relevante para qualquer projeto de integração de sistemas em 2026.

---

### N-05 — Redundância entre "MTE / Ministério do Trabalho e Emprego" e "Secretaria de Trabalho"

**Trecho:**
> "MTE / Ministério do Trabalho e Emprego | humano | Órgão responsável [...] **e Secretaria de Trabalho**. Camada: programa/telefone."
>
> "Secretaria de Trabalho / instância julgadora de recurso | humano | Analisa/julga recurso administrativo [...] Camada: revisão administrativa."

**Tipo:** Ator duplicado / redundância sem delimitação de escopo

**Justificativa:** A linha do MTE menciona a Secretaria de Trabalho como parte de seu papel. A linha da Secretaria de Trabalho a trata como ator separado. Sem uma distinção clara de escopo — o MTE como ministério vs. a Secretaria de Trabalho como unidade administrativa específica que julga recursos — o leitor não sabe se está vendo dois atores distintos ou o mesmo ator dividido arbitrariamente. A separação seria legítima se cada linha tivesse um papel não-sobreposto claramente definido.

---

### N-06 — "Fato comprovado indiretamente" e "Evidência normativa": categorias ad hoc fora da taxonomia definida

**Trecho:**
> "Poder Judiciário | humano | [...] **Fato comprovado indiretamente** pela Resolução ao citar sentença judicial [...]"
>
> "Secretaria de Trabalho / instância julgadora de recurso | humano | [...] **Evidência normativa**: Resolução prevê recurso e revisão por inconsistência [...]"

**Tipo:** Inconsistência de taxonomia / categorias não definidas

**Justificativa:** A v2 define quatro níveis de confiança na seção de metodologia: "fato comprovado", "evidência indireta", "inferido" e "pendente/em aberto". Nem "fato comprovado indiretamente" nem "evidência normativa" constam dessa taxonomia. Introduzir rótulos ad hoc no meio da tabela sem revisitar a taxonomia geral produz inconsistência que dificulta comparação entre atores e uso da tabela como insumo de projeto.

---

### N-07 — SINE-Fácil como "Fato comprovado" sem verificação de status operacional do app

**Trecho:**
> "aplicativo SINE-Fácil | IA | [...] **Fato comprovado na FAQ**: cita SINE-Fácil como canal e em várias instruções de recurso/acompanhamento. Também gera fricção por desalinhamento com a página principal."

**Tipo:** Possível erro factual / evidência desatualizada

**Justificativa:** Confirmar que a FAQ menciona o SINE-Fácil não confirma que o aplicativo está operacional em 2026. Se o app foi descontinuado, renomeado ou incorporado à Carteira de Trabalho Digital — o que a tendência de centralização no CTD sugere —, incluí-lo como canal ativo (mesmo com nota de fricção) pode induzir usuário e projetista a assumir que o app funciona. A v2 não verifica o status atual do SINE-Fácil nas lojas de aplicativos ou em comunicados oficiais do MTE, o que seria trivialmente confirmável.

---

## 3. Pontos ainda em aberto para a v3

**P-01 — Verificar o nível mínimo real da conta gov.br em produção**
A v2 mantém "Bronze, Prata ou Ouro" como "Fato comprovado" com ressalva informal. A v3 deveria testar o fluxo com uma conta Bronze real, consultar documentação técnica do gov.br sobre perfis mínimos por serviço, ou obter declaração formal do MTE/gov.br. Enquanto isso não for feito, a classificação deveria ser rebaixada para "evidência indireta (cadastro oficial do serviço, não confirmado em produção)."

**P-02 — Confirmar status operacional do SINE-Fácil**
Verificar nas lojas de aplicativos (Google Play / App Store) se o SINE-Fácil está ativo, descontinuado ou redirecionado para outro app. Se estiver descontinuado, o "Fato comprovado na FAQ" passa a ser uma referência desatualizada — e a fricção que o item documenta mudou de natureza (de desalinhamento entre canais para canal morto referenciado em FAQ).

**P-03 — Identificar e verificar com fonte o canal telefônico oficial da Caixa para pagamentos do Seguro-Desemprego**
A v3 deveria acessar a página oficial da Caixa (caixa.gov.br), identificar o número correto para dúvidas de pagamento/Cartão Cidadão/conta, confirmar se há URA específica para seguro-desemprego, e substituir os dois atores "pendente" sobrepostos por um único ator com nível de evidência adequado. Os números candidatos 0800 726 0101 e 0800 726 0207 precisam ser confirmados ou descartados com fonte antes de permanecer no documento.

**P-04 — Verificar se a Resolução CODEFAT 957/2022 continua vigente em 2026**
Toda a camada normativa da v2 repousa sobre uma resolução de setembro de 2022. A v3 deveria verificar se houve resolução superveniente do CODEFAT entre 2022 e 2026 que altere prazos, canais, bases de dados ou procedimentos. Se houver, a base normativa precisa ser atualizada.

**P-05 — Esclarecer o mecanismo de "consulta automática" ao GRF**
O Guia de Recolhimento do FGTS é um documento de pagamento de contribuições — não é, em sentido próprio, uma base consultável em tempo real como o CNIS. A v3 deveria esclarecer se o art. 4º, §1º, II da Resolução descreve acesso ao histórico de guias no sistema da Caixa (que seria uma base) ou à guia como documento físico/digital apresentado pelo trabalhador. Se for o segundo caso, a "consulta automática" da v2 é imprecisa.

---

## 4. Veredito final

A v2 é **substancialmente melhor** que a v1. Oito das treze falhas foram plenamente corrigidas, incluindo a mais grave (F-01: atribuição do 158 à Caixa). A DATAPREV entrou no mapa. FAT e terminais foram reclassificados. A meta de "100% remoto" deixou de ser tratada como fato oficial. O regime de camadas e rótulos de evidência tornou o documento mais rigoroso e honesto sobre suas limitações.

Permanecem cinco falhas parcialmente abertas (F-02, F-09, F-10, F-12 e uma subcorrente de F-13) e sete problemas novos introduzidos na v2, a maioria de menor gravidade — mas três delas com potencial de induzir erro em projeto real (N-03, N-07, N-04).

**Prioridades para a v3, em ordem:**

1. **P-03 + N-03** — Identificar o canal telefônico real da Caixa com fonte verificada e eliminar os dois atores sobrepostos com números não confirmados. É o ponto mais diretamente ligado ao objeto da pesquisa.
2. **P-01 + F-10** — Testar ou confirmar o nível mínimo de gov.br em produção e rebaixar o nível de evidência se Bronze não funcionar. Afeta diretamente o diagnóstico de barreira de acesso digital.
3. **P-02 + N-07** — Verificar o status atual do SINE-Fácil antes de mantê-lo como canal ativo. Impacta a análise de inconsistência documental e pode estar documentando um problema que já foi (ou deveria ter sido) resolvido.
