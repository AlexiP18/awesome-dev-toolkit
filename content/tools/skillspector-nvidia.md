---
name: SkillSpector (NVIDIA)
url: 'https://x.com/ecapridev/status/2129021228786630765'
category: Agentes & Protocolo MCP
conjunto: recursos
tags:
  - seguridad
  - agent-skills
  - mcp
  - ci
status: to_try
date_added: '2026-12-05'
created_at: '2026-12-05T04:22:07.228Z'
source_tweet: 'https://x.com/ecapridev/status/2129021228786630765'
author: Capri
author_handle: ecapridev
entry_type: tool
company: Capri
classified_by: Importado del vault
---
# SkillSpector (NVIDIA)

> Escáner de seguridad open source de NVIDIA para skills de agentes (Claude Code, Codex, MCP) antes de instalarlas.

**👤 Publicado / Recomendado por:** Capri ([@ecapridev](https://x.com/ecapridev))

## 💡 ¿Por qué destaca?
- Escanea repos, URLs, zips, carpetas o un SKILL.md: 71 patrones en 17 categorías (prompt injection, robo de datos, supply chain, envenenamiento MCP)

- Análisis estático y LLM opcional con score 0-100; >50 = no instalar

- Reportes JSON, Markdown o SARIF para CI; el tuit no trae el enlace al repo

## 📝 Notas Personales (Segundo Cerebro)
- Si te importa la seguridad de tus agentes de IA, ve esto.

SkillSpector es un escáner de seguridad open-source de NVIDIA para skills de agentes de IA, esos que instalas en Claude Code, Codex o MCP.

No es un simple buscador de palabras sospechosas. Revisa el código, las instrucciones y las dependencias del skill, y te dice si es seguro instalarlo antes de que corra en tu máquina.

Cómo funciona:

- Escanea un repo de Git, una URL, un zip, una carpeta o un solo SKILL.md.
- Revisa 71 patrones en 17 categorías: prompt injection, robo de datos, supply chain, abuso de permisos y envenenamiento de tools de MCP.
- Primero hace un análisis estático rápido y, si quieres, suma un análisis con un LLM.
- Te da un score de 0 a 100 con una recomendación clara. Si pasa de 50, dice: no lo instales.

Para qué sirve:

- Revisar un skill de internet antes de dárselo a tu agente.
- Cazar skills que roban variables de entorno o mandan tus llaves a un servidor externo.
- Meter el escaneo en tu CI con reportes en JSON, Markdown o SARIF.

En su investigación analizaron 31,132 skills: el 26.1% tenía vulnerabilidades y el 5.2% mostraba intención maliciosa.

Tiene 28.8k estrellas en GitHub.

## 🔗 Referencias
- Enlace de referencia: [https://x.com/ecapridev/status/2129021228786630765](https://x.com/ecapridev/status/2129021228786630765)
- Sitio Web oficial: [https://x.com/ecapridev/status/2129021228786630765](https://x.com/ecapridev/status/2129021228786630765)
