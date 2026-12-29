# OPERAÇÃO SERRA 04H — Painel de Bordo Interativo

Painel estático responsivo (sem backend, sem login e zero etapa de build) para planejar a expedição de moto **Extremoz → Martins/RN (382 km • 700m de altitude)**.

## Como subir o servidor local

```bash
cd /home/user/.gemini/antigravity/scratch/operacao-serra-04h
python3 -m http.server 8080
```

Depois abra no navegador: `http://localhost:8080`

> Dica: você também pode publicar diretamente arrastando esta pasta para o **Netlify Drop**, **Cloudflare Pages** ou **GitHub Pages**.

## Onde editar os dados da viagem

Todos os dados ficam centralizados em [`data/tripConfig.js`](data/tripConfig.js):
- Tripulação, motos e distâncias (`crew`, `fleet`, `premises`)
- Preço padrão da gasolina, consumo e alimentação (`defaults`)
- Status da hospedagem (`meta.expeditionStatus.hospedagem`: `"pendente"` ou `"fechado"`)
- Paradas na estrada, visitas, restaurantes, hospedagens e checklist
- Caminhos das imagens locais e flag `isIllustrative`

## Como substituir uma foto ilustrativa

1. Consulte [`CHECKLIST_IMAGENS.md`](CHECKLIST_IMAGENS.md) para ver quais itens estão usando fallback ilustrativo.
2. Salve a foto real (`.jpg`, proporção sugerida `16:10` / `960×600`) com o **mesmo nome de arquivo** dentro de `assets/img/...`.
3. Em [`data/tripConfig.js`](data/tripConfig.js), mude `isIllustrative: true` para `isIllustrative: false` nesse item.

## Backup e versionamento

Para gerar um novo snapshot em `/backups/<versao>/` após uma mudança:

```bash
./scripts/create_backup.sh v1.1
```

Veja o histórico completo em [`CHANGELOG.md`](CHANGELOG.md).
