# Boombox IDs

Site simples para guardar IDs de música do boombox do Roblox. É um único arquivo (`index.html`), sem build.

## Publicar no GitHub Pages

1. Crie um repositório novo no GitHub e envie `index.html` e este `README.md`.
2. Vá em **Settings → Pages**.
3. Em **Source**, escolha **Deploy from a branch**, branch `main`, pasta `/ (root)`, e salve.
4. Em alguns minutos o site fica em `https://SEU-USUARIO.github.io/NOME-DO-REPO/`.

## Compartilhar a lista entre amigos

O GitHub Pages só serve arquivos estáticos e não guarda dados. Sem configuração extra, cada pessoa vê apenas os IDs que enviou no próprio navegador.

Para todos verem a mesma lista, use um Firebase Realtime Database (grátis):

1. Em https://console.firebase.google.com crie um projeto.
2. Vá em **Build → Realtime Database → Create database**.
3. Na aba **Rules**, cole o texto abaixo e publique:

```json
{
  "rules": {
    "boomboxes": {
      ".read": true,
      ".write": true
    }
  }
}
```

4. Copie a URL do banco (algo como `https://meu-projeto-default-rtdb.firebaseio.com`).
5. No `index.html`, cole essa URL em `const FIREBASE_URL = "";` e faça commit.

Com essas regras, qualquer pessoa que tiver o link do site pode enviar IDs e mudar o status. Para um grupo pequeno de amigos isso costuma bastar. Se alguém enviar algo errado, apague a entrada direto no console do Firebase.

## Como funciona

- **Upload**: nome, ID e os opcionais Pitch, Start e End. Cada envio começa como **Working** (verde, ✔️).
- Qualquer pessoa pode marcar **Not working** (vermelho, ❌) e voltar para **Working**.
- **Copiar** copia o ID. **Link** abre `https://create.roblox.com/store/asset/ID`.
- **Biblioteca**: todos os IDs, com busca por nome ou ID e filtro por status.
