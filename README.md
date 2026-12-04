# Calculadora de subredes y VLSM

Una herramienta sencilla para estudiantes de redes: calcula subredes y planifica
divisiones VLSM. Todo en un solo archivo, sin internet y sin instalar nada.

## Qué hace

**1. Calculadora de subred**
Escribe una IP y su prefijo CIDR (o la máscara) y te muestra:
- Dirección de red y broadcast
- Máscara de subred y wildcard
- Total de direcciones y hosts utilizables
- Primer y último host utilizable
- Clase y si es una red privada o pública

**2. Planificador VLSM**
Escribe una red base y cuántos hosts necesita cada subred. Las asigna de la más
grande a la más chica para no desperdiciar direcciones, y te muestra una tabla
con la red, el broadcast, la máscara, los hosts útiles y el rango de cada subred.
Si no caben, te avisa en español qué hacer.

## Cómo usarla

1. Descarga o clona este repositorio.
2. Abre el archivo `index.html` en tu navegador (doble clic).
3. Listo, no necesita internet ni servidor.

## Ejemplos incluidos

- Subred: `192.168.1.0/24`, `10.0.0.0/8`, `172.16.5.10/20`
- VLSM: `192.168.1.0/24` con 50, 20, 10 y 5 hosts
- VLSM: `172.20.0.0/22` con 400, 200, 100 y 50 hosts

## Uso libre

Puedes usarla, compartirla y modificarla como quieras.
