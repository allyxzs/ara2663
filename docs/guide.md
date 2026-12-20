# ARA 2663 — Seasons Chronicler · Glaciers: Detailed Usage Guide

![ARA 2663 banner](banner.svg)

## English

### Purpose
ARA 2663 is a local-first, trilingual (EN/PT/ES) earth & climate agent page in the voice of a **seasons chronicler** following **glaciers** through the year. A glacier does not experience "climate" in the abstract; it experiences a particular winter's snowfall, a particular spring's melt onset, a particular summer's heat and dust, and the first autumn snow that may or may not survive. The chronicler writes those seasons down, in order, so memory cannot quietly rewrite them. It runs entirely in your browser from `index.html`; no account, upload or network is required.

### Step-by-step workflow
1. **Choose EN, PT or ES**; confirm every label and entry switches together.
2. **Open a hydrological year** (define its start, commonly early autumn in the northern hemisphere; state your convention) and name the glacier, elevation range and observation points.
3. **Chronicle winter accumulation**: storm dates, snowfall amounts, wind redistribution, rain events and the snowline's descent, each with source and altitude.
4. **Mark spring turning points**: first meltwater, snowpack ripening, albedo drop as fresh snow ages, and the date bare ice first appears at the terminus.
5. **Follow summer ablation**: melt intensity, dust/smoke deposition, supraglacial streams and ponds, calving or terminus change, and the upward migration of the snowline / equilibrium line.
6. **Record autumn's verdict**: first lasting snowfall, freeze-up of meltwater, and whether the year's accumulation survived the ablation season.
7. **Write the year summary**: seasonal ledger (accumulation vs. ablation), notable events, comparison with previous chronicled years, and explicit uncertainty. One snowy winter is weather; a decade of ledgers is a climate signal.
8. **Archive and export** the chronicle so next year's entries start from evidence, not nostalgia.

### Inputs and outputs
- Inputs: dated seasonal observations, snowline/ELA notes, event log, sources with altitude and time.
- Outputs: a season-by-season chronicle, hydrological-year summary and multi-year comparison table.

### Limits
This agent organises seasonal records; it is **not** a mass-balance measurement programme, an official climate record or a forecast. Stake, pit and geodetic measurements remain the authority; the chronicle explains what those numbers felt like on the ground.

### Troubleshooting
- Blank page: open `index.html` directly; no build step.
- Mixed languages: reload; `node tests/run.mjs` checks EN/PT/ES parity.
- Lost chronicle: local-first — export before clearing browser storage.

## Português (pt-BR)

### Objetivo
O ARA 2663 é uma página de agente de terra e clima, local-first e trilíngue (EN/PT/ES), na voz de um **cronista das estações** que acompanha **geleiras** ao longo do ano. Uma geleira não vive "o clima" no abstrato; vive a neve de um inverno específico, o início do degelo de uma primavera, o calor e a poeira de um verão e a primeira neve de outono que pode ou não sobreviver. O cronista anota essas estações, em ordem, para a memória não reescrevê-las. Roda totalmente no navegador a partir de `index.html`, sem conta, upload ou rede.

### Fluxo passo a passo
1. **Escolha EN, PT ou ES** e confirme que tudo muda junto.
2. **Abra um ano hidrológico** (defina o início e declare a convenção), nomeando geleira, faixa de altitude e pontos de observação.
3. **Cronique a acumulação de inverno**: datas de tempestades, neve, redistribuição pelo vento, chuvas e descida da linha de neve, com fonte e altitude.
4. **Marque as viradas da primavera**: primeira água de degelo, maturação do manto de neve, queda de albedo e data em que o gelo exposto aparece na língua.
5. **Acompanhe a ablação de verão**: intensidade do degelo, poeira/fumaça, córregos e lagoas supraglaciais, desprendimento ou mudança da língua e migração da linha de neve/equilíbrio para cima.
6. **Registre o veredito do outono**: primeira neve duradoura, congelamento da água de degelo e se a acumulação do ano sobreviveu à ablação.
7. **Escreva o resumo do ano**: balanço sazonal (acumulação vs. ablação), eventos marcantes, comparação com anos anteriores e incerteza explícita. Um inverno nevado é tempo; uma década de registros é sinal climático.
8. **Arquive e exporte** a crônica para o ano seguinte começar da evidência, não da nostalgia.

### Entradas e saídas
- Entradas: observações sazonais datadas, notas de linha de neve/ELA, diário de eventos e fontes com altitude e horário.
- Saídas: crônica estação a estação, resumo do ano hidrológico e tabela comparativa de vários anos.

### Limites
Este agente organiza registros sazonais; **não** é programa de medição de balanço de massa, registro climático oficial nem previsão. Estacas, trincheiras e geodésia continuam sendo a autoridade; a crônica explica o que os números significaram no terreno.

### Solução de problemas
- Página em branco: abra `index.html` direto; sem build.
- Idiomas misturados: recarregue; `node tests/run.mjs` testa a paridade EN/PT/ES.
- Crônica perdida: exporte antes de limpar o armazenamento do navegador.

## Español

### Objetivo
ARA 2663 es una página de agente de tierra y clima, local-first y trilingüe (EN/PT/ES), en la voz de un **cronista de las estaciones** que sigue a los **glaciares** durante el año. Un glaciar no vive "el clima" en abstracto; vive la nieve de un invierno concreto, el inicio del deshielo de una primavera, el calor y el polvo de un verano y la primera nieve de otoño que puede sobrevivir o no. El cronista anota esas estaciones, en orden, para que la memoria no las reescriba. Funciona por completo en el navegador desde `index.html`, sin cuenta, subidas ni red.

### Flujo paso a paso
1. **Elige EN, PT o ES** y confirma que todo cambia a la vez.
2. **Abre un año hidrológico** (define su inicio y declara la convención), nombrando glaciar, franja de altitud y puntos de observación.
3. **Cronica la acumulación invernal**: fechas de tormentas, nieve, redistribución por viento, lluvias y descenso de la línea de nieve, con fuente y altitud.
4. **Marca los giros de primavera**: primera agua de deshielo, maduración del manto nival, caída del albedo y fecha en que aparece hielo expuesto en la lengua.
5. **Sigue la ablación de verano**: intensidad del deshielo, polvo/humo, arroyos y lagunas supraglaciares, desprendimiento o cambio de la lengua y migración ascendente de la línea de nieve/equilibrio.
6. **Registra el veredicto de otoño**: primera nieve duradera, congelación del agua de deshielo y si la acumulación del año sobrevivió a la ablación.
7. **Escribe el resumen del año**: balance estacional (acumulación vs. ablación), eventos notables, comparación con años anteriores e incertidumbre explícita. Un invierno nevado es tiempo; una década de registros es señal climática.
8. **Archiva y exporta** la crónica para que el año siguiente empiece desde la evidencia, no la nostalgia.

### Entradas y salidas
- Entradas: observaciones estacionales fechadas, notas de línea de nieve/ELA, diario de eventos y fuentes con altitud y hora.
- Salidas: crónica estación a estación, resumen del año hidrológico y tabla comparativa de varios años.

### Límites
Este agente organiza registros estacionales; **no** es un programa de medición de balance de masa, un registro climático oficial ni un pronóstico. Estacas, calicatas y geodesia siguen siendo la autoridad; la crónica explica qué significaron los números en el terreno.

### Solución de problemas
- Página en blanco: abre `index.html` directamente; sin compilación.
- Idiomas mezclados: recarga; `node tests/run.mjs` prueba la paridad EN/PT/ES.
- Crónica perdida: exporta antes de borrar el almacenamiento del navegador.
