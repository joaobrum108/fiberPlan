# FiberPlan

Plataforma de monitoramento de rede para provedores de internet por fibra óptica (FTTH).

## O que é

FiberPlan é um painel de NOC que reúne, em um só lugar, o estado da rede, dos clientes e dos incidentes do provedor.

## O que faz

- **Monitora clientes em tempo real.** Mostra quem está online ou offline e há quanto tempo.
- **Prioriza o que é crítico.** Separa os clientes offline há mais de 6 horas e classifica cada um por tempo sem conexão.
- **Mostra a rede no mapa.** Exibe OLTs, CTOs e clientes no mapa da cidade e destaca áreas com muitas quedas ao mesmo tempo.
- **Detecta ocorrências.** Agrupa quedas da mesma CTO ou PON em uma possível ocorrência, com diagnóstico provável, clientes afetados e histórico de atendimento.
- **Acompanha cada cliente.** Mostra conexão, OLT/PON/CTO, ONU, potência RX das últimas 24h e histórico de eventos.
- **Configura alertas.** Define limites de tempo offline, de potência RX e de concentração mínima, e escolhe os canais de notificação (e-mail, Telegram, navegador, webhook).

## Telas

Login · Visão geral · Clientes offline · Offline há +6 horas · Mapa de monitoramento · Ocorrências · Base de clientes · Configurações

## Arquivos

- `NOC Central.dc.html`: protótipo navegável
- `noc-global.css`: estilos globais (cores, tipografia, campos, botões, componentes)
