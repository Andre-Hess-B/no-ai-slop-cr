# No AI slop CR 🇨🇷

El no-ai-slop para Costa Rica: un skill para humanizar textos de negocios en español tico. Le quita la "paja" de IA a un correo, una cotización o un informe para que no suene a ChatGPT, sin perder la voz de quien escribe.

Hecho para correos, cotizaciones, informes, propuestas y comunicados que se escriben en empresas costarricenses. Protege lo que hace que un texto suene de aquí: el usted, la cortesía, don y doña, y el vocabulario local.

Está basado en [No AI Slop](https://github.com/petergyang/no-ai-slop) de Peter Yang y en la guía [Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing) de los editores de Wikipedia, adaptado al español y a la forma en que se escribe en las empresas ticas.

Hecho en Costa Rica por [André Hess](https://github.com/Andre-Hess-B). Versión 1.1.0, diciembre de 2026. Ver [CHANGELOG](CHANGELOG.md).

## El problema

La IA escribe correos, informes y propuestas limpios que suenan todos igual:

- "No se trata del precio, sino del valor."
- "Cabe destacar que, en el dinámico mundo actual, la innovación juega un papel fundamental."
- "¡Claro! Aquí tienes el correo. No dudes en contactarme."

Y cuando se usa para editar, muchas veces borra lo que hace que el texto suene a una persona de aquí: el usted, el "con mucho gusto", el "quedo atento", el don y doña, la planilla y el aguinaldo. Además mete palabras de España o de México y cambia el usted por tú.

Este skill quita la paja y protege todo eso.

## Ejemplo: antes y después

Un correo de seguimiento escrito con un chatbot (empresa y persona inventadas para el ejemplo).

**Antes**

> ¡Hola! Espero que te encuentres muy bien.
>
> Cabe destacar que, en el dinámico mundo empresarial actual, contar con un proveedor confiable juega un papel fundamental. No se trata solo del precio, sino del valor que aportamos.
>
> Por ello, queremos darle seguimiento a la cotización enviada, la cual se erige como una solución integral, robusta y escalable, diseñada para potenciar la productividad de su equipo.
>
> Quedamos atentos a sus comentarios. ¡No dudes en contactarnos si tienes alguna consulta!
>
> Saludos cordiales,

**Después**

> Buenos días, doña Laura. Espero que se encuentre bien.
>
> Le escribo para dar seguimiento a la cotización que le enviamos el 10 de diciembre por los 12 equipos para la oficina de Heredia. El precio se mantiene hasta el 31 de enero.
>
> ¿Tiene alguna duda sobre los plazos de entrega o la forma de pago? Con gusto coordinamos una llamada esta semana.
>
> Quedo atento a sus comentarios.
>
> Saludos cordiales,

**Qué cambió**
- Unificó el trato a usted. El original mezclaba "te encuentres" y "no dudes" con "su equipo", la señal típica de un texto pegado desde un chatbot.
- Quitó las frases vacías ("Cabe destacar", "en el dinámico mundo empresarial actual") y el contraste "No se trata solo del precio, sino del valor".
- Quitó la grandilocuencia: "se erige como una solución integral, robusta y escalable".
- Mantuvo la cortesía tica: "Espero que se encuentre bien", "Quedo atento", "Saludos cordiales".
- No inventó datos. Marcó que faltaban la fecha, el detalle y la vigencia de la cotización, y la persona los completó.

## Cómo instalarlo

**En Claude (web o escritorio).** Descarga el repositorio como ZIP, o comprime solo la carpeta `skills/no-ai-slop-cr`, y súbelo en **Plugins › Add › Upload plugin** (los menús pueden aparecer en inglés).

**Para toda una organización en Claude.** Una persona con rol de owner lo sube en **Organization settings › Library › Plugins** y verifica que "Plugins and skills" esté activado en **Library › Policy**.

**En Claude Code u otro agente.** Pega esto en el agente:

```text
Instala el skill /no-ai-slop-cr de forma global desde https://github.com/Andre-Hess-B/no-ai-slop-cr
```

O con `npx`:

```sh
npx skills add Andre-Hess-B/no-ai-slop-cr --skill no-ai-slop-cr --global --yes
```

## Cómo usarlo

Es un solo skill con tres modos. Escoge según lo que necesites.

### Editar: cuando ya tienes un borrador y quieres mejorarlo

```text
/no-ai-slop-cr (tu texto)
```

Úsalo antes de enviar un correo a un cliente, un informe a gerencia, una propuesta, un comunicado interno o una publicación en LinkedIn. Devuelve el texto completo editado y una lista corta de qué cambió. Hace la edición mínima: si una oración ya está bien, la deja.

### Detectar: cuando quieres saber qué suena a IA sin que te lo reescriban

```text
/no-ai-slop-cr ¿esto suena a IA? (tu texto)
```

Úsalo para revisar un texto que te mandaron, para aprender a ver los patrones o cuando prefieres corregir tú. Cita cada línea con un patrón y te dice cómo arreglarla. No adivina quién lo escribió ni pone nota, porque los detectores automáticos se equivocan mucho.

### Parodia: para reírse o entrenar el ojo

```text
/no-ai-slop-cr escribe un post de LinkedIn lleno de paja sobre (tema)
```

Exagera todos los patrones a propósito. Sirve para capacitaciones, para mostrarle a un equipo cómo se ve la paja o simplemente para reírse un rato.

## Qué detecta

**Paja de IA en español**
1. **Contrastes binarios.** "No se trata de X, sino de Y."
2. **Vocabulario de IA.** potenciar, impulsar, sinergia, robusto, ecosistema, panorama, crucial.
3. **Frases vacías.** "cabe destacar", "en el mundo actual", "sin lugar a dudas".
4. **Calcos del inglés.** "hacer sentido", "juega un papel crucial", "al final del día".
5. **Gerundio de relleno.** "..., destacando nuestro compromiso con la excelencia."
6. **Grandilocuencia.** "marca un antes y un después", "se erige como referente".
7. **Conexión vaga.** "vinculado a", "asociado a" en vez de decir la relación.
8. **Atribución difusa.** "los expertos coinciden", "diversos estudios muestran".
9. **Advertencias de cubrirse.** "debe tomarse como orientativo y no como definitivo".
10. **Restos de chat.** "¡Claro!", "Aquí tienes", "[Nombre del cliente]".
11. **Mezcla de tú y usted.** La señal más común de un correo pegado desde un chatbot en Costa Rica.
12. **Ritmo de robot, regla de tres, cierres "inspiradores" y resúmenes finales.**

**Lo que protege**
- El ustedeo, y el vos cuando el autor lo usa.
- La cortesía tica: "con mucho gusto", "quedo atento", "quedo a la orden", "saludos cordiales".
- Don y doña.
- El vocabulario local: planilla, aguinaldo, CCSS, Hacienda, factura electrónica, SINPE Móvil, colones, SICOP.
- Usos ticos como "ocupo" o "un momentico", y el registro informal ("mae", "diay") solo donde el autor ya lo usaba.

También corrige mayúsculas copiadas del inglés en títulos, días y meses, y el uso de los dos puntos.

## Qué hay adentro

- [`skills/no-ai-slop-cr/SKILL.md`](skills/no-ai-slop-cr/SKILL.md): las reglas de edición, lo que se protege y el flujo de trabajo.
- [`skills/no-ai-slop-cr/eval.md`](skills/no-ai-slop-cr/eval.md): la lista que el skill revisa antes de entregar.
- [`CHANGELOG.md`](CHANGELOG.md): los cambios de cada versión.

## Preguntas frecuentes

**¿Cambia el usted por tú?**
No. Mantiene el trato que usa quien escribe: usted, o vos en mensajes informales. Si el texto mezcla tú y usted, lo unifica al trato del autor, que en Costa Rica casi siempre es usted.

**¿Detecta si un texto lo escribió una IA?**
No adivina quién lo escribió. En el modo Detectar cita cada línea con un patrón y explica cómo arreglarla, para que puedas revisarlo tú.

**¿Sirve para textos en inglés?**
Sí. Aplica en inglés los principios de fondo, como la edición mínima, lo concreto y los verbos directos. Las reglas de Costa Rica se aplican solo a textos en español.

**¿Sirve para otros países?**
Las reglas generales sirven para cualquier español, pero el trato, la cortesía y el vocabulario que protege son de Costa Rica. Para otras variedades, mira stop-slop-spanish en Proyectos relacionados.

**¿En qué agentes funciona?**
En Claude (web, escritorio y Claude Code) y en otros agentes que leen archivos SKILL.md, como Codex o Cursor.

## Proyectos relacionados

Si necesitas otra variedad del español o un enfoque más general, estos proyectos pueden servirte:

- **[No AI Slop](https://github.com/petergyang/no-ai-slop)** de Peter Yang: el original en inglés en el que se basa este skill.
- **[stop-slop-spanish](https://github.com/sohantanna/stop-slop-spanish)**: adaptación al español de Stop Slop, con cobertura de todas las variedades del idioma y buenas reglas de coherencia regional.
- **[Humanízalo](https://github.com/Hainrixz/humanizalo)**: skill bilingüe (español e inglés) que detecta 40 señales de IA y reescribe el texto.
- **[humanizer](https://github.com/blader/humanizer)**: el skill en inglés basado en la guía de Wikipedia del que salieron muchas versiones.

La diferencia de este proyecto es el enfoque: español de negocios de Costa Rica, con reglas para proteger el trato, la cortesía y el vocabulario local.

## In English

**No AI Slop CR** is an agent skill that removes AI-sounding patterns ("AI slop") from business writing in Costa Rican Spanish while keeping the writer's voice. It protects the Costa Rican conventions that generic humanizers tend to "fix": *ustedeo* (usted as the default, warm form of address, even among colleagues), local courtesy formulas, *don* and *doña*, and local business vocabulary such as *planilla*, *aguinaldo*, CCSS and SINPE. It has three modes: edit, detect and satire. It works in Claude, Claude Code and other agents that read SKILL.md files.

```sh
npx skills add Andre-Hess-B/no-ai-slop-cr --skill no-ai-slop-cr --global --yes
```

## Contribuir

Si encuentras una frase de IA que el skill no atrapa, o una expresión tica que está cortando y no debería, abre un issue con un ejemplo real (sin datos de clientes ni personas).

## Créditos y licencias

- **[No AI Slop](https://github.com/petergyang/no-ai-slop)** de Peter Yang (licencia MIT). La estructura del skill, los modos Editar y Detectar, los principios de edición y la lista de revisión vienen de ahí, traducidos y adaptados. Basado en la versión del commit [`000650b`](https://github.com/petergyang/no-ai-slop/tree/000650b156983f5159695b441477f4e63b25dc85).
- **[Wikipedia:Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing)**, de WikiProject AI Cleanup (licencia CC BY-SA 4.0). De ahí se tomaron como ideas varios patrones: la conexión vaga, las advertencias de cubrirse, la evasión del verbo "ser", la regla de tres, el ritmo de oraciones iguales y la lista de señales que no sirven para detectar IA. Los textos de este repositorio son propios; no se copió texto de Wikipedia.

Este proyecto se publica con licencia MIT. Ver [LICENSE](LICENSE).
