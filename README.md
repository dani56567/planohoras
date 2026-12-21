# Planos de Horas Web
1. Criar repositório público `planosdehoras` no GitHub (Pages gratuito).
2. Carregar o conteúdo deste ZIP, incluindo `.github/workflows/pages.yml`.
3. Settings → Pages → Build and deployment → Source: GitHub Actions.
4. Actions → Publicar site → Run workflow. O endereço aparece no ambiente github-pages.

Local: Node 22, `npm install`, `node prepare.mjs`, `npm run build`, `node finish.mjs`; servir dist por HTTP. O modo offline só fica disponível após a instalação completa do service worker (inclui modelo OCR). Não carregar horários reais no repositório público. Os dados ficam no navegador, incluindo histórico; apagar histórico em dispositivos partilhados. CSV/Excel devem seguir ordem nome, entrada, início pausa, fim pausa, saída (ou nome, entrada, saída). Confirmar sempre dados importados. OCR e formatos de tabela variáveis podem exigir edição manual. Não há autenticação nem sincronização.
