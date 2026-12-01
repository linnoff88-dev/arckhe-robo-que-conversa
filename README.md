ï»¿# robo-que-conversa ê¢â¬â qual kit comprar para ter um robêÂ´ com IA que conversa com as pessoas

<div align="center">
  <img src="capa/logo.svg" alt="ARCKHÉ AI" height="48" />
  <p><strong>ARCKHÉ AI</strong></p>
</div>


**ê°Å¸â¡Â§ê°Å¸â¡Â· [PortuguêÂªs](README.md) êÂ· ê°Å¸â¡Âºê°Å¸â¡Â¸ [English](README.en.md) êÂ· ê°Å¸â¡Âªê°Å¸â¡Â¸ [EspaêÂ±ol](README.es.md)**

[![Seu robêÂ´ que conversa](guia/assets/banner.jpg)](https://linnoff88-dev.github.io/arckhe-/guia/)

## O que êÂ©

Este guia êÂ© uma **pesquisa de compra** para quem quer um robêÂ´ que conversa com as pessoas usando inteligêÂªncia artificial (IA). Ele compara 9 kits em trêÂªs grupos: robêÂ´s de mesa que mexem a cabeêÂ§a, placas com tela para montar um assistente de voz, e robêÂ´s com rodas, cêÂ¢mera, microfone e alto-falante. Para cada um vocêÂª vêÂª o preêÂ§o em dêÂ³lar, o que vem na caixa, se funciona sozinho e qual IA ele usa. Os dados sêÂ£o de 14/11/2026: **nada foi comprado nem testado ainda**, e os preêÂ§os mudam. êâ° sêÂ³ ler; quem quiser tem um pequeno programa que filtra os kits pelo que vocêÂª precisa.

## ê°Å¸ââ Guia

Guia completo (grupos, tabelas, preêÂ§os e qual comprar): **https://linnoff88-dev.github.io/arckhe-/guia/**

ê°Å¸Å½Â¬ VêÂ­deo: https://www.youtube.com/watch?v=hGNsx_B-JKA êÂ· Short: https://youtube.com/shorts/gg5jEXzIjes

## O que tem aqui

| Arquivo | Para quêÂª |
|---|---|
| [FATOS.md](FATOS.md) | Cada nêÂºmero com fonte e data (fonte êÂºnica do guia e do vêÂ­deo) |
| [dados/produtos.json](dados/produtos.json) | Os 9 kits: preêÂ§o em US$, rodas, cêÂ¢mera, microfone, voz, tela, bateria, Wi-Fi, IA, link |
| [escolher.py](escolher.py) | Filtra os kits pelo que vocêÂª precisa (sêÂ³ Python 3, sem instalar nada) |
| [test_escolher.py](test_escolher.py) | 8 testes do filtro |
| [guia/](guia/) | A pêÂ¡gina (PT, `en/`, `es/`) |

```bash
git clone https://github.com/linnoff88-dev/robo-que-conversa.git
cd robo-que-conversa
python3 escolher.py --rodas --camera --ate 200   # PiCar-X e miniAuto Pro
python3 -m unittest test_escolher                # Ran 8 tests ... OK
```

## O processo, do inêÂ­cio ao fim

| # | Passo | Comando | Quem |
|---|---|---|---|
| 1 | Pesquisar os anêÂºncios e as fichas dos fabricantes | links do pedido + sites oficiais | ê°Å¸Â§Â  sessêÂ£o com o Nei |
| 2 | Gravar cada nêÂºmero com fonte e data | `FATOS.md` | ê°Å¸Â§Â  |
| 3 | Atualizar os dados dos kits | `dados/produtos.json` | ê°Å¸Â§Â  |
| 4 | Testar o filtro | `python3 -m unittest test_escolher` | ê¢Å¡â¢ê¯Â¸Â |
| 5 | Capa e banners (Codex) | `gerar-capa.cjs` e `gerar-banner.sh` (skill projetos-landing-guia) | ê¢Å¡â¢ê¯Â¸Â |
| 6 | Guia PT e traduêÂ§êÂµes EN/ES | `guia/index.html`, `guia/en/`, `guia/es/` | ê°Å¸Â§Â  + ê¢Å¡â¢ê¯Â¸Â `ARCKHÉ-traduz` |
| 7 | Revisor independente | Agent novo pelo runbook `revisor-independente.md` | ê°Å¸Â¤â |
| 8 | Publicar | `git push` (GitHub Pages pelo Actions) | ê¢Å¡â¢ê¯Â¸Â |
| 9 | VêÂ­deo explicativo 16:9 e 9:16 no lives6 | `~/projetos/explicavideos/textos/arckhe-robo-que-conversa/roda.sh` | ê°Å¸Â¤â `claude -p` |
| 10 | VêÂ­deo no guia, portal e Telegram ARCKHÉ.ROBOT | vigia `continua` (fase 2) | ê°Å¸Â¤â |

---
ARCKHÉ AI êÂ· https://ARCKHÉ AI

---

<div align="center">
  <img src="capa/logo.svg" alt="ARCKHÉ AI" height="32" />
  <p><strong>ARCKHÉ AI</strong></p>
</div>