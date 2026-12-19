# No AI slop CR 🇨🇷

El no-ai-slop para Costa Rica: un skill que le quita la "paja" de IA a los textos de negocios en español tico sin perder la voz de quien escribe.

Hecho para correos, cotizaciones, informes, propuestas y comunicados que se escriben en empresas costarricenses. Protege lo que hace que un texto suene de aquí: el usted, la cortesía, don y doña, y el vocabulario local.

Está basado en [No AI Slop](https://github.com/petergyang/no-ai-slop) de Peter Yang y en la guía [Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing) de los editores de Wikipedia, adaptado al español y a la forma en que se escribe en las empresas ticas.

## El problema

La IA escribe correos, informes y propuestas limpios que suenan todos igual:

- "No se trata del precio, sino del valor."
- "Cabe destacar que, en el dinámico mundo actual, la innovación juega un papel fundamental."
- "¡Claro! Aquí tienes el correo. No dudes en contactarme."

Y cuando se usa para editar, muchas veces borra lo que hace que el texto suene a una persona de aquí: el usted, el "con mucho gusto", el "quedo atento", el don y doña, la planilla y el aguinaldo. Además mete palabras de España o de México y cambia el usted por tú.

Este skill quita la paja y protege todo eso.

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

## Proyectos relacionados

Si necesitas otra variedad del español o un enfoque más general, estos proyectos pueden servirte:

- **[No AI Slop](https://github.com/petergyang/no-ai-slop)** de Peter Yang: el original en inglés en el que se basa este skill.
- **[stop-slop-spanish](https://github.com/sohantanna/stop-slop-spanish)**: adaptación al español de Stop Slop, con cobertura de todas las variedades del idioma y buenas reglas de coherencia regional.
- **[Humanízalo](https://github.com/Hainrixz/humanizalo)**: skill bilingüe (español e inglés) que detecta 40 señales de IA y reescribe el texto.
- **[humanizer](https://github.com/blader/humanizer)**: el skill en inglés basado en la guía de Wikipedia del que salieron muchas versiones.

La diferencia de este proyecto es el enfoque: español de negocios de Costa Rica, con reglas para proteger el trato, la cortesía y el vocabulario local.

## Contribuir

Si encuentras una frase de IA que el skill no atrapa, o una expresión tica que está cortando y no debería, abre un issue con un ejemplo real (sin datos de clientes ni personas).

## Créditos y licencias

- **[No AI Slop](https://github.com/petergyang/no-ai-slop)** de Peter Yang (licencia MIT). La estructura del skill, los modos Editar y Detectar, los principios de edición y la lista de revisión vienen de ahí, traducidos y adaptados. Basado en la versión del commit [`000650b`](https://github.com/petergyang/no-ai-slop/tree/000650b156983f5159695b441477f4e63b25dc85).
- **[Wikipedia:Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing)**, de WikiProject AI Cleanup (licencia CC BY-SA 4.0). De ahí se tomaron como ideas varios patrones: la conexión vaga, las advertencias de cubrirse, la evasión del verbo "ser", la regla de tres, el ritmo de oraciones iguales y la lista de señales que no sirven para detectar IA. Los textos de este repositorio son propios; no se copió texto de Wikipedia.

Este proyecto se publica con licencia MIT. Ver [LICENSE](LICENSE).
