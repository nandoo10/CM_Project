# Captive Portal

**Comunicações Móveis 2026/2027, Universidade de Aveiro**

## Autores

| Nome | Nº mecanográfico |
|------|------------------|
| Jorge Marques | 120215 |
| Tiago Salgueiro | 119633 |
| Martim Gomes | 119488 |
| Fernando Ferreira | 119758 |

## Projeto

Hotspot Wi-Fi público com controlo de acesso à Internet. Os clientes ligam-se a uma rede aberta e são redirecionados para um **Captive Portal**, onde se autenticam num servidor **FreeRADIUS**. Cada perfil de utilizador tem as suas regras: largura de banda, duração da sessão, quota diária e data de expiração. O acesso à Internet é controlado por um **pfSense** (VirtualBox), e um router TP-Link Archer AX10 faz de Access Point.