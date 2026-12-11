# Calculadora NFS-e: ISSQN, CBS e IBS

Simulador do cálculo da NFS-e em 2026 (ano-teste, com PIS/COFINS) e a partir de 2027 (sem PIS/COFINS), com modo comparativo. Visual de aplicativo de serviço público: azul e branco, chapado.

- IRPJ para empresas fora do Simples (presunção editável, 15%, adicional de 10% opcional).
- Consulta de CNPJ: Simples ou não, CNAEs e alíquota de IR pela tabela por CNAE (`cnae-data.js`).
- Valor líquido = Base IBS/CBS − Total IBS/CBS − IRPJ (ou IR pelo CNAE).
- PDF do cálculo em uma folha A4.
- Modo claro e escuro: segue o sistema e tem botão no topo; o PDF sai sempre claro.
- Escrita seguindo o Modern Web Guidance do Chrome (formulários, acessibilidade, validação, layout).

Ferramenta independente, sem vínculo com órgãos oficiais. Página estática publicada no GitHub Pages.

Desenvolvido por [Lucas Souto](https://lucas-souto-sites.vercel.app/).
