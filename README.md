# Instantes

Site de fotografias do Jean Graciliano. v1.1: login obrigatório + assinatura R$ 5/mês pra ver a galeria; só o Jean
publica/edita/apaga (login e-mail/senha, escrita travada nas regras do
Firestore no e-mail verificado dele).

- Site: https://gracilianojean.github.io/instantes/
- Repo: gracilianojean/instantes (GitHub Pages, branch main, raiz)
- Fonte local: ~/workspace/instantes/site/

## Backend (Firebase Spark, grátis)

Projeto Firebase próprio do Instantes, com:
- Authentication: e-mail/senha ativado; domínio autorizado
  `gracilianojean.github.io`.
- Firestore (southamerica-east1): coleção `photos`, regras em
  `firestore.rules` (colar no Console > Firestore > Regras).
- `site/config.js`: apiKey web + projectId do projeto.

Cada foto é um documento com a imagem em data URL JPEG comprimida no
navegador (máx. 1600px no lado maior, mirando < ~880 mil caracteres para
caber no limite de 1 MiB por documento). Limites honestos: a foto
guardada não é o arquivo original em resolução total; a cota gratuita
do Firestore (1 GiB) comporta da ordem de mil fotos nesse tamanho.

As 2 primeiras fotos (24/12/2026) nascem estáticas em `site/fotos/`
para a galeria nunca abrir vazia; no primeiro login do Jean com a
coleção vazia, o site as sobe para o Firestore e elas passam a ser
editáveis/apagáveis como as outras.

## Primeiro acesso do Jean

1. Abrir o site e tocar em **Entrar**.
2. Tocar em **Primeiro acesso? Criar conta**.
3. E-mail `jeansacramentograciliano@gmail.com` + senha que ele escolher.
4. Tocar no link de confirmação que chega nesse e-mail.
5. Voltar ao site, **Entrar** de novo — o bloco **Enviar fotos** aparece.
