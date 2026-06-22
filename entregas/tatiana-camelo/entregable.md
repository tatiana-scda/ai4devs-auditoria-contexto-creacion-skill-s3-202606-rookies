# Entregable · Sesión 3 — Copilotos IA

- **Nombre / usuario:** Tatiana Camelo
- **Fecha de entrega:** 22/06/2026
- **IA:** Mistral Vibe (No usé Claude)
- **Repo auditado en la Parte A**: Task s2_

---

## 1. Hallazgos de la auditoría (Parte A)

> 3-5 cosas que el agente **no pudo inferir** del código y que tendrías que decirle explícitamente.
> Redáctalas para que otra persona las entienda sin contexto adicional. **Sin código propietario ni secretos.**

1. Inventó uso de patrones de colores que no hay en el proyecto 

2. Como el proyecto no es muy complejo, repetió mucha información que ya tenia en los archivos de OpenSpec

3. La IA define que la IDE tiene que ser WebStorm por tener `.idea`,  pero no hay esta defición.

---

## 2. SKILL.md de la skill creada (Parte B)

> Pega aquí el contenido completo de tu `.claude/skills/<nombre-skill>/SKILL.md`
> (o enlaza al archivo en tu repositorio sandbox).

```markdown

---
name: commit-pattern
description: Following the conventional commit format, add the JIRA ticket number and create the commit message based on the changes made in the code. If no JIRA ticket found, use a generic reference number of BONUS-0000.
user-invocable: true
allowed-tools:
  - read_file
  - grep
  - ask_user_question
---

# Commit pattern skill

This skill helps create commit messages following the conventional commit format.
---

## 3. Diario de decisiones

*Skill creada:*  commit-pattern

*Decisiones de diseño tomadas:*
- No dar muchos detalles para ver las deciciones de la IA

*Qué me resultó fácil:*
- Definir skill
- Referencia a conventional commit format, que es un patrón que ya existe, no hacendo falta muchas definiciones

*Qué me resultó ambiguo o difícil de decidir:*
- Defenir comportamento en error cuando no hay referebcia de ticket de Jira

*Tiempo real invertido:*
-   30 minutos

*Qué probarías si tuvieras más tiempo:*
- Darle más ejemplos
- No elegí formato para ver su decisión, pero el formato ideal: <tipo>(JIRA-000): <detalles>
- IA no identificó el renombramiento del archivo de entrega.

*¿Usaste IA para crear la skill?* (qué partes generaste con IA y qué partes decidiste tú)
No, solo miré en patrón del archivo y la crie yo.

### Resultado de la prueba (Paso 8)

- ¿Se activó cuando lo esperabas?
En la primera vez, la IA no reconoció el comando
- ¿El resultado fue el que querías?
No
- Si no, ¿qué crees que falló? (no la "arregles" — documenta el primer intento)
El archivo habia sido renombreado y lo anadió con el nombre anterior en el commit.


>[task-s3 f4f60f8] feat(skills): add commit-pattern skill and document architecture analysis [BONUS-0000]
> 2 files changed, 13 insertions(+), 71 deletions(-)
> create mode 100644 .vibe/skills/commit-pattern/SKILL.md
> create mode 100644 ENTREGA.md


Detalles:

Hash: f4f60f8
Branch: task-s3
Mensaje: feat(skills): add commit-pattern skill and document architecture analysis [BONUS-0000]
Archivos: 2 archivos modificados
✅ 
.vibe/skills/commit-pattern/SKILL.md
 (nuevo)
✅ ENTREGA.md (actualizado)