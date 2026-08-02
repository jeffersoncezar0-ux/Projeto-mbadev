[README.md](https://github.com/user-attachments/files/30637935/README.md)
# DevClub MBA Landing Page

Projeto pronto para publicação no GitHub Pages.

## Arquivos principais
- `index.html` - ponto de entrada da página
- `css/style.css` - estilos visuais
- `js/app.jsx` - implementação interativa em React + simulação de banco de dados local

## Publicação no GitHub Pages
1. Crie um repositório no GitHub.
2. Configure o repositório local:
   ```bash
   git remote add origin https://github.com/SEU_USUARIO/SEU_REPO.git
   git push -u origin main
   ```
3. No GitHub, vá em **Settings > Pages** e selecione a branch `main` e pasta `/ (root)`.

## Observações
- A página usa React via CDN e Babel no cliente.
- O banco de dados de leads é simulado com `localStorage`.
- Para integração real com n8n, crie um webhook no n8n e conecte-o ao formulário de leads.

## Caminho do arquivo para publicação
`c:\Users\jeffe\OneDrive\Desktop\code\DevClub-MBA-Landing\index.html`
