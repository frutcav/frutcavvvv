# Site FrutCav — Landing v1

Este é um modelo estático (HTML) com Tailwind via CDN, igual ao que te mostrei.

## Como publicar no GitHub Pages

1. Abra o repositório **onde você quer o site** (ex.: `frutcav/frutcav` ou `frutcav/frutcav.github.io`).  
2. Clique em **Add file → Upload files** e envie **todos os arquivos** desta pasta (incluindo a pasta `assets`).  
3. Garanta que o arquivo `index.html` está **na raiz** do repositório (não dentro de outra pasta).
4. Vá em **Settings → Pages** e confirme:
   - **Source:** *Deploy from a branch*
   - **Branch:** `main` (ou `master`) / **Folder:** `/root`
5. Acesse a URL mostrada em Pages (algo como `https://SEU-USUARIO.github.io/` ou `.../NOME-DO-REPO`).

> Se sua página aparece muito simples (sem estilo), é porque o `index.html` não está na raiz ou o branch/folder do Pages está diferente.

## Personalização rápida

- Trocar WhatsApp do botão: edite o `href` do botão com seu número (formato DDI+DDD+NÚMERO).  
- Trocar logo: substitua `assets/logo-fc.svg` pelo seu arquivo (mantenha o mesmo nome ou ajuste o `src`).  
- Textos e seções: altere direto no `index.html` (procure por “Serviços”, “Produtos”, “Sobre”, “Contato”).

Se quiser, posso fazer uma versão **dark** ou com **galeria de fotos** das caixas/paletes.
