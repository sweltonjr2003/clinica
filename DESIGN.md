# DESIGN.md · Clínica Wiza

> If this file and the code disagree, the code wins until the person decides. Note the conflict under Open questions.

## Product
Clínica geral presencial (Clínica Wiza). Pacientes agendam consultas e consultam serviços/médicos pelo site. Main job: agendar uma consulta em poucos passos.

## Audience and voice
Pacientes de todas as idades. Voz acolhedora e simples, palavras curtas e claras. Português (Brasil); datas 14/11, horários 18h30, dinheiro em kz (ex.: 30.000 kz).

## Mood
Words: acolhedor, limpo, confiável. Never like: aparência de dashboard genérico, excesso de dados, cores neon, layout denso.

## Brand
Logo: Clínica Wiza (assets/images/logo.png). Primary: #5d9c42. Hover/pressed: #487833. Fills: #e6e6e6, #93c87c. Success: #75b958. Surfaces: #ffffff. Font: Inter (assumed). Icon set: outline (Lucide).

## References
- Apple Health — take: tipografia clara, cards brancos, muito espaço; avoid: excesso de dados.

## Constraints
Web responsivo mobile-first (390 px e 1280 px). Tema claro apenas. WCAG AA, texto legível, alvos de toque ≥44 px. Ícones outline (Lucide). Motion apenas para confirmações.

## Decisions log
- 2026-12-01 — Home redesenhada do zero no pencil: desktop 1280, mobile 390 e modal de agendamento (default), usando tokens do design system.
- 2026-12-01 — Home implementada em index.html (responsivo mobile-first) com modal e menu mobile.
- 2026-11-27 — Cor primária verde #5d9c42 (paleta nova).
- 2026-11-27 — Marca atualizada para Clínica Wiza com logo.
- 2026-11-27 — Imagens Unsplash (contexto africano) aplicadas.
- 2026-11-27 — Modal de agendamento (desktop + mobile); dashboards removidos.
- 2026-11-27 — Versões mobile (390px) criadas.

## Animation notes (for code)
- Hero: fade-in suave (opacity 0→1, 400ms) do conteúdo; gradiente estático.
- Cards (serviços/médicos/depoimentos): hover translateY(-4px) + sombra, 200ms ease.
- Botões: hover scale(1.02) e pressed scale(0.98), 150ms.
- Modal de agendamento: overlay fade-in 200ms; modal slide-up 250ms.
- Header: sticky com sombra ao rolar.
- Scroll: smooth scroll para âncoras.
- Apenas confirmações com motion; respeitar prefers-reduced-motion.

## Open questions
- Restaurar o guia de foundations e os componentes reutilizáveis do backup após o reset do canvas? (home foi reconstruída usando apenas tokens)