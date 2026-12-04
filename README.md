# Corpo Leve 28 — Área de membros

Site estático (HTML/CSS/JS), sem build. Separado do funil de vendas.

## Acesso
A aluna entra pelo link `https://SEU-DOMINIO/?acesso=CODIGO`.
- Os códigos válidos ficam em `config.js` (`codigosAcesso`).
- Depois do primeiro acesso, o aparelho lembra e ela não precisa do link de novo.
- Sem o código, aparece a tela de acesso restrito.
- Se um link vazar: troque o código em `config.js` e mande o novo link às alunas.

Importante: isso esconde o conteúdo de quem não tem o link, mas não é uma proteção forte
(quem entende de programação consegue ler os arquivos). Para proteção real, use a proteção
por senha da Vercel ou a área de membros da plataforma de pagamento.

## Arquivos
- `config.js` — códigos de acesso, link do grupo, contato de suporte
- `conteudo.js` — exercícios, treinos, módulos, receitas, cardápio, hábitos, SOS, lista de compras
- `app.js` — telas, checklist do dia, player de treino, progresso
- `styles.css` — visual

## O que fica salvo
Nome, data de início, dias marcados e pesos ficam salvos no aparelho da aluna (localStorage).
Se ela trocar de celular, começa do zero.

Rodar local: `npx serve .` e abrir `http://localhost:3000/?acesso=corpoleve28`
