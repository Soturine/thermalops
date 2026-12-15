# Adaptive engineering and evaluation review — thermalops

2026-12-15 | Documentary review / PROPOSED / tests NOT_RUN. Scope: repository entrypoint and open PR metadata; not a full source, runtime or security audit.

## Observed baseline
README.md: M0 de diagnóstico/manutenção de impressoras; aplicação Windows, adaptadores e evidências de observação/inferência.

## Method selection and rationale
Engenharia de sistemas e risk-based testing, state-model para diagnóstico, contratos de adaptador e exploração controlada. Avaliar agente pela utilidade do diagnóstico com observações independentes, não lista rígida de marcas ou sintomas.

## Candidate qualification scenarios
Dispositivo ausente, informação conflitante, falha de leitura e modelo desconhecido devem preservar incerteza. Diferenciar observação real de recomendação; validar autorização antes de qualquer ação de reparo. Comparar diagnóstico manual, simulação e HIL autorizado, quando disponível.

## Boundaries and next evidence
Não alterar equipamento ou disparar ações reais nesta revisão. Preservar vendor-neutralidade, limites de segurança e trilha de evidências; nenhuma alegação de hardware qualificado.

## Adaptive lifecycle decision
Before material discovery, development, audit, correction or promotion inspect actual code, requirements, tests, prior decisions and risk. Compare the current approach, alternative approaches (including novel ones), hybrid and simplification/no change. Research up-to-date primary sources when it can change a material decision; record date/version, evidence, fit, cost and limitations; if unavailable or unauthorized say so. No fixed methodology registry, mandatory TDD or indiscriminate removal of deterministic checks. Audit whether tests protect a capability or essential contract; accept alternate valid solutions; preserve approved criteria/frozen regressions, test negative and benign controls, distinguish real execution from mock, and qualify the grader. Reassess when evidence changes. Use the smallest sufficient process; no new dependencies, universal gate or metric-count target. All proposed examples NOT_RUN.

## Research leads (recheck at adoption)
- https://csrc.nist.gov/Projects/ssdf
- https://standards.ieee.org/ieee/29119-4/7500/
