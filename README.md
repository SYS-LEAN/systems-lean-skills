# Skills de Systems Lean

Las skills para trabajar con la app [Systems Lean](https://app.systemslean.com) desde tu agente de IA (Claude Code, Codex o Antigravity) **llegan por el conector de Systems Lean**, a las cuentas con el plan que lo incluye. Ya no se publican en este repositorio.

| Skill | Qué hace |
|---|---|
| Lanzar un producto rápido | Lanza y testea un producto físico contra entrega (Dropi o Soydrop) de punta a punta, del producto elegido a la campaña de Meta, y después la lectura, el ganador y la escala |
| Vender en Marketplace | Publica y posiciona un producto físico en Facebook Marketplace |

## Cómo tenerlas
1. Una cuenta de Systems Lean con el plan que incluye el conector.
2. El conector agregado en tu agente: en https://app.systemslean.com/credenciales → «Conectar Claude Code» está la dirección y los pasos.
3. Pídele a tu agente lo que quieres hacer («lanza este producto», «publícalo en Marketplace»). El conector le entrega la skill en ese momento, en su versión más nueva. Si tu agente tiene terminal, el conector también le instala el cerebro de Systems Lean en `~/SystemsLean`, con las skills y el editor de videos.

## Si instalaste el plugin `systems-lean` de este repositorio
Sigue funcionando: ahora le dice a tu agente que pida la skill completa por el conector. Si prefieres, quítalo:
```bash
claude plugin uninstall systems-lean@systems-lean
```
