# robo-que-conversa â€” qual kit comprar para ter um robÃ´ com IA que conversa com as pessoas

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="48" />
  <p><strong>Arckhé AI</strong></p>
</div>


**ðŸ‡§ðŸ‡· [PortuguÃªs](README.md) Â· ðŸ‡ºðŸ‡¸ [English](README.en.md) Â· ðŸ‡ªðŸ‡¸ [EspaÃ±ol](README.es.md)**

[![Seu robÃ´ que conversa](guia/assets/banner.jpg)](https://inematds.github.io/robo-que-conversa/guia/)

## O que Ã©

Este guia Ã© uma **pesquisa de compra** para quem quer um robÃ´ que conversa com as pessoas usando inteligÃªncia artificial (IA). Ele compara 9 kits em trÃªs grupos: robÃ´s de mesa que mexem a cabeÃ§a, placas com tela para montar um assistente de voz, e robÃ´s com rodas, cÃ¢mera, microfone e alto-falante. Para cada um vocÃª vÃª o preÃ§o em dÃ³lar, o que vem na caixa, se funciona sozinho e qual IA ele usa. Os dados sÃ£o de 14/11/2026: **nada foi comprado nem testado ainda**, e os preÃ§os mudam. Ã‰ sÃ³ ler; quem quiser tem um pequeno programa que filtra os kits pelo que vocÃª precisa.

## ðŸ“– Guia

Guia completo (grupos, tabelas, preÃ§os e qual comprar): **https://inematds.github.io/robo-que-conversa/guia/**

ðŸŽ¬ VÃ­deo: https://www.youtube.com/watch?v=hGNsx_B-JKA Â· Short: https://youtube.com/shorts/gg5jEXzIjes

## O que tem aqui

| Arquivo | Para quÃª |
|---|---|
| [FATOS.md](FATOS.md) | Cada nÃºmero com fonte e data (fonte Ãºnica do guia e do vÃ­deo) |
| [dados/produtos.json](dados/produtos.json) | Os 9 kits: preÃ§o em US$, rodas, cÃ¢mera, microfone, voz, tela, bateria, Wi-Fi, IA, link |
| [escolher.py](escolher.py) | Filtra os kits pelo que vocÃª precisa (sÃ³ Python 3, sem instalar nada) |
| [test_escolher.py](test_escolher.py) | 8 testes do filtro |
| [guia/](guia/) | A pÃ¡gina (PT, `en/`, `es/`) |

```bash
git clone https://github.com/inematds/robo-que-conversa.git
cd robo-que-conversa
python3 escolher.py --rodas --camera --ate 200   # PiCar-X e miniAuto Pro
python3 -m unittest test_escolher                # Ran 8 tests ... OK
```

## O processo, do inÃ­cio ao fim

| # | Passo | Comando | Quem |
|---|---|---|---|
| 1 | Pesquisar os anÃºncios e as fichas dos fabricantes | links do pedido + sites oficiais | ðŸ§  sessÃ£o com o Nei |
| 2 | Gravar cada nÃºmero com fonte e data | `FATOS.md` | ðŸ§  |
| 3 | Atualizar os dados dos kits | `dados/produtos.json` | ðŸ§  |
| 4 | Testar o filtro | `python3 -m unittest test_escolher` | âš™ï¸ |
| 5 | Capa e banners (Codex) | `gerar-capa.cjs` e `gerar-banner.sh` (skill projetos-landing-guia) | âš™ï¸ |
| 6 | Guia PT e traduÃ§Ãµes EN/ES | `guia/index.html`, `guia/en/`, `guia/es/` | ðŸ§  + âš™ï¸ `inema-traduz` |
| 7 | Revisor independente | Agent novo pelo runbook `revisor-independente.md` | ðŸ¤– |
| 8 | Publicar | `git push` (GitHub Pages pelo Actions) | âš™ï¸ |
| 9 | VÃ­deo explicativo 16:9 e 9:16 no lives6 | `~/projetos/explicavideos/textos/robo-que-conversa/roda.sh` | ðŸ¤– `claude -p` |
| 10 | VÃ­deo no guia, portal e Telegram INEMA.ROBOT | vigia `continua` (fase 2) | ðŸ¤– |

---
INEMA.CLUB Â· https://inema.club

---

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="32" />
  <p><strong>Arckhé AI</strong></p>
</div>