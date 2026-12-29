# CHANGELOG — OPERAÇÃO SERRA 04H

Todas as mudanças relevantes deste projeto são registradas aqui, acompanhadas de tag Git e snapshot completo na pasta `/backups/`.

---

## [v1.1-imagens] — 2026-12-29

**Tag Git:** `v1.1-imagens`
**Snapshot de backup:** `/backups/v1.1/`

### Alterado / Adicionado
- **+9 novas fotos reais verificadas visualmente** + **nova panorâmica exclusiva para o Hero** (total subiu de `12/41` para **`21/41` arquivos reais verificados**, sem marcas d'água e sem links quebrados):
  - `hero/hero-martins-vista.jpg` — Nova vista panorâmica real da Serra de Martins + lagoa (Revista Deguste, `2048×1365`, agora distinta do Mirante da Carranca)
  - `paradas/lajes-posto-odon.jpg` — Posto Odon Lajes (PlugShare)
  - `paradas/assu-posto-florestal.jpg` — Posto Florestal Assú (PlugShare, fachada identificada)
  - `visitas/visita-cachoeira-umarizeira.jpg` — Cachoeira da Umarizeira (TripAdvisor, `1200×1037`)
  - `comer/comer-mirante-canto.jpg` — Mirante do Canto (Revista Deguste, `2560×1707`)
  - `comer/comer-casa-de-vo.jpg` — Casa de Vô, prato premiado 1º lugar (Agência Sebrae RN)
  - `hospedagens/hosp-vivendas-serra.jpg` — Vivendas da Serra Chalés (`hoteis-noreste-de-brasil.com`, `1200×900`)
  - `hospedagens/hosp-oca-da-serra.jpg` — Oca da Serra, chalés A-frame + hidromassagem (Patos Online, `1600×898`)
  - `hospedagens/hosp-lagoa-dos-ingas.jpg` — Hotel Chalé Lagoa dos Ingás (Expedia/Kayak, `1200×630`)
  - `hospedagens/hosp-encanto-colibris.jpg` — Pousada Encanto dos Colibris (Trip.com, `960×660`)
- Atualizados `data/tripConfig.js` (`meta.version: "v1.1-imagens"` e `isIllustrative: false` nos itens atualizados), `index.html` e `CHECKLIST_IMAGENS.md`.
- Pacote limpo pronto para upload exportado em `/home/user/Documentos/operacao-serra-04h/`.

---

## [v1.0-inicial] — 2026-12-29

**Tag Git:** `v1.0-inicial`
**Snapshot de backup:** `/backups/v1.0/`

### Adicionado
- **Arquitetura zero-build estática** (`index.html`, `assets/css/styles.css`, `assets/js/app.js`, `data/tripConfig.js`) pronta para Netlify Drop, Cloudflare Pages e GitHub Pages.
- **Dados centralizados em `data/tripConfig.js`:** tripulação (4), comboio (Yamaha Fazer 150 Preta + Haojue DK 160), 3 alertas operacionais críticos, 5 waypoints de altimetria, 14 paradas rodoviárias (5 Lajes + 5 Assú + 4 Umarizal), 7 visitas em Martins, 6 restaurantes e 11 hospedagens (5 Bangalôs/Chalés + 6 Hotéis/Pousadas).
- **Identidade visual temática (*Asfalto & Serra*):**
  - Hero panorâmico com vista real da Serra de Martins/RN e gradiente escuro para leitura.
  - Alternância de tema: **Madrugada 04h** (escuro padrão `#0f1216`) e **Manhã na Serra** (claro de alto contraste).
  - Estilos `@media print` prontos para exportação em PDF offline (botão `🖨️ PDF`).
- **Cards com foto + Lightbox modal em todas as seções** (`Rota/Paradas`, `Visitas`, `Onde Comer`, `Hospedagens`): navegação Anterior/Próximo dentro da mesma categoria, tecla `ESC`, setas do teclado, clique fora para fechar, link direto Google Maps e badge automático para fotos ilustrativas.
- **Interatividades completas:**
  - Mapa linear & gráfico de altimetria SVG interativo com alternância Ida / Volta.
  - Seletor de dia da semana (Seg a Sex) atualizando badges `ABERTO` / `FECHADO` / `SÓ COM RESERVA`.
  - Seletor de modo da tarde (`Modo Leve` vs `Modo Aventura` com alerta de 12 km terra na Casa de Pedra).
  - Calculadora de rateio em tempo real (`R$ 6,40/L`, presets `30 km/L` e `35 km/L` + custom, alimentação `R$ 165/225/280`, extras `R$ 30–50`, diária editável).
  - Votação sem login gerando mensagem formatada para `https://wa.me/?text=...` + cópia rápida.
  - Checklist Moto & Piloto persistido em `localStorage`.
- **Gestão local de imagens (`assets/img/`):** 41 arquivos salvos localmente (12 fotos reais verificadas visualmente + 29 fallbacks contextuais reais da BR-304/Serra de Martins com `isIllustrative: true`), além dos scripts `scripts/fetch_images.py` e `scripts/create_backup.sh`.

---

## Como reverter para uma versão anterior

```bash
# Listar todas as tags disponíveis
git tag -l

# Inspecionar uma versão sem perder a atual
git checkout v1.0-inicial

# Ou restaurar a partir do snapshot em /backups/
ls -la backups/
```
