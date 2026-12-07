# Escritos del proceso civil (LO 1/2025) (parte 1 de 8) · España

> Plugin `modelos-proceso-civil-espana` · **25 formularios** · parte 1 de 8 · requiere Jurisprudenciator

## Para qué sirve

Escritos procesales civiles: 25 formularios revisados el 17-11-2026, cada uno convertido en una skill que lo rellena paso a paso (demanda, contestación, prueba, vista, recusación, encabezamientos). Parte 1 de 8: demandas, interposiciones y peticiones iniciales, recursos e impugnaciones (parte). Requiere Jurisprudenciator conectado: sin él las skills no redactan ni verifican nada.

Cada formulario es una skill: Claude lo rellena contigo paso a paso y te entrega el escrito en Word, con las normas comprobadas en el BOE a través de Jurisprudenciator.

Esta parte trae:

- **Demandas, interposiciones y peticiones iniciales** (23)
- **Recursos e impugnaciones** (2)

## Las 8 partes de este plugin

«Escritos del proceso civil (LO 1/2025) · España» se ha dividido en 8 plugins para que cada uno cumpla el tamaño máximo del directorio de Claude. Instala la parte que necesites o todas:

- **Parte 1: [`modelos-proceso-civil-espana`](https://github.com/DerechoVirtual/modelos-juridicos-civil-espana/tree/main/plugins/modelos-proceso-civil-espana)** · Demandas, interposiciones y peticiones iniciales, Recursos e impugnaciones (parte)
- Parte 2: [`modelos-proceso-civil-espana-parte-2`](https://github.com/DerechoVirtual/modelos-proceso-civil-espana-parte-2) · Recursos e impugnaciones (parte), Contestaciones, oposiciones y alegaciones (parte)
- Parte 3: [`modelos-proceso-civil-espana-parte-3`](https://github.com/DerechoVirtual/modelos-proceso-civil-espana-parte-3) · Contestaciones, oposiciones y alegaciones (parte), Solicitudes y expedientes (parte)
- Parte 4: [`modelos-proceso-civil-espana-parte-4`](https://github.com/DerechoVirtual/modelos-proceso-civil-espana-parte-4) · Solicitudes y expedientes (parte)
- Parte 5: [`modelos-proceso-civil-espana-parte-5`](https://github.com/DerechoVirtual/modelos-proceso-civil-espana-parte-5) · Solicitudes y expedientes (parte), Escritos de trámite (parte)
- Parte 6: [`modelos-proceso-civil-espana-parte-6`](https://github.com/DerechoVirtual/modelos-proceso-civil-espana-parte-6) · Escritos de trámite (parte)
- Parte 7: [`modelos-proceso-civil-espana-parte-7`](https://github.com/DerechoVirtual/modelos-proceso-civil-espana-parte-7) · Escritos de trámite (parte), Actos y resoluciones de la Administración o del órgano judicial, Contratos, escrituras y documentos (parte)
- Parte 8: [`modelos-proceso-civil-espana-parte-8`](https://github.com/DerechoVirtual/modelos-proceso-civil-espana-parte-8) · Contratos, escrituras y documentos (parte), Comunicaciones, requerimientos y reclamaciones, Otros

## Jurisprudenciator es imprescindible

El plugin trae el conector Jurisprudenciator y cada skill trabaja siempre con él. Antes de redactar, Claude comprueba que responde; si no está conectado, se para y no redacta nada. Todos los datos jurídicos del escrito (artículos vigentes, sentencias con su ECLI, datos registrales) salen de Jurisprudenciator, nunca de memoria. Para conectarlo: https://jurisprudenciator.lexiaipro.org/instalacion (en Claude Code, con `/mcp`).

## Cómo se usa

1. Pide el escrito con tus palabras; Claude elige el formulario.
2. Si no lo encuentra, usa el índice: `/modelos-proceso-civil-espana:indice`.
3. Dale los datos del caso y resuelve las opciones que te plantee. Recibirás el borrador en Word y, en el chat, lo pendiente, las normas comprobadas y el plazo.

El resultado es un borrador para que lo revise un profesional antes de presentarlo.

## Instalación

En Claude Code:

```
/plugin marketplace add DerechoVirtual/modelos-juridicos-civil-espana
/plugin install modelos-proceso-civil-espana@modelos-juridicos-civil-espana
```

En Claude (web, escritorio o Cowork): **Personalizar → Plugins → Añadir marketplace** con `https://github.com/DerechoVirtual/modelos-juridicos-civil-espana`.

## Formularios

La lista completa de esta parte, con el número y el nombre de cada skill, está en el índice (`skills/indice/SKILL.md`), que también puedes invocar con `/modelos-proceso-civil-espana:indice`.

## Privacidad y licencia

Ver `PRIVACY.md` y `LICENSE`.
