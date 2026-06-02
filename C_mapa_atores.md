# Mapa de Atores — Atendimento ao Seguro-Desemprego pela URA da Caixa

- **Aluno:** Gustavo Salvador Ferraz Ferreira
- **Tipo de produto:** mapa de atores (diagnóstico do ecossistema atual) — **Formato B (diagrama mermaid + tabela)**
- **Fonte de contexto:** `B_relatorio_assistente_v3.md`
- **Data:** 2026-06-02

> **Achado central (não esconder):** as fontes públicas oficiais **não documentam uma URA específica da Caixa para Seguro-Desemprego** (número, menu, árvore de decisão, fornecedor, ASR/NLP, transbordo). Por isso o nó nomeado no título da jornada aparece no mapa como **lacuna** (`pendente`, em vermelho), cercado pela camada de pagamento da Caixa — esta sim comprovada. O único canal telefônico oficial documentado é o **158 (MTE / Alô Trabalho)**, não da Caixa. Habilitação, deferimento e recurso pertencem ao ecossistema MTE/sistema seguro-desemprego; a Caixa atua no pagamento.

---

## 0. Decisões de design destiladas da sessão `/grill-me`

Este mapa **não** foi gerado em um único prompt: cada característica estrutural abaixo resulta de uma decisão tomada por mim na sessão `/grill-me` (ver `C_grill_transcript.md`). A coluna "como aparece neste mapa" permite a verificação de consistência transcript ↔ mapa.

| rodada | decisão tomada | como aparece neste mapa |
|---|---|---|
| R1 — Propósito | Diagnóstico do ecossistema atual (não design de URA to-be) | A URA da Caixa entra como **lacuna** (`pendente`, vermelho), não como canal preenchido — seção 1 e nó `URA Caixa`. |
| R2 — Forma | Diagrama Mermaid + tabela de atores (Formato B) | Seção 1 (diagrama) + Seção 2 (tabela). |
| R3 — Granularidade | Diagrama enxuto / tabela exaustiva | Diagrama consolida fan-outs; a tabela da seção 2 lista os **40** atores. |
| R4 — Semântica das setas | Setas tipadas (fluxo / dependência / governança) | Três estilos de aresta: sólida, pontilhada, grossa — ver legenda das setas. |
| R5 — Evidência | Codificar 4 níveis por cor | `classDef` verde/amarelo/cinza/vermelho + legenda das cores. |
| R6 — Colunas | v3 + Camada + Relações | Cabeçalho da tabela: `ator · tipo · camada · papel · entrada · saída · relações · evidência/fonte`. |
| R7 — Agrupamento | Por camada | `subgraph` por camada no diagrama; coluna **camada** na tabela. |
| R10 — Inventário | 40 atores na tabela; 6 inferidos da URA consolidados no diagrama | Tabela com 40 linhas; nó único `URA Caixa (pendente)` agrega ACD/ASR/NLP/atendente/supervisor/fornecedor. |

---

## 1. Diagrama de atores

**Legenda das cores (nível de evidência):**

- 🟩 **Verde — fato comprovado:** citado em fonte pública oficial consultada.
- 🟨 **Amarelo — evidência indireta:** a fonte cita, mas não comprova o funcionamento operacional.
- ⬜ **Cinza — inferido:** plausível em arquitetura de atendimento, sem fonte pública direta.
- 🟥 **Vermelho — pendente:** central para o objeto, não confirmado nas fontes.

**Legenda das setas:**

- `───▶` sólida = **fluxo da jornada** (o cidadão / o processo avança).
- `┄┄▶` pontilhada = **dependência de dados** (consulta/aferição entre sistemas).
- `══▶` grossa = **governança / financiamento** (norma, mandato, custeio).

> No diagrama, os 6 atores inferidos da URA (ACD, ASR, NLP, atendente, supervisor, fornecedor) estão **consolidados** no nó `URA Caixa (pendente)`; e o fan-out de pagamento está consolidado em `Rede de pagamento CAIXA`. Todos aparecem destrinchados na tabela da seção 2.

```mermaid
flowchart TD
    %% ===== Classes de evidência =====
    classDef comprovado fill:#c8e6c9,stroke:#2e7d32,color:#1b5e20;
    classDef indireta fill:#fff9c4,stroke:#f9a825,color:#5d4037;
    classDef inferido fill:#eeeeee,stroke:#9e9e9e,color:#424242,stroke-dasharray:4 3;
    classDef pendente fill:#ffcdd2,stroke:#c62828,color:#b71c1c,stroke-width:3px;

    cidadao["Cidadão trabalhador requerente"]:::comprovado

    subgraph URA["Camada URA / telefonia"]
        t158["158 / Alô Trabalho (MTE)"]:::comprovado
        telAg["Tel. agência do trabalho estadual"]:::comprovado
        uraCaixa["URA Caixa p/ Seguro-Desemprego<br/>LACUNA — sem fonte pública<br/>(consolida ACD, ASR, NLP, atendente,<br/>supervisor, fornecedor: inferidos)"]:::pendente
    end

    subgraph PROG["Camada programa / canais digitais"]
        mte["MTE — órgão responsável"]:::comprovado
        govbr["Conta gov.br"]:::indireta
        portal["Portal de Serviços do MTE"]:::comprovado
        ctd["Carteira de Trabalho Digital"]:::comprovado
        sinefacil["SINE-Fácil (status 2026 ?)"]:::indireta
        empregador["Empregador"]:::comprovado
        sistemaSD["Sistema Seguro-Desemprego<br/>(motor de habilitação)"]:::comprovado
    end

    subgraph DADOS["Camada dados / infraestrutura"]
        cnis["CNIS"]:::comprovado
        dataprev["DATAPREV (guarda/gere o CNIS)"]:::comprovado
        esocial["eSocial"]:::comprovado
        gfip["GFIP (residual em 2026)"]:::indireta
        grf["Guia de Recolhimento do FGTS"]:::indireta
    end

    subgraph EXC["Camada exceção / revisão"]
        recurso["Recurso administrativo SD"]:::comprovado
        srt["SRT (presencial + e-mail)"]:::comprovado
        sine["Unidades SINE"]:::comprovado
        docjud["Documento judicial"]:::comprovado
        judiciario["Poder Judiciário"]:::indireta
        agu["AGU / órgão jurídico"]:::comprovado
    end

    subgraph PAG["Camada pagamento"]
        caixaPag["Caixa Econômica Federal<br/>(agente pagador)"]:::comprovado
        redePag["Rede de pagamento CAIXA<br/>(conta indicada, poupança CAIXA,<br/>poupança social digital, Cartão Cidadão,<br/>terminais, lotéricas, agências)"]:::comprovado
    end

    subgraph CTRL["Camada controle"]
        ouvidoria["Fala.BR / Ouvidoria / CGU"]:::comprovado
    end

    subgraph GOV["Camada governança / financiamento"]
        codefat["CODEFAT"]:::comprovado
        fat["FAT — Fundo de Amparo ao Trabalhador"]:::comprovado
    end

    %% ===== Fluxo da jornada (sólido) =====
    cidadao --> govbr
    govbr --> portal
    govbr --> ctd
    cidadao --> portal
    cidadao --> ctd
    cidadao --> sinefacil
    cidadao --> t158
    cidadao --> telAg
    cidadao -->|tentativa ?| uraCaixa
    empregador --> sistemaSD
    portal --> sistemaSD
    ctd --> sistemaSD
    sistemaSD --> caixaPag
    caixaPag --> redePag
    sistemaSD --> recurso
    cidadao --> srt
    cidadao --> sine
    cidadao --> ouvidoria

    %% ===== Dependência de dados (pontilhado) =====
    sistemaSD -.-> cnis
    sistemaSD -.-> esocial
    sistemaSD -.-> gfip
    sistemaSD -.-> grf
    cnis -.-> dataprev
    recurso -.-> docjud
    docjud -.-> judiciario
    docjud -.-> agu

    %% ===== Governança / financiamento (grosso) =====
    codefat ==> sistemaSD
    codefat ==> mte
    mte ==> portal
    mte ==> t158
    fat ==> caixaPag
```

> **Como ler:** a caixa "Camada URA / telefonia" mostra o único canal telefônico comprovado (158/MTE) e o telefone local da agência do trabalho, mas o nó **URA Caixa** — o objeto nominal da jornada — está vazio de evidência (vermelho). Toda a robustez verde está nas camadas de **programa** e **pagamento**, confirmando o deslocamento do objeto: o ecossistema é bem documentado; a URA da Caixa, não.

---

## 2. Tabela de atores (exaustiva — 40 atores)

Tipos: **humano** · **IA/sistema** · **documento/instrumento** · **fundo/instrumento financeiro**.
Evidência: **fato comprovado** · **evidência indireta** · **inferido** · **pendente**.

| ator | tipo | camada | papel na jornada | ponto de entrada | ponto de saída | relações | evidência/fonte |
|---|---|---|---|---|---|---|---|
| cidadão trabalhador requerente | humano | cidadão | Usuário central: solicita, acompanha, recorre e recebe. | dispensa sem justa causa | resolução remota, parcial ou presencial | aciona 158, Portal, CTD, SINE-Fácil, SRT, SINE, Ouvidoria; tentaria URA Caixa | fato comprovado — página oficial |
| empregador | humano | programa | Entrega o requerimento e transmite dados trabalhistas. | desligamento do trabalhador | transmissão/entrega do requerimento | alimenta sistema SD (via eSocial/GFIP) | fato comprovado — página oficial e Res. CODEFAT 957/2022 |
| MTE — Ministério do Trabalho e Emprego | humano | programa/telefonia | Órgão responsável pelo serviço, canais e governança administrativa. | desenho e prestação do serviço | orientação, decisão, recurso ou encaminhamento | governa Portal e 158; recebe norma do CODEFAT | fato comprovado — página oficial identifica o serviço como do MTE |
| 158 / Alô Trabalho / teleatendimento do MTE | humano | URA/telefonia (MTE) | Canal telefônico oficial do MTE para dúvidas/reclamações; **não** é da Caixa. | ligação do cidadão ao 158 | orientação, agendamento, encaminhamento | canal do cidadão; mandato do MTE | fato comprovado — página oficial cita "Telefone 158" |
| URA Caixa p/ Seguro-Desemprego | IA/sistema | URA/telefonia (Caixa) | Canal pretendido pelo objeto da pesquisa; sem número, menu ou arquitetura confirmados. **Consolida no diagrama os 6 componentes inferidos.** | suposta ligação para canal Caixa | desconhecido | ligação hipotética do cidadão; vizinha da rede de pagamento | **pendente** — não localizado em fonte pública; números não verificados removidos |
| Portal de Serviços do MTE | IA/sistema | programa/digital | Canal web para solicitar e acompanhar. | acesso web pelo cidadão | solicitação, acompanhamento, recurso ou erro | recebe gov.br; alimenta sistema SD; governado pelo MTE | fato comprovado — página oficial |
| conta gov.br | IA/sistema | identidade digital | Autenticação para o serviço digital (Bronze/Prata/Ouro). | início do acesso digital | autenticação ou falha | porta de entrada de Portal e CTD | evidência indireta — informado no cadastro, sem teste em produção |
| Carteira de Trabalho Digital | IA/sistema | programa/digital | Canal móvel para solicitação e acompanhamento. | acesso pelo app | solicitação, acompanhamento, notificação | recebe gov.br; alimenta sistema SD | fato comprovado — página oficial e Res. CODEFAT 957/2022 |
| SINE-Fácil | IA/sistema | programa/digital | Canal citado pela FAQ; status operacional não confirmado em 2026. | eventual acesso pelo cidadão | indeterminado | possível canal do cidadão | evidência indireta — FAQ cita; operação atual não confirmada |
| sistema seguro-desemprego | IA/sistema | decisão automática | Motor de habilitação, notificação, impedimento e revisão. | requerimento e dados do empregador | deferimento, impedimento, recurso ou pagamento | consulta CNIS/eSocial/GFIP/GRF; aciona pagamento e recurso; recebe norma | fato comprovado — Res. CODEFAT 957/2022 |
| CNIS | IA/sistema | dados | Base usada para aferição automática de critérios. | consulta pelo sistema SD | retorno de vínculos/salários/datas | consultado pelo sistema SD; mantido pela DATAPREV | fato comprovado — art. 4º, §1º, Res. CODEFAT 957/2022 |
| DATAPREV | IA/sistema | dados/infraestrutura | Empresa pública que guarda e gere o CNIS; ator crítico de qualidade de dados. | manutenção/disponibilização do CNIS | dados usados na concessão automática | sustenta o CNIS | fato comprovado — página institucional DATAPREV |
| Guia de Recolhimento do FGTS (GRF) | documento/instrumento | dados/documentos | Meio citado para acesso a informações do empregador; mecanismo não detalhado. | aferição de informações do vínculo | retorno informacional/documental | consultada pelo sistema SD | evidência indireta — resolução cita o meio, sem detalhar mecanismo |
| GFIP | documento/instrumento | dados/documentos | Meio declaratório citado; em 2026 é residual (eSocial dominante). | aferição de dados históricos/residuais | retorno documental/informacional | consultada pelo sistema SD | evidência indireta — citada na resolução, com ressalva temporal |
| eSocial | IA/sistema | dados | Escrituração digital de dados fiscais, previdenciários e trabalhistas. | consulta pelo sistema SD | retorno de dados trabalhistas | alimentado pelo empregador; consultado pelo sistema SD | fato comprovado — Res. CODEFAT 957/2022 |
| documento judicial | documento/instrumento | exceção | Evidência documental de vínculo/datas/remuneração em casos excepcionais. | inconsistência ou disputa de vínculo | aceitação, exigência ou rejeição | gerado via Judiciário; atestado pela AGU; usado no recurso | fato comprovado — Res. CODEFAT 957/2022 |
| Poder Judiciário | humano | exceção | Origem de sentença, liminar, tutela ou documento de igual valor. | litígio ou disputa de vínculo | documento judicial usado no processo | produz documento judicial | evidência indireta — resolução cita documentos, sem detalhar interação direta |
| AGU / órgão jurídico competente | humano | exceção jurídica | Atesta força executória de documento judicial quando aplicável. | apresentação de documento judicial | atesto de força executória | valida documento judicial | fato comprovado — art. 7º, Res. CODEFAT 957/2022 |
| Superintendências Regionais do Trabalho (SRT) | humano | programa/presencial | Atendimento presencial, correção, suporte por e-mail e fallback. | impossibilidade digital, divergência, doméstico ou recurso | protocolo, correção, orientação ou encaminhamento | recebe cidadão; apoia recurso | fato comprovado — página oficial e Res. CODEFAT 957/2022 |
| e-mails corporativos das SRT | humano | atendimento assíncrono | Canal assíncrono operado por equipes/servidores das SRT. | envio de e-mail pelo cidadão | resposta, orientação ou encaminhamento | braço assíncrono da SRT | fato comprovado — página oficial lista e-mails das SRT |
| unidades SINE | humano | programa/presencial | Atendimento presencial/conveniado para requerimento e divergências. | impossibilidade digital ou divergência | protocolo, correção ou orientação | recebe cidadão | fato comprovado — Res. CODEFAT 957/2022 |
| telefone de agência do trabalho estadual | humano | telefonia local | Canal telefônico local complementar listado no serviço. | dúvida do cidadão | orientação local | canal do cidadão | fato comprovado — página oficial |
| recurso administrativo do Seguro-Desemprego | IA/sistema | revisão | Fluxo de contestação de indeferimento/suspensão/cancelamento. | decisão desfavorável ou inconsistência | deferimento, indeferimento ou manutenção | acionado pelo sistema SD; usa documento judicial | fato comprovado — Res. CODEFAT 957/2022 |
| CODEFAT | humano | governança | Conselho deliberativo que edita normas do programa. | formulação normativa | resolução e diretrizes | normatiza sistema SD e MTE | fato comprovado — Res. CODEFAT 957/2022 |
| FAT — Fundo de Amparo ao Trabalhador | fundo/instrumento financeiro | financiamento | Fundo que financia o programa e o pagamento. | disponibilidade orçamentária | repasse/pagamento/restituição | custeia o pagamento via Caixa | fato comprovado — Lei 7.998/1990 e Res. CODEFAT 957/2022 |
| Caixa Econômica Federal — agente pagador | humano | pagamento | Executa o pagamento, disponibilizando crédito ou canais de saque. | benefício deferido | crédito, saque, devolução ou orientação | recebe ordem do sistema SD; custeada pelo FAT; distribui à rede de pagamento | fato comprovado — página oficial descreve rotas via CAIXA |
| conta bancária indicada pelo trabalhador | IA/sistema | pagamento | Primeira rota de pagamento remoto. | deferimento com dados bancários válidos | crédito ou falha de depósito | sub-rota da rede de pagamento | fato comprovado — página oficial |
| conta poupança CAIXA | IA/sistema | pagamento | Rota quando há poupança CAIXA de titularidade do trabalhador. | ausência/falha de conta informada | crédito em poupança CAIXA | sub-rota da rede de pagamento | fato comprovado — página oficial |
| poupança social digital CAIXA | IA/sistema | pagamento | Rota de pagamento digital quando aplicável. | ausência/falha de outras contas | crédito em poupança social digital | sub-rota da rede de pagamento | fato comprovado — página oficial |
| Cartão Cidadão | documento/instrumento | pagamento | Instrumento de saque físico em terminais, lotéricas e conveniências. | ausência de crédito em conta | saque ou falha de saque | habilita saque na rede física | fato comprovado — página oficial |
| terminais de autoatendimento da CAIXA | IA/sistema | pagamento físico | Canal físico/sistêmico de saque. | uso do Cartão Cidadão | saque ou necessidade de agência | sub-rota da rede de pagamento | fato comprovado — página oficial |
| lotéricas e casas de conveniência da CAIXA | IA/sistema | pagamento físico | Canais físicos/conveniados de saque. | uso do Cartão Cidadão | saque ou necessidade de agência | sub-rota da rede de pagamento | fato comprovado — página oficial |
| agências da CAIXA | humano | pagamento presencial | Fallback presencial para saque, pagamento ou orientação. | falha de crédito/saque ou ausência de rota digital | pagamento, orientação ou nova tentativa | última milha da rede de pagamento | fato comprovado — página oficial |
| Fala.BR / Ouvidoria / CGU | humano | controle | Canal de reclamação, denúncia, elogio e sugestão. | insatisfação ou irregularidade | manifestação registrada e tratada | recebe cidadão | fato comprovado — página oficial lista links de ouvidoria |
| motor de roteamento telefônico / ACD | IA/sistema | URA/telefonia | Distribuiria chamadas em central, caso a URA Caixa exista. | chamada telefônica | fila, atendente, autosserviço ou abandono | componente (inferido) da URA Caixa | inferido — típico de call center, sem fonte pública no objeto |
| reconhecimento automático de fala / ASR | IA/sistema | URA/IA | Capturaria fala do cidadão em URA moderna, se adotado. | fala do cidadão | transcrição, erro ou transferência | componente (inferido) da URA Caixa | inferido — não comprovado em fonte pública |
| classificador de intenção / NLP | IA/sistema | URA/IA | Classificaria motivo de contato para autosserviço/roteamento, se adotado. | fala/texto do cidadão | resposta, transbordo ou erro | componente (inferido) da URA Caixa | inferido — não comprovado em fonte pública |
| atendente humano da Caixa em central telefônica | humano | pagamento/telefonia | Orientaria sobre pagamento, conta, Cartão Cidadão ou saque; não confirmado como célula do SD. | chamada ou transferência | orientação ou encaminhamento | componente (inferido) da URA Caixa | inferido — sem documentação pública específica |
| supervisor / gerente de fila/qualidade | humano | bastidor | Geriria fila, qualidade e supervisão de central, se houver operação. | operação de central | ajuste, auditoria ou melhoria | bastidor (inferido) da URA Caixa | inferido — típico de call center, sem fonte pública |
| fornecedor de URA/telefonia/IA | humano | bastidor tecnológico | Proveria telefonia, URA, speech, CRM ou IA, se contratado. | contratação/implantação | operação/suporte | bastidor (inferido) da URA Caixa | inferido — contratos específicos não localizados |

---

## 3. Leitura do mapa (síntese diagnóstica)

1. **O objeto nominal está vazio.** A "URA da Caixa para Seguro-Desemprego" não tem evidência pública: aparece em vermelho e concentra todos os atores inferidos (ACD, ASR, NLP, atendente, supervisor, fornecedor).
2. **O canal telefônico real documentado é o 158/MTE**, não da Caixa. Há separação institucional: MTE/158 cuida de habilitação, orientação e recurso; a Caixa atua no pagamento.
3. **A robustez verde está em programa e pagamento.** O ecossistema do Seguro-Desemprego é bem documentado; a fricção de "última milha" mora na camada de pagamento (contas inválidas → terminais/lotéricas/agências).
4. **O bastidor de dados tem endereço:** o CNIS (mantido pela DATAPREV) e o eSocial sustentam a decisão automática; GFIP/GRF entram com ressalva (amarelo).
5. **Próxima ação de pesquisa operacional:** confirmar, em fonte oficial da Caixa, se a URA existe, qual número a aciona, qual escopo resolve e o que permanece com o 158/MTE — só então o nó vermelho pode virar verde.

---

## 4. Fontes

1. gov.br — Solicitar o Seguro-Desemprego. https://www.gov.br/pt-br/servicos/solicitar-o-seguro-desemprego
2. gov.br — Perguntas Frequentes — Seguro-Desemprego. https://www.gov.br/pt-br/temas/perguntas-frequentes-seguro-desemprego
3. CODEFAT — Resolução nº 957, de 21/09/2022. https://portalfat.mte.gov.br/wp-content/uploads/2022/09/Resolucao-no-957-de-21-de-setembro-de-2022.pdf
4. DATAPREV — Empresa / Quem somos. https://www.dataprev.gov.br/conheca-dataprev-quem-somos/empresa
5. Relatório base: `B_relatorio_assistente_v3.md` (ChatGPT 5.5 Deep Research, 2026-06-02).
