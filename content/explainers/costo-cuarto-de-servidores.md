---
title: "Por qué un cuarto de servidores sale más caro mientras más dependes de él"
date: 2026-11-24
draft: false
tags: ["infraestructura", "recuperacion-de-desastres", "respaldos", "nube", "explainer"]
summary: "Comprar un servidor es lo barato. Cada vez que el negocio depende más de él, se suma otra capa: un segundo servidor, baterías, clima, respaldos, una copia en otra ciudad y gente. Así funciona esa cadena, y aquí es donde la nube empieza a convenir."
translationKey: "server-room-cost"
---

## En corto

Un cuarto de servidores es como una casa que construyes para tu información. El primer cuarto sale barato. Pero mientras más de tu negocio metes ahí, más necesitas planta de luz, un segundo techo, seguro y alguien de guardia. **El costo no crece con la cantidad de datos. Crece con cuánto te duele que no estén disponibles.**

## La cadena: una cosa te lleva a la otra

Así crece un cuarto de servidores típico conforme el negocio depende más de él.

1. **Un servidor.** Compras un buen servidor y corres varias máquinas virtuales: el ERP, las carpetas compartidas, los servidores de usuarios y contraseñas. Funciona y parece barato.
2. **Un segundo servidor.** Un día se quema una fuente de poder y todo se para. Ahora quieres dos, para que uno aguante mientras el otro está fuera.
3. **Tres o cuatro servidores.** Los servidores necesitan actualizaciones de firmware y de seguridad, y cada una implica reiniciar. Para actualizar uno sin parar el negocio, los demás deben tener espacio para cargar todo el trabajo. Por eso los clústeres de producción suelen tener tres o cuatro servidores, no dos.
4. **Baterías y luz.** Un apagón a media escritura puede dañar los datos. Entonces agregas un UPS (baterías de respaldo) y, si los apagones son largos donde estás, una planta de luz.
5. **Clima.** Los servidores y los switches convierten la electricidad en calor. Un minisplit puede bastar para un closet. Un cuarto de verdad necesita clima adecuado, y un plan para cuando ese equipo también falle.
6. **Equipo de red.** Cada servidor y cada tienda se conectan por switches y un firewall. Si esos fallan, los servidores están bien pero nadie los alcanza, así que también necesitan respaldo o redundancia.
7. **Respaldos.** Copias de la información, guardadas lejos de los sistemas principales, y **probadas restaurándolas de verdad**. Un respaldo que nadie ha restaurado es una esperanza, no un respaldo.
8. **Recuperación de desastres.** Los respaldos regresan la información. La recuperación de desastres regresa el *negocio*. Si el edificio se inunda o se quema, necesitas todo el ambiente listo para arrancar en otro lado, en otra ciudad, en cuestión de horas. Eso significa un segundo sitio o un servicio que mantenga una copia corriendo.
9. **Incendio y entorno.** Detección de humo, un sistema contra incendio que no destruya el equipo, alertas de temperatura, control de acceso.
10. **Gente.** Alguien tiene que actualizarlo, vigilarlo, contestar la alarma de las 2 de la mañana y saber cómo se conecta todo. Una sola persona también es un punto único de falla.
11. **Contratos de soporte.** El hardware y software empresarial cuesta más sobre todo porque el fabricante corrige rápido las fallas de seguridad y contesta el teléfono en plena crisis. Pagas por alguien con quien compartir el problema.

Cada paso por sí solo tiene sentido. Juntos son la razón por la que "nomás compramos un servidor" se vuelve un gasto fijo en el presupuesto.

## La pregunta que decide hasta dónde llegar

> ¿Cuánto nos cuesta una hora sin sistema?

Si una tienda que no puede vender ni facturar en todo un día pierde más de lo que cuesta un año de contrato de soporte, el contrato es un seguro barato. Si el sistema es un "estaría bien tenerlo", quizá baste un solo servidor con buenos respaldos probados. **Ajusta el gasto a lo que cuesta la caída, no a lo que recomienda el proveedor.**

## Dónde entra la nube

En la nube dejas de ser dueño de los pasos 1 al 9. Alguien más se encarga del edificio, la luz, el clima, el hardware de repuesto y la red, y los respaldos o una copia en otra región muchas veces son una opción que activas, no un proyecto.

No siempre sale más barato:

- **Rentar un servidor virtual completo en la nube suele ser la forma cara.** Pagas cada mes por una máquina que igual tienes que actualizar y administrar.
- **El ahorro está en los servicios de "plataforma"**, donde rentas solo la pieza que necesitas (una base de datos, el hospedaje de una página, almacenamiento de archivos) y el proveedor maneja el servidor de abajo. Ahí es donde normalmente la nube conviene.
- **Algunos sistemas no se mueven fácil**: software viejo, equipo en el piso del almacén o de la planta, internet lento en algún sitio. Esos a veces conviene dejarlos locales.

La regla que uso: **lo que pueda correr como servicio de plataforma, a la nube; lo que tenga que ser local, local; y los dos con respaldos que de verdad hayas restaurado.**

## Preguntas antes de gastar

- ¿Cuáles son nuestros tres sistemas más importantes, y cuánto cuesta una hora sin cada uno?
- ¿Cuándo fue la última vez que restauramos un respaldo, y cuánto tardó?
- Si mañana este edificio ya no estuviera, ¿dónde estaríamos operando en la tarde?
- ¿Quién, además de una sola persona, sabe cómo se conecta todo?
- ¿Cuáles de nuestros servidores podrían ser un servicio administrado?
