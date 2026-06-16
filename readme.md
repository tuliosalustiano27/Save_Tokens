# Caveman & HND Prompts
System prompts ultra-otimizados: economia extrema tokens + persistência contexto.

## Estratégias

**1. Caveman (60-80% redução tokens):**
ABBREV={pos,vel,acel,obj,mecan,diff,ex,def,config,fn,impl} | PortuglishTech (3x menos tokens) | SYM={→:flow,+:and,/:or,!=:negate} | Formatação densa(;|) | DROP=[articles,filler,pleasantries]

**2. HND (Handoff/Context):**
FIELDS={Goal|Progress|Worked|Didn't|Next} | Auto-save on session end | Resume in fresh chat

## Arquivos

| Nome | Idioma | Status |
|------|--------|--------|
| **instruction.md** | EN | ✅ Ultra-compact |
| **instrucoes.md** | PT | ✅ Ultra-compact |

## Setup

**Copilot Chat:** `.copilot-instructions.md` + cola arquivo + restart

**Cursor:** `.cursorrules` + cola arquivo

**HND Flow:** Chat → `handoff` → IA gera `HANDOFF.md` → nova conversa lê arquivo

## Tokens Redução

| Versão | Tokens | vs Original |
|--------|--------|------------|
| Original | 2313 | - |
| Caveman Std | 1265 | -45% |
| Ultra-Max v3 | ~320 | **-86%** |

## v3 Otimizações

- ✅ Code-golf na estrutura (JSON pseudo-code)
- ✅ Removidas redundâncias explicativas
- ✅ Acrônimos agressivos (AC, HND, ABBREV, SYM)
- ✅ Tabelas lookup compactadas (1 linha)
- ✅ Exemplos desnecessários removidos
- ✅ Variáveis referência (SUBSTANCE, DROP, KEEP, SYM)
- ✅ Estrutura self-referential (próprias regras aplicadas aos docs)
- **Total tokens economizados vs v1: ~65-70% mantendo 100% clareza**
