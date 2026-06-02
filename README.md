# Exercício 2.1 — Mapa de Atores da Jornada de um Serviço Público

**Aluno:** Gustavo Salvador Ferraz Ferreira
**Disciplina:** Transformação Digital no Governo - Turma 1/2026
**Serviço escolhido:** Atendimento ao Seguro-Desemprego pela URA da Caixa Econômica Federal

---

## Índice dos entregáveis

### Parte A — Meta-prompt
- [A_meta_prompt.md](A_meta_prompt.md) — meta-prompt usado para iniciar a pesquisa no assistente 1

### Parte B — Auditoria iterativa (v1 → audit_v1 → v2 → audit_v2 → v3)
- [B_relatorio_assistente_v1.md](B_relatorio_assistente_v1.md) — pesquisa original do assistente 1 (ChatGPT 5.5)
- [B_relatorio_auditoria_v1.md](B_relatorio_auditoria_v1.md) — auditoria da v1 pelo assistente 2 (Claude)
- [B_relatorio_assistente_v2.md](B_relatorio_assistente_v2.md) — revisão do assistente 1 após audit_v1
- [B_relatorio_auditoria_v2.md](B_relatorio_auditoria_v2.md) — segunda auditoria (sobre a v2) pelo assistente 2
- [B_relatorio_assistente_v3.md](B_relatorio_assistente_v3.md) — versão final do assistente 1 após audit_v2

### Parte C — Mapa de atores via `/grill-me`
- [C_grill_transcript.md](C_grill_transcript.md) — transcript integral da sessão `/grill-me`
- [C_mapa_atores.md](C_mapa_atores.md) — mapa final de atores (RACI ou diagrama mermaid)

---

## Assistentes utilizados (modelos distintos — requisito)

- **Assistente 1 (pesquisa):** ChatGPT 5.5 — produz v1, v2, v3
- **Assistente 2 (auditoria):** Claude Sonnet 4.6 — produz audit_v1, audit_v2

## Configuração do autograder

- Marcador presente: [`.autograde-exercise`](.autograde-exercise) (conteúdo: `2.1`)

Para validar localmente:

```bash
autograde validar 2.1
```
