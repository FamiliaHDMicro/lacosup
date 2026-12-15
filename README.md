# 🤝 Laços Social

Apps feitos com cuidado para pequenos negócios.
**Site:** https://lacosup.pages.dev

---

## 📁 Mapa do Repositório

### 🏠 Entrada (raiz)
| Arquivo | O que é |
| :--- | :--- |
| `index.html` | Página inicial — formulário de pedido de app sob medida |
| `loja.html` | Vitrine com todos os apps (R$ 9 / R$ 12 mês) |

### 🛒 Apps à venda
| Arquivo | App | Preço |
| :--- | :--- | :--- |
| `recibo.html` | ReciboFácil (reciclagem, serviço, fidelidade) | R$ 9 |
| `bomdia.html` | Gerador Bom Dia + 365 Frases | R$ 9 |
| `contrato.html` | ContratoSeguro (triagem MEI, sem API) | R$ 9 |
| `frente-caixa.html` | PDV com leitor de código pela câmera | R$ 9 |
| `criador-agendas.html` | Criador de Agendas (fiados + QR Code) | R$ 9/agenda |
| `agenda.html` | Runtime das agendas geradas (roda pelo link) | — |
| `contador.html` | Canal do Contador (foto da nota → zap) | R$ 9 |
| `sefaz.html` | Guia Nota Fiscal / SEFAZ | R$ 9 |
| `lembrete-remedios.html` | Lembrete de Remédios (voz + plantão) | R$ 9 |

### 🎯 Apps sob medida (casos reais)
| Arquivo | Cliente | Preço |
| :--- | :--- | :--- |
| `jose-oficina.html` | José (oficina) | R$ 12/mês |
| `dirce-confeitaria.html` | Dirce (confeitaria) | sob medida |
| `app.html` | Coleção de gibis | sob medida |

### 🧰 Ferramentas internas
| Arquivo | O que faz |
| :--- | :--- |
| `catalogo.html` | Catálogo de blocos reutilizáveis |
| `otimizador.html` | Comprime logos pra link não estourar |

---

## 🏗️ Como funciona (arquitetura)

- **100% HTML puro** — roda no celular mais antigo, funciona offline
- **Zero servidor** — hospedado grátis no Cloudflare Pages
- **Dados do cliente ficam NO CELULAR DELE** (localStorage) — "seus dados são seus"
- **Agendas geradas viram LINKS**, não arquivos — o repo não cresce por cliente
- **Sem APIs pagas** — voz é a nativa do Android, QR Code é biblioteca aberta

## 📏 Regra de organização

Pastas entram quando o repo passar de **25 arquivos**. Até lá, raiz é mais simples e não quebra links.

---

*Feito com 💙 por Luis Fernando — começando a codar em abril, vendendo em dezembro.*
