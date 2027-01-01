# VIDA — PWA da Roda da Vida (v1.0)

Vida2027 é uma versão simplificada da Roda da Vida: um aplicativo web progressivo estático, sem dependências, desenvolvido para celular e computador. Oito pilares, questionários interativos, rodas SVG, indicadores físicos, objetivos, histórico, exportação/importação e uso offline.

## Testar localmente

No diretório do projeto execute:

```bash
python3 -m http.server 8080
```

Abra `http://localhost:8080` no navegador. O service worker só funciona em `localhost` ou HTTPS.

## Publicar

- Cloudflare Pages: envie a pasta completa como site estático (diretório raiz). Sem comando de build.
- Netlify: arraste esta pasta do projeto (com `index.html` na raiz) para a interface de publicação ou conecte um repositório Git. Sem build.
- GitHub Pages: publique os arquivos na raiz ou na pasta configurada e mantenha caminhos relativos.

## Instalar no celular

- Android/Chrome: menu → Instalar aplicativo.
- iPhone/Safari: Compartilhar → Adicionar à Tela de Início.

## Dados e privacidade

Os dados ficam APENAS no armazenamento local do navegador (`localStorage`). Não há nuvem, autenticação, coleta nem transmissão ao autor. Faça backup em **Meus dados → Baixar backup JSON**. Use **Importar** para recuperar as respostas em outro dispositivo. Não use computadores compartilhados para preencher dados sensíveis.

O arquivo personalizado `vida-resultados-anteriores-privado.json`, fornecido separadamente, contém resultados da conversa e NÃO deve ser colocado dentro da pasta publicada nem em um repositório público. Importe-o manualmente em **Meus dados**.

## Evidências e limites

O questionário VIDA é **autoral e não validado psicometricamente**. As referências (WHO-5, APGAR, RAS, CSS, CFPB, LSS, MLQ) orientam domínios, mas as perguntas adaptadas não são aplicações oficiais. O indicador 0–100 é apenas uma transformação exploratória, sem corte clínico. A nota 1–5 para a roda principal reflete satisfação pessoal. Informações físicas de saúde não constituem diagnóstico.

## Próximas etapas de produto

Avaliação com pessoas usuárias, entrevistas cognitivas e validação; consentimento e política de privacidade/LGPD antes de armazenamento em servidor; autenticação e sincronização opcionais; rotinas de segurança; revisão profissional e acessibilidade; hospedagem com domínio próprio.
