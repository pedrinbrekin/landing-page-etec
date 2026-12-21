O site fica em `docs/` (é a pasta que o GitHub Pages publica).

Esta pasta só existe porque o projeto na Vercel usa `Projeto` como Root Directory:
o `vercel.json` copia `docs/` para o build. Se mudar o Root Directory da Vercel
para `docs`, esta pasta pode ser apagada.
