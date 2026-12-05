---
name: System design en 5 páginas
url: 'https://twitter.com/vineerpasam/status/2126650898353197156'
category: Backend & APIs
conjunto: consejos
tags:
  - system-design
  - escalabilidad
  - caching
  - bases-de-datos
  - colas
status: to_try
date_added: '2026-11-30'
created_at: '2026-11-30T04:12:08.808Z'
source_tweet: 'https://x.com/santtiagom_/status/2126795599127449919'
author: santi
author_handle: santtiagom_
entry_type: tech_tip
company: santi
classified_by: Importado del vault
---
# 💡 System design en 5 páginas

> Resumen de system design en 5 páginas (compartido por @vineerpasam y comentado por @santtiagom_) con los conceptos clave para entrevistas y para diseñar sistemas a escala.

**👤 Publicado / Recomendado por:** santi ([@santtiagom_](https://x.com/santtiagom_))

## 📌 Puntos Clave & Pasos del Consejo
- Escalado vertical y luego horizontal con load balancer y sesiones en Redis

- Caching en memoria de datos muy leídos y poco cambiantes

- SQL con índices y transacciones; réplicas para lecturas y sharding para escrituras

- Colas y workers para absorber picos de tráfico

## 📝 Aplicación Práctica & Contexto
- uno de los mejores resúmenes de system design que vi. en 5 páginas cubre los conceptos más importantes:

1) escalado -> primero agrandás el servidor. cuando no alcanza, sumás más servidores detrás de un load balancer y guardás las sesiones en un store compartido como Redis.

2) caching -> guardás en memoria lo que se lee mucho y cambia poco, como perfiles o productos.

3) bases de datos -> SQL para la mayoría de los casos, índices para las queries más frecuentes y transacciones cuando se mueve plata o stock.

4) escalar datos -> réplicas para repartir las lecturas y sharding cuando un solo servidor no aguanta las escrituras.

5) picos de tráfico -> una cola recibe las tareas y los workers las procesan a su ritmo, así la API sigue respondiendo rápido.

si estás preparando entrevistas o querés entender cómo se diseñan sistemas a escala, estos conceptos son clave.

## 🔗 Referencias
- Tweet con el consejo completo: [https://twitter.com/vineerpasam/status/2126650898353197156](https://twitter.com/vineerpasam/status/2126650898353197156)
- Sitio Web oficial: [https://twitter.com/vineerpasam/status/2126650898353197156](https://twitter.com/vineerpasam/status/2126650898353197156)
- Tweet origen: [Ver en X](https://x.com/santtiagom_/status/2126795599127449919)
