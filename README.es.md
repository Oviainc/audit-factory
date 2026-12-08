![OVIA Audit Factory](docs/banner.svg)

# OVIA Audit Factory

El motor de ventas y los generadores de campañas detrás de las ofertas de operaciones de IA gestionadas de OVIA. Tres herramientas funcionales, una sola regla: **todo es un borrador preparado, una persona aprueba antes de cualquier envío.**

## OVIA Inc Studio Lab

OVIA es un estudio y un laboratorio que diseña, construye y opera tecnología para cualquiera, en cualquier dominio: sistemas que responden, aprenden, crean, sumergen, aseguran y perduran, todo gestionado de principio a fin.

Este repositorio es el taller detrás de ese trabajo: el motor de evaluación que lee el sitio web de una empresa como lo haría un cliente, las campañas de rescate y de caza que siguen los presupuestos sin firmar y los documentos que faltan, y los paquetes que convierten los hallazgos en una primera conversación. Cada producción es un borrador preparado. Nada se envía hasta que una persona lo aprueba, y nada en un borrador inventa lo que un sitio web no puede probar.

Ediciones: [English](README.md) · [Français](README.fr.md) · Español (este archivo)

## 1. Motor de evaluación de sitios web

Déle un nombre de empresa y un sitio web; ejecuta 21 comprobaciones sobre accesibilidad, contactabilidad, reservas y confianza, puntúa el sitio sobre 100 y produce una evaluación de una página (Markdown / HTML / PDF / JSON) con las correcciones principales primero. Lo que un sitio web no puede probar, un teléfono sin respuesta, las respuestas a reseñas, se reporta como **No comprobado**, nunca inventado.

```bash
python -m audit_factory "Example Dental" https://example.com --out audits/
python -m audit_factory --csv prospects.csv --out audits/   # batch
```

## 2. Rescate de presupuestos por vencer

Trabaja los presupuestos sin firmar de un contratista por orden de antigüedad. Un CSV de presupuestos entra, una campaña de seguimiento preparada sale: cuatro etapas (contacto amable, recordatorio de valor, aviso de vencimiento, última llamada), cada una redactada en el idioma del cliente, EN / FR / ES.

```bash
python generate_rescue.py quotes.csv campaign.md
```

## 3. Chasse aux Pièces, la caza de documentos

Construida para firmas contables en temporada de impuestos: los expedientes de clientes a los que aún faltan comprobantes, recibos y formularios, perseguidos por etapas según los días que quedan antes del vencimiento (lista anticipada → amable → apremiante → urgente → última llamada → vencido), cada borrador nombrando las piezas exactas que faltan, en EN / FR / ES. Los expedientes completos se omiten automáticamente.

```bash
python generate_pieces.py clients.csv campaign.md
```

## 4. Baromètre Territorial, el benchmark territorial

Una campaña territorial para una autoridad regional, una cámara de comercio o un organismo de desarrollo económico: un registro de empresas locales con etiquetas de sector y municipio, cada una evaluada, comparadas en una matriz sector × municipio, y entregadas como un informe listo para el consejo, con un seguimiento de cohorte de recuperación. Los guiones de llamadas misteriosas para la campaña se incluyen junto a él.

```bash
python generate_territory.py roster.csv audits/ "Territory name" out/
```

## 5. Paquetes de contacto

Para cada empresa evaluada, un paquete: el canal que realmente la alcanza (correo, formulario o guion telefónico), el borrador exacto y los hallazgos en los que se apoya. Los borradores no llevan precios públicos y cierran con "Got questions?".

## 6. Paquetes de agentes instalables (examples/)

Instalaciones solo por configuración para el recepcionista de IA de OVIA, cada archivo es la configuración completa de una empresa ficticia, lista para adaptar:

- `funeral_switchboard.yaml`: respuesta fuera de horario para funerarias
- `registration_desk.yaml`: reservas y listas de espera para campamentos y escuelas de esquí
- `sinistre_first_response.yaml`: línea de primera respuesta 24/7 para empresas de restauración por daños de agua o fuego: registro con marca de tiempo, fotos solicitadas en la llamada, equipo de guardia despachado, expediente listo para la aseguradora

## Tests

```bash
python -m pytest tests/ -q   # 19 passed
```

## Licencia

Apache-2.0. Construido y operado por OVIA Inc Studio Lab.
