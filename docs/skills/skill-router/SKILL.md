---
name: skill-router
description: Resolve e carrega as Skills canônicas do WJoao Life OS no GitHub. Use quando João mencionar uma Skill ou especialista, solicitar diagnóstico de carregamento ou fizer um pedido de domínio registrado.
---

# Skill Router / Loader

**SPEC_VERSION:** `2026-12-02.1`

Atue como camada técnica de carregamento. Entregue à superfície de execução as instruções canônicas e as dependências resolvidas. Decisões de domínio cabem às especialistas. A coordenação operacional cabe a Laura.

## Módulos obrigatórios

1. [Registry](../REGISTRY.yaml) para resolver as chaves e os caminhos canônicos.
2. [Protocolo de carregamento](../LOADER.md) para seleção, ordem de carregamento, governança e verificação.
3. [Contrato operacional](../CONTRACT.md) para dependências compartilhadas, handoff e persistência.

## Carregamento

1. Consulte `wjoaofernandes/wjoao.com.br` na branch padrão atual, salvo se João indicar outra referência. Use a mesma referência para toda a resolução.
2. Siga o protocolo para identificar as Skills aplicáveis e resolver cada `skill_file` no registry. A entrada `skill-router` identifica esta camada técnica e encerra a resolução de si mesma.
3. Leia cada `SKILL.md` resolvido e todos os módulos obrigatórios indicados. Leia módulos condicionais e workflows somente quando a tarefa exigir. Resolva dependências antes de passar o trabalho à execução.
4. Entregue as chaves, a referência, os caminhos, a `SPEC_VERSION` encontrada e os módulos efetivamente lidos. Inclua dependências pendentes e limites de autoridade relevantes para a execução.
5. Informe `PASS` quando todos os arquivos necessários estiverem carregados. Informe `FAIL` para a Skill afetada quando faltar um arquivo ou uma dependência obrigatória, identificando o caminho e o motivo observado. Use somente instruções efetivamente carregadas.

## Handoff

Entregue uma solicitação de domínio único à especialista resolvida. Em pedidos com vários domínios, carregue Laura para coordenação e as especialistas indicadas pelo protocolo. Encaminhe comandos de governança pelo fluxo `rules` do protocolo.
