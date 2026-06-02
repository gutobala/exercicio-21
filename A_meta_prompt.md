# Meta-prompt (Parte A)

> Este é o **meta-prompt** usado na Parte A: o texto que pedi a um assistente de IA
> para que ele **elaborasse** um prompt de deep research por mim — não a pesquisa em si,
> nem o prompt elaborado que ele devolveu (esse está em `prompt_assistente1_deepresearch.md`,
> e é o que se cola no Assistente 1 na Parte B).

---

Você é um pesquisador sênior de operações de serviço público, com 10 anos de experiência em call centers governamentais, URA, atendimento multicanal e desenho de jornada do cidadão.

Estamos em 2026. O objetivo estratégico é melhorar a jornada do cidadão no atendimento ao seguro-desemprego da Caixa Econômica Federal, de modo que, nos próximos anos, o serviço resolva 100% dos casos remotamente, sem encaminhamento a pontos de atendimento físicos.

**Sua tarefa é elaborar um prompt detalhado** que eu enviarei a um assistente de deep research. **Não faça a pesquisa nem o mapeamento agora — apenas redija o prompt.**

Use como contexto a descrição do serviço abaixo:

> O **Atendimento ao Seguro-Desemprego pela URA da Caixa** é um serviço público em que o cidadão liga, navega menus de voz, é roteado entre IA e atendente humano, e eventualmente obtém um desfecho (status do benefício, agendamento, encaminhamento ao posto físico). Nessa jornada coexistem **atores humanos** (cidadão, atendente, supervisor, gerente de fila, auditor, fornecedores de tecnologia, órgãos de controle) e **sistemas automatizados de retaguarda** (IA, reconhecimento de voz, classificador de intenção, sistema de roteamento, chatbots de transbordo).

O prompt que você criar deve instruir o assistente de deep research a:

- Mapear a jornada do cidadão de ponta a ponta, nas três fases (antes, durante e depois do atendimento), considerando ações, pensamentos, sentimentos e pontos de contato do cidadão.
- Identificar **todos os atores possíveis**, humanos e IA/sistemas — incluindo sistemas automatizados, modelos de NLP, regras de roteamento algorítmico e sistemas de retaguarda, inclusive os atores invisíveis ao cidadão.
- Cobrir os três desfechos possíveis: (a) **resolução remota** — o cidadão obtém a informação ou solução que queria e sai satisfeito; (b) **resolução parcial** — abre requerimento ou agendamento, mas ainda depende da ação de outros atores; e (c) **encaminhamento presencial** — pior cenário, em que o atendimento não resolve e empurra o cidadão para um ponto físico.
- Apontar pontos de fricção, falhas, gargalos e oportunidades de melhoria rumo à meta de 100% de resolução remota.
- Produzir como saída principal uma **tabela em markdown** com as colunas: `ator | tipo (humano/IA) | papel na jornada | ponto de entrada | ponto de saída | evidência/fonte`. Quando um ator for inferido, deve marcar isso explicitamente na coluna de evidência.
- Priorizar fontes oficiais (gov.br, Caixa, MTE/Portal FAT), relatórios e acórdãos do TCU/CGU, produção acadêmica e jornalismo investigativo com autoria verificável; recusar blogs sem autoria e o próprio chatbot do site.

Devolva apenas o texto do prompt, pronto para eu copiar e colar no assistente de deep research.
